# fawn

FTP File Transfer Protocol文件传输协议

---

port 21/tcp Original and unencrypted

telent Remote login/operation

---

port 23/tcp Original and unencrypted

1. 下载VPN
2. open terminal
- cd  ~/Downloads
- ls
- sudo open vpn stating….
- fill password

 [3.open](http://3.open) second terminal 

- [ ]  ping target IP 确保连接
- [ ]  nmap target IP 扫描port
- port        state         service

![temp_1789212801197.jpg](fawn/temp_1789212801197.jpg)

- 21/tcp    open        ftp
- [ ]  nmap  -sV targetIP （查version）
- 

![temp_1789213442669.jpg](fawn/temp_1789213442669.jpg)

- [ ]  连接ftp
- ftp target IP
- account name ：anonymous「匿名账号 Anonymous account」
- password （blank/-
- ls 「list出目录」
- get flag.txt（get：downloads flag.txt）
- bye （Launch the current link (ftp)
- cat flag.txt（读取）