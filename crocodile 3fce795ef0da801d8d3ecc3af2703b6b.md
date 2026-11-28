# crocodile

Task 1**Hint/**

What Nmap scanning switch employs the use of default scripts during a scan?

-sC   

> nmap -sV -sC <target IP >
> 

Task 2Hint
What service version is found to be running on port 21?

-vsftpd 3.0.3 

> service  <ftp>
> 

<aside>
💡

FTP stands for **File Transfer Protocol**. It’s a way for a client and server to transfer files over a network. FTP commonly uses **port 21** for its control connection.

In your scan notes, **vsftpd 3.0.3** is the FTP server software found on port 21. Traditional FTP doesn’t encrypt traffic; **SFTP** and **FTPS** are different options that add encryption.

</aside>

Task 3Hint
What FTP code is returned to us for the "Anonymous FTP login allowed" message?

-230 

> ftp-anon: Anonymous FTP login allowed (ftp code 230)
> 

<aside>
💡

The FTP response code is **230** (not **-230**). It means the login was successful—here, that anonymous FTP login was allowed.

</aside>

Task 4Hint
After connecting to the FTP server using the ftp client, what username do we provide when prompted to log in anonymously?

-anonymous

> how to connect ftp ?
> 

<aside>
💡

ftp <target IP>

</aside>

Task 5**Hint**

After connecting to the FTP server anonymously, what command can we use to download the files we find on the FTP server?

-get

> before used the switch we need use ls/ls -la/ls -r to list the file
> 

<aside>
💡

allowed.userlist.passwd

allowed.userlist

</aside>

Task 6Hint
What is one of the higher-privilege sounding usernames in 'allowed.userlist' that we download from the FTP server?

-admin

> use cat to read the content after get
> 

<aside>
💡

`cat` is a Linux command whose name comes from **“concatenate.”** It can display a file’s contents in the terminal, or join files together.

For example, after downloading `allowed.userlist`, run:

```bash
cat allowed.userlist
```

That prints the file’s contents so you can read the usernames.

</aside>

Task 7Hint
What version of Apache HTTP Server is running on the target host?

-Apache httpd 2.4.41 

> nmap -sC -sV <target IP>
> 

Task 8**Hint**

What switch can we use with Gobuster to specify we are looking for specific filetypes?

- -X

> gobuster dir -`u` http://<target IP> -w <target path> -x php,html
> 

<aside>
💡

In Gobuster, `-x` tells it which file extensions to look for. For example, `-x php,html` makes it check for files ending in `.php` and `.html`, such as `index.php` or `about.html`.[1](crocodile%203fce795ef0da801d8d3ecc3af2703b6b.md)

</aside>

Task 9Hint
Which PHP file can we identify with directory brute force that will provide the opportunity to authenticate to the web service?

-login.php

---

<u>`*to complete above ,flag will be found*`</u> 

```jsx
tips to interact with the webpage in google we use this ways
```

```jsx
http://<target IP>/login.php
```