# Python implementation and offline checks

Use Python 3.11+ and the `cryptography` package for the signed examples. Copy the three code blocks in order into a single file and run it. They open no serial port, MQTT connection or socket. The test generates disposable keys in memory and prints only a success message. Do not provision those ephemeral test keys on a device.

## 1. Framing and page validation

The helpers accept bytes. Reject a bad frame before reading any field. See [[Serial-DDR]] for timing and byte order.

```python
def crc(data):
    c = 0xffff
    for b in data:
        c ^= b
        for _ in range(8):
            c = (c >> 1) ^ (0xa001 if c & 1 else 0)
    return c.to_bytes(2, 'little')

def frame(body):
    return b'\x02' + body + crc(body) + b'\x03'

def block_read(address):
    if address not in {16, *range(20, 30), *range(32, 64)}:
        raise ValueError("unmapped block")
    return frame(bytes.fromhex("FE 00 05 08 10") + bytes([address]))

def unpack(packet, header, size):
    if (len(packet) != size + 10 or len(header) != 7
        or not packet.startswith(header) or packet[-1] != 3
        or crc(packet[1:-3]) != packet[-3:-1]):
        raise ValueError("invalid or unexpected reply")
    return packet[7:-3]

def sample(packet):
    return unpack(packet, bytes.fromhex("02 01 FE 06 48 02 01"), 64)

def block(packet, address):
    return unpack(packet, bytes.fromhex("02 00 FE 06 18 10")+bytes([address]), 16)

def pages(raw):
    if len(raw) != 128 or any(crc(raw[i:i+62]) != raw[i+62:i+64]
                              for i in (0, 64)):
        raise ValueError("bad page size or checksum")
    return raw

assert crc(b"123456789").hex() == "374b"
assert frame(bytes.fromhex("FE 01 05 08 02 01")).hex() == "02fe010508020169ab03"
```

## 2. Build and verify a paired request

This example is restricted to the reference PCU-03 P5 signature. Before invoking it, validate the enrolled gateway ID and exact device identity, session, monotonic ages and sequence as specified in [[MQTT]]. Use a fresh full snapshot. key_hex is the authorized client’s private scalar as a hex string. Keep it in a secret store. expected is the raw integer that the operator previously saw. The default operation is preview. The returned target is hypothetical until confirmed by the boiler.

```python
import hashlib, hmac, json, secrets
from cryptography.hazmat.primitives.asymmetric import ec

def sign(secret, text):
    return hmac.new(secret, text.encode('ascii'), hashlib.sha256).hexdigest().upper()

def prepare(d, key_hex, item, value, expected, *, op='preview'):
    bounds = [(20,90),(60,65),(0,3),(0,2),(0,1),(0,3),(1,99),(0,1)]
    limits = {f'P{i}': pair for i,pair in enumerate(bounds,1)}
    lo, hi = limits[item]
    ident = bytes.fromhex(d['device_id'])
    if (len(ident)!=8 or ident[:3]!=bytes.fromhex('0A1901') or ident[7]!=5
        or d['model']!='PCU-03_P5' or d['salt']!='DDR1'
        or op not in ('preview','change') or type(value) is not int
        or not lo <= value <= hi or not d.get('challenge')
        or d.get('blocked',True) or not 0 <= d['age'] < 12
        or not 0 <= d['pages_age'] < 330):
        raise ValueError('unsupported, stale or invalid request')
    sample(bytes.fromhex(d['frame']))
    image = pages(bytes.fromhex(d['pages']))
    offset = int(item[1:])-1
    if image[offset] != expected or (value == expected and op == 'change'):
        raise ValueError('unexpected baseline or no change')
    curve = ec.SECP256R1()
    private = ec.derive_private_key(int(key_hex,16),curve)
    peer = ec.EllipticCurvePublicKey.from_encoded_point(curve, bytes.fromhex(d['ephemeral']))
    secret = private.exchange(ec.ECDH(),peer)
    n = secrets.randbelow(2147483645)+1
    text = '|'.join(('ha',d['session'],d['challenge'],str(n),op,item,str(value),d['pages']))
    req = dict(client='ha',session=d['session'],id=n,op=op,item=item,value=value,
               revision=d['pages'][124:128]+d['pages'][252:256],sig=sign(secret,text))
    target = bytearray(image)
    target[offset] = value
    target[62:64] = crc(target[:62])
    return req, secret, bytes(target)

def check_result(req, secret, event):
    if any(req[k] != event.get(k) for k in ('client','session','id','op','item','value')):
        raise ValueError('different operation')
    phase = event['state']
    if not hmac.compare_digest(sign(secret, req['sig']+'|'+phase), event.get('sig','')):
        raise ValueError('unverified result')
    return phase
```

