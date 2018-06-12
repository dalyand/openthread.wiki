## Create ECDSA Private Key
* `openssl ecparam -name secp521r1 -genkey -param_enc explicit -out private-key.pem`
## Create ECDSA Certificate (Public Key and Signing)
* `openssl req -new -x509 -key private-key.pem -out server.pem -days 730`