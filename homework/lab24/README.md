# Домашнее задание
## Split-DNS

🎯Задание  
1. взять стенд https://github.com/erlong15/vagrant-bind 
- добавить еще один сервер client2
- завести в зоне dns.lab имена:
  * web1 - смотрит на клиент1
  * web2  смотрит на клиент2
- завести еще одну зону newdns.lab
- завести в ней запись
  * www - смотрит на обоих клиентов

2. настроить split-dns
- клиент1 - видит обе зоны, но в зоне dns.lab только web1
- клиент2 видит только dns.lab


Клиент 1
```
root@ubuntu:~# dig @172.20.1.40 web1.dns.lab 

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @172.20.1.40 web1.dns.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 62946
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 3fc367ff3b14484b010000006b141ad475bf1effc496d567 (good)
;; QUESTION SECTION:
;web1.dns.lab.                  IN      A

;; ANSWER SECTION:
web1.dns.lab.           3600    IN      A       172.20.1.60

;; Query time: 1 msec
;; SERVER: 172.20.1.40#53(172.20.1.40) (UDP)
;; WHEN: Sat Dec 05 14:08:20 UTC 2026
;; MSG SIZE  rcvd: 85

root@ubuntu:~# dig @172.20.1.50 web2.dns.lab 

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @172.20.1.50 web2.dns.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NXDOMAIN, id: 51694
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 1, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 4326c7342bca31cb010000006b141ad9457cfadb876daaaa (good)
;; QUESTION SECTION:
;web2.dns.lab.                  IN      A

;; AUTHORITY SECTION:
dns.lab.                600     IN      SOA     ns01.dns.lab. root.dns.lab. 2711201410 3600 600 86400 600

;; Query time: 4 msec
;; SERVER: 172.20.1.50#53(172.20.1.50) (UDP)
;; WHEN: Sat Dec 05 14:08:25 UTC 2026
;; MSG SIZE  rcvd: 115

root@ubuntu:~# dig @172.20.1.50 www.newdns.lab 

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @172.20.1.50 www.newdns.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 36541
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 0c29caa5d26618db010000006b141adc50a34df5f8e9a009 (good)
;; QUESTION SECTION:
;www.newdns.lab.                        IN      A

;; ANSWER SECTION:
www.newdns.lab.         3600    IN      A       172.20.1.60
www.newdns.lab.         3600    IN      A       172.20.2.10

;; Query time: 1 msec
;; SERVER: 172.20.1.50#53(172.20.1.50) (UDP)
;; WHEN: Sat Dec 05 14:08:28 UTC 2026
;; MSG SIZE  rcvd: 103

root@ubuntu:~# 
```



Клиент2
```
bazhenov@FE:~$ dig @172.20.1.40 web1.dns.lab

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @172.20.1.40 web1.dns.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 10660
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 09d160a991c8b3ac010000006b141b120bdb45575d694ffb (good)
;; QUESTION SECTION:
;web1.dns.lab.                  IN      A

;; ANSWER SECTION:
web1.dns.lab.           3600    IN      A       172.20.1.60

;; Query time: 1 msec
;; SERVER: 172.20.1.40#53(172.20.1.40) (UDP)
;; WHEN: Sat Dec 05 14:09:22 UTC 2026
;; MSG SIZE  rcvd: 85

bazhenov@FE:~$ dig @172.20.1.50 web2.dns.lab 

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @172.20.1.50 web2.dns.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 28302
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: ed8bd64889dd6d7b010000006b141b18225d18c6c49ea9bb (good)
;; QUESTION SECTION:
;web2.dns.lab.                  IN      A

;; ANSWER SECTION:
web2.dns.lab.           3600    IN      A       172.20.2.10

;; Query time: 1 msec
;; SERVER: 172.20.1.50#53(172.20.1.50) (UDP)
;; WHEN: Sat Dec 05 14:09:28 UTC 2026
;; MSG SIZE  rcvd: 85

bazhenov@FE:~$ dig @172.20.1.50 www.newdns.lab 
;; communications error to 172.20.1.50#53: timed out
;; communications error to 172.20.1.50#53: timed out

; <<>> DiG 9.18.39-0ubuntu0.24.04.9-Ubuntu <<>> @172.20.1.50 www.newdns.lab
; (1 server found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL, id: 24868
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 8f5bb161eecf7e78010000006b141b2e17d90b1765b88925 (good)
;; QUESTION SECTION:
;www.newdns.lab.                        IN      A

;; Query time: 1993 msec
;; SERVER: 172.20.1.50#53(172.20.1.50) (UDP)
;; WHEN: Sat Dec 05 14:09:50 UTC 2026
;; MSG SIZE  rcvd: 71

bazhenov@FE:~$ 
```
