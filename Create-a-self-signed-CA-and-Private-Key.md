## Create ECDSA Private Key
```bash
openssl ecparam -genkey -out myECKey.pem -name prime256v1 -noout
```
* ecparam: Key for Elliptic Curve Algorithms
* -name: The elliptic curve to chose. a list of available curves `openssl ecparam -list_curves`
* -noout: private key without EC Parameters

## Create ECDSA Certificate with Public Key
```bash
openssl req -x509 -new -key myECKey.pem -out myX509Cert.pem -days 30
```
* -days: validity time of certificate