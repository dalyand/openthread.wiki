# Use CoAP Secure through CLI
## Init
 1. start (init) the coaps api and starts listen on coaps port (5684)
```bash
coaps start
```
### For use PSK with AES128 CCM8
 2a. enter your psk and his identifier
```bash
coaps set psk <yourPsk> <PskIdentifier>
```
### For use ECDHE ECDSA with AES128 CCM8
 2b. optional: add your own x.509 certificate and private key to 'core/cli/x509_cert_key.hpp'.
```bash
coaps set x509
```
## CoAP Secure Server
 * add a coap resource to provide to a coap client
```bash
coaps resource <coapUri>
```
## Connect to a DTLS Server
 * connect to a dtls server
```bash
coaps connect <serversIp>
```
## CoAP Secure Client
* get a resource form the server
```bash
coaps get (serversIp) <coapUri> (Con/NotCon) (payload)
```
> post, delete also possible

<> must
() opt

## Example for DTLS/CoAP Server

### with PSK
```bash
coaps start
coaps set psk secretPSK Client_identity
coaps resource time
```
### with Certificate
```bash
coaps start (false)
coaps set x509
coaps resource time
```
* param false: optional, disables peer certificate validation.

## Example DTLS/CoAP Client (working e.g.)

### with PSK
```bash
coaps start
coaps set psk secretPSK Client_identity
coaps connect 2001:620:190:ffa1::321
coaps get time
coaps disconnect
```
### with Certificate
```bash
coaps start (false)
coaps set x509
coaps connect <server_ip>
coaps get time
coaps disconnect
```
* param false: optional, disables peer certificate validation.