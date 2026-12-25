# HawkEye Lab
---
Q1 : How many packets does the capture have?


(Image#1.jpeg)

ans : ```4003```

---

Q2 : At what time was the first packet captured?


(Image#2.jpeg)




ans : ```2019-04-10 20:37:07 utc```

---

Q3 : What is the duration of the capture?

(Image#2.jpeg)

ans : ```01:03:41```

---

Q4 : What is the most active computer at the link level?


(Image#3.jpeg)

ans : ```00:08:02:1c:47:ae```

---

Q5 : Manufacturer of the NIC of the most active system at the link level?


(Image#4.jpeg)

ans : ```Hewlett-Packard```

---

Q6 : Where is the headquarter of the company that manufactured the NIC of the most active computer at the link level?


(Image#5.jpeg)

ans : ```Palo Alto```

---

Q7 : The organization works with private addressing and netmask /24. How many computers in the organization are involved in the capture?

(Image#6.jpeg)


ans : ```3```

---

Q8 : What is the name of the most active computer at the network level?


(Image#7.jpeg)


ans : ```Beijing-5cd1-PC```

--- 

Q9 : What is the IP of the organization's DNS server?

(Image#8.jpeg)


ans : ```10.4.10.4```

---

Q10 : What domain is the victim asking about in packet 204?

(Image#9.jpeg)


ans : ```proforma-invoices.com```

---

Q11: What is the IP of the domain in the previous question?

(Image#10.jpeg)

ans : ```217.182.138.150```

--- 

Q12 : Indicate the country to which the IP in the previous section belongs.

(Image#11.jpeg)

ans : ````France```

---

Q13 : What operating system does the victim's computer run?

(Image#12.jpeg)

flag : ```Windows NT 6.1```

---

Q14 : What is the name of the malicious file downloaded by the accountant?

(Image#13.jpeg)

ans : ```tkraw_Protected99.exe```

---

Q15 : What is the md5 hash of the downloaded file?

(Image#14.jpeg)

```python
╭─   nart   ~/haw                                                                                                              127 ✘  01:54:34 AM  ─╮
╰─❯ md5sum tkraw_Protected99.exe                                                                                                                           ─╯
71826ba081e303866ce2a2534491a2f7  tkraw_Protected99.exe
```
ans : ```71826ba081e303866ce2a2534491a2f7```
---

Q16 : What software runs the webserver that hosts the malware?

(Image#15.jpeg)

ans : ```Litespeed```

---

Q17 : What is the public IP of the victim's computer?

(Image#16.jpeg)

ans : ```173.66.146.112```

---

Q18 : In which country is the email server to which the stolen information is sent?

(Image#17.jpeg)

ans : ```United States```

---

Q19 : Analyzing the first extraction of information. What software runs the email server to which the stolen data is sent?


(Image#18.jpeg)

ans : ```Exim 4.91```

---

Q20 : To which email account is the stolen information sent?

(Image#19.jpeg)

ans : ```sales.del@macwinlogistics.in```

---

Q21 : What is the password used by the malware to send the email?


ans : ```Sales@23```

---

Q22 : Which malware variant exfiltrated the data?

(Image#21.jpeg)

ans : ```Reborn v9```

---

Q23 : What are the bankofamerica access credentials? (username:password)

](Image#22.jpeg)

ans : ```roman.mcguire:P@ssw0rd$```

--- 
Q24 : Every how many minutes does the collected data get exfiltrated?

(Image#23.jpeg)

ans : ```10```
