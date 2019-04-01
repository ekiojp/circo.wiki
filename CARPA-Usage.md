# CARPA Usage
***
## Running

```
pi@carpa:/home/pi/circo/carpa$ sudo ./carpa.py -v -i eth0 -f Credentials.txt
Listening.....
2019-03-26 10:51:53 PING:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:52:03 DNS:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:52:05 TRACE:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:52:16 HTTP:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:52:30 PDNS:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:52:32 HTTPS:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:52:35 PDNS:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:52:39 PDNS:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:52:45 PDNS:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:53:20 PING:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:53:31 TRACE:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:53:34 DNS:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:53:43 HTTP:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:53:58 HTTPS:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:53:59 PDNS:200.200.200.200:t,hola,como,10.10.10.88
2019-03-26 10:54:02 PDNS:200.200.200.200:t,hola,como,10.10.10.88
```

## Format
```
2019-03-26 10:51:53 PING:200.200.200.200:t,hola,como,10.10.10.88
```
### Timestamp we receive the credential
```
2019-03-26 10:51:53
```
### Exfiltration Technique Used (PING, DNS, TRACE, HTTP, HTTPS, PDNS)
```
PING
```
### Source IP (public side)
```
200.200.200.200
```
### Protocol Used: telnet (t), ssh (s) or snmp (p)
```
t
```
### Username
```
hola
```
### Password
```
como
```
### Internal Automation IP address
```
10.10.10.88
```