## 3. Offline test harness

These fixtures deliberately inject a truncated reply, a corrupted status byte, a mismatched block, a corrupted page, an altered result, an unexpected old value, a restricted setpoint and a locked gateway.

```python
from cryptography.hazmat.primitives.serialization import Encoding, PublicFormat
def public(k):
    return k.public_key().public_bytes(Encoding.X962,PublicFormat.UncompressedPoint).hex().upper()
def rejects(fn):
    try:
        fn()
    except ValueError:
        return
    raise AssertionError('unexpected acceptance')
raw = bytes.fromhex('94110CFE')+bytes(45)+bytes([17])+bytes(14)
status = frame(bytes.fromhex('01FE06480201')+raw)
assert sample(status) == raw
assert int.from_bytes(raw[2:4],'little',signed=True)/100 == -5
rejects(lambda: sample(status[:-1]))
bad = bytearray(status)
bad[7] ^= 1
rejects(lambda: sample(bad))
ident = bytes.fromhex('0A19010000000005')
reply = frame(bytes.fromhex('00FE06181010')+ident+bytes(8))
assert block(reply,16)[:8] == ident
rejects(lambda: block(reply,20))
p = bytes([50,60,1,2,0,1,3,1])+bytes(54)
q = bytes(62)
image = p+crc(p)+q+crc(q)
rejects(lambda: pages(image[:64]+b'\x01'+image[65:]))
client = ec.generate_private_key(ec.SECP256R1())
esp = ec.generate_private_key(ec.SECP256R1())
key = hex(client.private_numbers().private_value)
d = dict(device_id=ident.hex(),model='PCU-03_P5',salt='DDR1',age=1,pages_age=2,
         session='11'*12,challenge='22'*10,blocked=False,ephemeral=public(esp),
         frame=status.hex().upper(),pages=image.hex().upper())
req,secret,target = prepare(d,key,'P1',55,50)
assert req['op']=='preview' and len(json.dumps(req,separators=(',',':'))) <= 300
assert esp.exchange(ec.ECDH(),client.public_key()) == secret
assert pages(target)[0] == 55 and target[1:62]==image[1:62] and target[64:]==image[64:]
event = dict(req,state='preview',sig=sign(secret,req['sig']+'|preview'))
assert check_result(req,secret,event)=='preview'
rejects(lambda: check_result(req,secret,dict(event,state='applied')))
rejects(lambda: prepare(d,key,'P1',55,49))
rejects(lambda: prepare(d,key,'P2',45,60))
rejects(lambda: prepare(dict(d,blocked=True),key,'P1',55,50))
print('Offline checks passed')
```

## Integrating with a broker

1. Subscribe to result and snapshot first. Validate a fresh full snapshot and keep the client lock until reconciliation. Do not reuse the synthetic variables from the test.
2. Call `prepare(d, key_hex, item, value, expected)`. Publish `json.dumps(req, separators=(",",":"))` once as the payload of the request topic at QoS 0 with retain disabled. Never send the key, shared secret or target image.
3. Ignore unrelated events. For the matching request call `check_result`. A signed preview confirms acceptance of the proposed value. Nothing has changed yet.
4. If the user confirms, synchronize again and compare the entire image to the earlier baseline. Abort on any change. Call prepare again with `op="change"` to obtain a new ID and signature. Publish once. Keep the secret and target for this request only.
5. Reject an unverified result. After a signed applied event, synchronize and call `pages(bytes.fromhex(fresh["pages"]))` on a fresh matching snapshot. Require equality with target including the original second page. If the time limit expires report an unknown outcome and stop. See [[Transactions]].

For an asynchronous implementation with subscriptions, timers and cancellation, see [Gateway.change and Gateway.result](https://github.com/RPJacobs/ha-remeha-gateway/blob/v1.3.0/custom_components/remeha_gateway/mqtt_calenta.py). The HA class expects the HA runtime. The standalone code above does not.
