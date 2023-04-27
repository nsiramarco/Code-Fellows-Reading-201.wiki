# SMB Port
Server Message Block Protocol (SMB Protocol) = A way for computers to communicate with each other. Requires an open port 139 and 445  on a computer or server to communicate.

SMB Protocol a client-server communication protocol that is used for sharing access to files, printers, serial ports, and data on a network. It can also carry transaction protocols for authenticated inter-process communication.

###  How it works:
 - client make a request & server responds accordingly also known as RESPONSE-REQUEST PROTOCOL
 - Once connection is established it enables users or applications to make request to the file server and access resources. 
    - Read, write, move, create, and update

### SMB Port Dialects:
- SMB 1.0 (1984)
- Samba (1992)
- CIFS (1996)
- NQ (1998)
- Netsmb (2004)
- SMB 2.0 (2006)
- Tuxera SMB (2009)
- Likewise (2009)
- SMB 2.1 (2010)
- SMB 3.0 (2012)
- MoSMB (2012)
- SMB 3.02 (2014)
- SMB 3.1.1 (2015)

### Ports 139 and 445:
- Port 139 ex: printers and serial ports
- Port 445 (newer version) over the Internet, also use IP addresses 

### Dangerous?
- They are known issues with the ports being exposed to the internet
    - check with netstat command
- most dangerous: wormable ports
- Early versions of SMB protocol exploited by WannaCry ransomware (automatically) through zero day exploit called EternalBlue

### How to Secure?
- Ports 135-139 and 445 are not safe to publicly expose
- Patch: keep system up to date to avoid current known vulnerabilities
- Back up 
- Firewall or Endpoint Protection
- Use VPN
- Implement Virtual Local Area Networks (VLANs)
- Use MAC Address Filtering: to prevent access to your network






## References
https://www.upguard.com/blog/smb-port

#### optional
[A+ CERTIFICATION CHEAT SHEET](https://gcit.enschool.org/ourpages/auto/2017/8/2/56105037/220%20901%20Cheat%20Sheet%202017.pdf)

[Microsoft Command Line Tools – CompTIA A+ 220-1002 – 1.4 ](https://www.professormesser.com/free-a-plus-training/220-1002/microsoft-command-line-tools/)