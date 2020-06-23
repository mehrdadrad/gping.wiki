### How to Set Up Mutual TLS Authentication (self-signing the server and client certificates)
- Certification Authority certificate
```
openssl genrsa -aes256 -out ca/ca.key 4096 
chmod 400 ca/ca.key
openssl req -new -x509 -sha256 -days 730 -key ca/ca.key -out ca/ca.crt
chmod 444 ca/ca.crt
```

- Server certificate
please note the server’s fully qualified domain name should be matched
```
openssl genrsa -out server/server.key 2048 
chmod 400 server/server.key
openssl req -new -key server/server.key -sha256 -out server/server.csr
openssl x509 -req -days 365 -sha256 -in server/server.csr -CA ca/ca.crt -CAkey ca/ca.key -set_serial 1 -out server/server.crt
```

- The Client Certificate
```
openssl genrsa -out client/client.key 2048
chmod 400 client/client.key
openssl req -new -key client/client.key -out client/client.csr
openssl x509 -req -days 365 -sha256 -in client/client.csr -CA ca/ca.crt -CAkey ca/ca.key -set_serial 2 -out client/client.crt
```

- Server Side
```
gping -s -key server/server.key -cert server/server.crt -clients-cert client/client.crt -logs
2020/06/22 23:54:35 gping server has been started on  [::]:3055
2020/06/22 23:54:35 mTLS has been enabled
```

- Client Side
```
gping -r localhost:3055 -key client/client.key -cert client/client.crt -ca-cert ca/ca.crt yahoo.com
64 bytes from 98.138.219.232: icmp_seq=0 ttl=54 time=50.794 ms
64 bytes from 98.138.219.232: icmp_seq=1 ttl=54 time=52.954 ms
64 bytes from 98.138.219.232: icmp_seq=2 ttl=54 time=52.863 ms
64 bytes from 98.138.219.232: icmp_seq=3 ttl=54 time=60.101 ms

4 packets transmitted, 4 packets received, 0.0% packet loss
Round-trip min/avg/max = 50.794/56.234/60.101 ms
```
