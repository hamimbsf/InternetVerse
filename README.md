## How the internet really works

# Internet

ধরো তুমি তোমার ফোন থেকে কোনো বন্ধুকে একটা মেসেজ পাঠালে –

1. প্রথমে সেই মেসেজটা ভেঙে ছোট ছোট ডাটা প্যাকেট বানানো হবে।

2. যেহেতু ফোনে কোনো তার থাকে না, তাই এই ডাটা প্যাকেটগুলো রেডিও তরঙ্গ (signal) আকারে নিকটবর্তী মোবাইল টাওয়ারে পৌঁছাবে।

3. টাওয়ারে পৌঁছানোর পর সেই ডাটাগুলো তার দিয়ে ISP (Internet Service Provider)-এর কাছে পাঠানো হবে।

4. ISP চেক করবে ডাটা কোথায় পাঠাতে হবে। তারা নির্ধারণ করবে সঠিক রুট (পথ) কোনটা হবে।

5. যদি যাকে মেসেজ পাঠাচ্ছো সে তোমার দেশের ভেতরেই থাকে, তাহলে ডাটা তোমার বন্ধুর ISP হয়ে একইভাবে টাওয়ার → ফোনে পৌঁছে যাবে।

6. কিন্তু যদি বন্ধু বিদেশে থাকে, তাহলে সেই ডাটা যাবে আন্তর্জাতিক কেবল (submarine cable/undersea cable) বা স্যাটেলাইট লিঙ্ক হয়ে তার দেশের ISP-এর কাছে। এরপর একই প্রসেসে বন্ধুর ফোনে পৌঁছে যাবে।

---

# DNS

এখানে DNS এর ভূমিকা হলো –

1. যখন তুমি কোনো অ্যাপ বা ওয়েবসাইটে ডাটা পাঠাতে চাও, তখন তোমার ISP (Internet Service Provider) প্রথমে দেখে ওই সার্ভারের IP Address কী।

2. ISP নিজে জানে না সব ওয়েবসাইটের IP Address, তাই সে DNS Server-এর কাছে জিজ্ঞেস করে: “www.example.com এর IP Address কী?”

3. DNS Server তখন সেই নামটাকে খুঁজে বের করে তার সাথে সম্পর্কিত IP Address ফিরিয়ে দেয়।

4. ISP সেই IP Address ব্যবহার করে ঠিক করে ডাটা কোন ফিজিক্যাল সার্ভারের দিকে পাঠাতে হবে।

5. তারপর ডাটা সেই সার্ভারে পৌঁছে যায় এবং রিপ্লাই একইভাবে ফিরে আসে।

---

তাহলে পুরো প্রসেস হইল: -->
message -> packet -> tower -> electric signal -> ISP -> DNS -> IP Address -> request forward -> message sent

# Internet Data Flow (সহজভাবে)

1. Message → তুমি ফোন থেকে মেসেজ পাঠালে।

2. Packet → মেসেজ ভেঙে ছোট ছোট ডাটা প্যাকেটে রূপান্তরিত হলো।

3. Tower → প্যাকেটগুলো রেডিও সিগন্যাল হয়ে কাছের মোবাইল টাওয়ারে পৌঁছালো।

4. Electric Signal → টাওয়ার থেকে সেই ডাটা ইলেকট্রিক তার দিয়ে পাঠানো হলো।

5. ISP (Internet Service Provider) → ডাটা তোমার ISP-তে এলো।

6. DNS Query → ISP জানতে চাইলো, “এই ডোমেইন/অ্যাপের IP Address কী?”

7. DNS Response → DNS সার্ভার সেই ডোমেইন নামকে IP Address-এ কনভার্ট করে দিলো।

8. Request Forward → ISP এখন জানে ডাটা কোন সার্ভারে পাঠাতে হবে, তাই ডাটা সঠিক সার্ভারে ফরোয়ার্ড করলো।

9. Message Delivered → সার্ভার ডাটা প্রসেস করে প্রাপক (তোমার বন্ধুর ফোনে) পাঠিয়ে দিলো।

---

# 🌐 History of Web (Web 1.0 → Web 3.0)

## Web 1.0 (1990 – 2004)

**Nickname:** _Read-Only Web_

- Static HTML websites
- Users could **only read**, no interaction
- Content created by companies/organizations
- Example: Yahoo (old), GeoCities, Netscape

👉 Think of it like an **online newspaper** – only reading, no contribution.

---

## Web 2.0 (2004 – Present)

**Nickname:** _Read and Write Web_

