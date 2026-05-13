# CD-OpenWire_Lab-Writeup

**Description:** *Investigate a Java deserialization vulnerability in Apache ActiveMQ that enables remote code execution through insecure class loading.*

We are presented with a `.pcap` file in this investigation:

<img width="2537" height="572" alt="image" src="https://github.com/user-attachments/assets/27e9c7c0-cef3-4716-95be-89cad87ea8b1" />

## 1. By identifying the C2 IP, we can block traffic to and from this IP, helping to contain the breach and prevent further data exfiltration or command execution. Can you provide the IP of the C2 server that communicated with our server?

After a quick look, I spotted that our presumable victim downloaded a suspicious `.xml` file from the C2 IP. That same IP is later used for data exfiltration:

<img width="847" height="628" alt="image" src="https://github.com/user-attachments/assets/0ac7bbf4-4653-40f1-8574-7561314f0464" />

## 2. Initial entry points are critical to trace the attack vector back. What is the port number of the service the adversary exploited?

I was a little lost here, but then remembered the lab name and investigated the OpenWire traffic, so the port number is deduced:

<img width="872" height="60" alt="image" src="https://github.com/user-attachments/assets/a6ebb3a9-6d17-408f-b9c7-c6659d41ea09" />

## 3. Following up on the previous question, what is the name of the service found to be vulnerable?

Next, we jump into the TCP Stream to check for useful strings:

<img width="1173" height="117" alt="image" src="https://github.com/user-attachments/assets/2798a031-4b13-4955-a538-023363934c22" />

Also, the lab description is a huge hint: Apache ActiveMQ.

## 4. The attacker's infrastructure often involves multiple components. What is the IP of the second C2 server?

There are not a lot of endpoints in the stream, so this can easily be guessed by looking at some initial traffic, but if we examine the GET request for `invoice.xml` further:

<img width="1072" height="683" alt="image" src="https://github.com/user-attachments/assets/231d2418-0255-4afc-98fd-be08d230217f" />

We discover that there is actually a second server from which the malware is fetched.

## 5. Attackers usually leave traces on the disk. What is the name of the reverse shell executable dropped on the server?

Answered in the previous question, the malware disguises itself as docker.

## 6. What Java class was invoked by the XML file to run the exploit?

Again, we simply look at the XML itself and discover the answer in the `class="java.lang.ProcessBuilder"` field.

## 7. To better understand the specific security flaw exploited, can you identify the CVE identifier associated with this vulnerability?

I simply googled `java.lang.ProcessBuilder xml cve`, and the first result seems like the answer:

<img width="1852" height="497" alt="image" src="https://github.com/user-attachments/assets/fbb655ff-0b9b-4bc2-93e2-c40f7538eed6" />

## 8. The vendor addressed the vulnerability by adding a validation step to ensure that only valid Throwable classes can be instantiated, preventing exploitation. In which Java class and method was this validation step added?

The question is very easy, as it includes a link to GitHub changes for the official Apache ActiveMQ repo:

<img width="1218" height="272" alt="image" src="https://github.com/user-attachments/assets/17ec4379-1d3c-43e5-b014-5e52c7777642" />

But we can also find the answer very quickly like this:

<img width="1156" height="856" alt="image" src="https://github.com/user-attachments/assets/d9ebc9cf-6fec-46df-9c76-983193dd1ee0" />

Overall, this was a very quick and relatively easy lab. When you're working with only one specific CVE in a `.pcap`, you can spot it fast. What was more interesting here is the whole attack process and the reading about the XML :).
