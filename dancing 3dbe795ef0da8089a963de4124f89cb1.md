# dancing

step 1connect

1. downloads pvn 
2. open terminal
3. cd ~/Downloads
4. Ls
5. sudo openvpn target
6. Password

Step 2 enumeration 

- [ ]  nmap target
- [ ]  Get this

![temp_1789370373957.jpg](dancing/temp_1789370373957.jpg)

- [ ]  check the all port and service/version
- [ ]  search  445 port  used for ？
- get this ：Port 445 is used for direct, modern Server Message Block (SMB) communication over TCP/IP networks. [1] (https://www.pentestpad.com/port-exploit/port-445-smb-server-message-block)  by google
    - [ ]  search 135 port used for=Port 135 is **used for Microsoft's Remote Procedure Call (RPC) Endpoint Mapper.AND SO ON**
    - [ ]  Search what tools in SMB or RPC
        - Like Linux tools interact with SMB/RPC
        - Get this smbclient /rpcclient
    - [ ]  Check the smbclient  help
    - [ ]  Use the smbclient -L target
- and check the smb tools interact with linux
    - will get smbclient…
- smbclient -L target

You will found the four smbclient shares_name :

- ADMIN$
- C$
- IPC$
- WorkShares

 Step 3 

check smbclient connect share syntax(格式） in Google

- smbclient //host/share_name -U username

That smbclient //target/

- ADMIN$
- C$
- IPC$
- WorkShares(check which one can login without/blank password)

AND   ls(list)

- Get    Amy.J and James.P

**`$*check help in smbclient To determine which one is for reading/opening the table of contents$check help in smbclient To determine which one is for reading/opening the table of contents*`** 

Found cd

- [ ]  cd Amy.j/James.P
- [ ]  Ls
    - Find ./../flag.txt
    

Use command get=downloads and quit than use command cat flag txt