- Users can **create content** (blogs, social media, YouTube)
- Websites became **dynamic** (AJAX, JavaScript, APIs)
- Rise of social media & e-commerce
- Big tech companies (Google, Facebook, Amazon, Twitter) own the data

👉 Think of it like **Facebook/YouTube** – you can read, post, and interact.

---

## Web 3.0 (2015 – Future)

**Nickname:** _Read, Write and Own Web_

- Users can **own their data**
- Technologies: **Blockchain, Cryptocurrency, Smart Contracts, dApps, NFT, Metaverse**
- Decentralized → data not controlled by big companies
- Focus: **Privacy, Ownership, Decentralization**

👉 Think of it like a **decentralized Facebook** – where you own your data, not the company.

---

## 📌 Summary

- **Web 1.0** → Read (শুধু পড়া)
- **Web 2.0** → Read + Write (পড়া + লেখা)
- **Web 3.0** → Read + Write + Own (পড়া + লেখা + নিজের মালিকানা)

---

# 🖥️ How Computers Communicate with Each Other

## 1. Language of Communication → **Binary (0 & 1)**

- Computers only understand **bits (0 and 1)**.
- Every message or file is converted into binary data.

---

## 2. Rules of Communication → **Protocols**

- Communication happens through strict rules called **Protocols**.
- Examples:
  - **TCP/IP** → Splits data into packets & ensures delivery.
  - **HTTP/HTTPS** → For web communication.
  - **SMTP** → For sending emails.

---

## 3. Address System → **IP Address & MAC Address**

- Each computer has a unique **IP Address** (like `192.168.1.5`).
- Works like a **home address** for identifying devices.
- Each network card also has a **MAC Address** (physical identity).

---

## 4. Data Transfer → **Packets**

- Data is broken into small pieces called **Packets**.
- Each packet contains:
  - The data (message)
  - Sender IP
  - Receiver IP
  - Sequence number (order)
- Receiver computer reassembles all packets into the original data.

---

## 5. Medium → **Wired or Wireless**

- Data travels through:
  - **Wired:** Ethernet Cable, Optical Fiber
  - **Wireless:** WiFi, Mobile Networks, Satellite

---

## 6. DNS → Domain Name System

- Humans use names like `www.google.com`.
- Computers use IP addresses like `142.250.190.14`.
- **DNS** converts domain names into IP addresses.

---

## 7. Final Delivery (Step by Step)

1. **Message** is created on Computer A.
2. Message is broken into **Packets**.
3. **TCP/IP** protocol ensures correct transfer.
4. Packets are tagged with **IP Addresses**.
5. If needed, **DNS** resolves domain name → IP.
6. Packets travel through cables/wireless.
7. Computer B **reassembles** packets into the original message.

---

## 📌 In Short:

**Message → Binary → Packets → Protocol (TCP/IP) → Address (IP) → Medium (Cable/WiFi) → Receiver Computer**

---

# 🌐 Domain Name, IP Address, MAC Address & Routing

## 1. Domain Name

- A **human-friendly name** used to identify websites.
- It’s basically a nickname that represents an IP address.
- Example: `www.google.com`, `facebook.com`

👉 **Domain Name = Website nickname**

---

## 2. IP Address (Internet Protocol Address)

- A **unique number** assigned to each device/server on a network.
- Used for identifying and sending data over the internet.
- Examples:
  - IPv4: `142.250.190.14`
  - IPv6: `2404:6800:4004::200e`

👉 **IP Address = Home address**

---

## 3. MAC Address (Media Access Control)

- A **hardware-unique ID** assigned to every network card (WiFi card, Ethernet card).
- Unlike IP, it usually doesn’t change (permanent).
- Example: `00:1A:2B:3C:4D:5E`

👉 **MAC Address = Door number (unique hardware ID)**

---

## 4. Routing

- The process of **deciding the best path** for data packets to travel across networks.
- Each router checks the **destination IP address** and forwards the packet to the next router on the path.
- Works like GPS for the internet.

👉 **Routing = Google Maps for data packets**

---

## 📌 Quick Comparison

| Concept     | What it means                        | Example                 | Analogy                  |
| ----------- | ------------------------------------ | ----------------------- | ------------------------ |
| Domain Name | Human-friendly name for websites     | `google.com`            | Nickname                 |
| IP Address  | Unique number for devices/servers    | `142.250.190.14`        | Home address             |
| MAC Address | Hardware-unique ID of a network card | `00:1A:2B:3C:4D:5E`     | Door number              |
| Routing     | Path selection for data packets      | Routers forwarding data | Google Maps (directions) |
