# reeder

nmap target   ：失败  not shown :1000 closed tcp ports 

Nmap target 默认扫1000个常见而显示not shown ：不在这1000个所以使用

- (-p-=All 65353 ports)+(—min-rate 5000)5000 per second at the most
- nmap -p- —min-rate 5000 target

6379/tcp open redis 

nmap -p 6379 -sV  target

redis key-value store 5.0.7

check *What is Redis and what are its tools*?

redis-cli

check *How to connect to Redis CLI*

# 1. Connect to local Redis (Default: 127.0.0.1:6379)redis-cli
# 2. Connect to a remote Redis serverredis-cli -h <hostname_or_ip> -p <port>
# 3. Connect to a password-protected Redis serverredis-cli -h <hostname_or_ip> -p <port> -a <password>
# 4. Connect securely over TLSredis-cli -h <hostname_or_ip> -p <port> --tls -a <password>

KEYS *

KEYS name

- Temp
- Numb
- Flag
- Stor

You will need to perform for each key a "type" command:

> type <key>
and depending on the response perform:
> 

for "string": get <key>
for "hash": hgetall <key>
for "list": lrange <key> 0 -1
for "set": smembers <key>
for "zset": zrange <key> 0 -1 withscores

get flag To get the flag