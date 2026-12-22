# TryHackMe Pre Security: Modules 1 and 2

Notes from the TryHackMe Pre Security path (Introduction to Cyber Security, Computer Fundamentals, and the web basics).

---

## 1. Introduction to Cyber Security

### Offensive security (red team)
Thinking like an attacker to find weaknesses before real hackers do. Done with permission.
- Roles: penetration tester, red teamer

### Defensive security (blue team)
Noticing hackers, protecting the company and stopping attacks. People in this side are called defenders.
- Defenders review (triage) incoming alerts to spot the ones that show a hack might be happening
- Roles: SOC analyst, threat intelligence researcher, incident responder

**SOC** = Security Operations Center, the team that monitors and responds to threats.

Mindset: stay curious and keep an open mind.

---

## 2. Computer Fundamentals

### Parts and their function

| Part | Full name | What it does |
| --- | --- | --- |
| CPU | Central Processing Unit | Processes every program, click and instruction, and tells the other components what to do |
| RAM | Random Access Memory | Temporarily stores the data the computer is using right now so it can be accessed quickly. Contents are lost when the power is switched off |
| Storage (HDD/SSD) | Hard disk / solid state drive | Keeps data permanently, even with the power off |
| Motherboard | | Connects all the parts so they can talk to each other |
| PSU | Power Supply Unit | Takes electricity from the wall and converts it into the right voltage for the other components |

### Computer types
- **Workstation:** a powerful computer for heavy jobs, for example editing 4K surveillance video
- **IoT devices:** everyday devices that connect to a network (cameras, smart speakers, sensors)

### Early networks
ARPANET, CYCLADES, NPL, NSFNET: the networks that led to today's internet.

---

## 3. Client-Server Basics

- **Client:** the device that asks for something (your browser)
- **Server:** the device that answers (the computer hosting a website)
- The **client always starts (initiates) the request**
- Example: Alice (client) passes her request to Bob (server), who processes it and sends back a response
- **Request and response:** the browser requests a webpage from the server, and the server sends the webpage back

**Protocol:** the rules that define how a client communicates with a server.

**Port:** a numbered door (0 to 65535) that tells the server which service the client wants to reach.

| Port | Service |
| --- | --- |
| 22 | SSH (secure remote login) |
| 53 | DNS |
| 80 | HTTP |
| 443 | HTTPS |

---

## 4. How the web works

### DNS (Domain Name System)
Turns a website name into an IP address, like a phone book for the internet.

`tryhackme.com` -> DNS lookup -> IP address (Internet Protocol address, the server's location)

### HTTP vs HTTPS
- **HTTP** = Hypertext Transfer Protocol, the rules for sending web pages
- **HTTPS** = HTTP Secure, the same thing but **encrypted**, so others on the network cannot read it

### HTTP methods (9)

| Method | What it does |
| --- | --- |
| **GET** | Read data (load a page) |
| **POST** | Send new data (submit a form) |
| **PUT** | Update or replace data |
| **DELETE** | Remove data |
| PATCH | Partly update data |
| HEAD | Like GET, but only returns the headers |
| OPTIONS | Asks which methods the server allows |
| CONNECT | Opens a tunnel (used by proxies) |
| TRACE | Echoes the request back (for testing) |

The first four are the ones to know well.

### Parts of a URL
Example: `https://tryhackme.com/login`

| Part | Example | Meaning |
| --- | --- | --- |
| Scheme | `https` | Which protocol to use |
| Host | `tryhackme.com` | The server we request from |
| Path / file name | `/login` | Which page or file we want |

### The server's response
- **Address:** the IP address the host name resolved to
- **Status code:** whether the request worked

| Code | Meaning |
| --- | --- |
| 200 | OK, it worked |
| 404 | Not found |
| 500 | Server error |

---

## 5. Virtualisation

**Hypervisor:** the core technology behind virtualisation. It lets multiple virtual machines share one physical computer.
- Divides one physical computer into multiple virtual ones
- Gives each VM its own share of CPU, memory and storage
- Creates and manages lab machines

**VM (virtual machine):** a virtual computer with its own full operating system.

### Two types of hypervisor

| Type | Runs on | Used for | Examples |
| --- | --- | --- | --- |
| Type 1 | Directly on the hardware (bare metal) | Data centres, cloud | VMware ESXi, Microsoft Hyper-V |
| Type 2 | On top of an existing OS | Testing, learning, small setups | VirtualBox (my lab), VMware Workstation |

### Containers
- A lightweight, isolated environment for running an app
- **Container image:** the blueprint or template a container is made from
- **Key difference from a VM:** a VM has its own full operating system; a container shares the host's operating system and only packages the app, which makes it lighter and faster to start

```
VMs:                          Containers:
+-------------+-------------+    +--------+--------+--------+
|    VM A     |    VM B     |    | App 1  | App 2  | App 3  |
|  (own OS)   |  (own OS)   |    +--------+--------+--------+
+-------------+-------------+    |     Container engine     |
|        Hypervisor         |    +--------------------------+
+---------------------------+    |        Host OS           |
|     Physical server       |    +--------------------------+
+---------------------------+    |     Physical server      |
                                 +--------------------------+
```

---

## 6. Cloud Computing

### Benefits
- Scalability (grow or shrink as needed)
- On-demand self-service
- Pay only for what you use
- High availability
- Global access
- Security, but it is **shared** (see below)

### Types of cloud

| Type | Typical users |
| --- | --- |
| Public cloud | Startups, global apps; affordable |
| Private cloud | Banks, healthcare; sensitive data |
| Hybrid cloud | E-commerce platforms; mix of both |

### Service models

| Model | Analogy | What you get | Example |
| --- | --- | --- | --- |
| IaaS (Infrastructure as a Service) | Empty apartment | Rent raw computing resources (servers, storage, networks) and manage the rest yourself | AWS EC2 |
| PaaS (Platform as a Service) | Semi-furnished apartment | A ready platform to run your own code | Heroku, Google App Engine |
| SaaS (Software as a Service) | Hotel | A finished app; you just use it | Gmail |

### Shared responsibility model
- The **cloud provider** secures the hardware and data centres
- **You** secure what you put in the cloud: settings, data, user accounts and passwords
- Most cloud breaches come from the customer's side, such as a misconfigured storage bucket

### AWS EC2
- EC2 = a virtual computer (server) in AWS
- Instance type = its size and power, for example t2, t3, m5

---

## Quick review
1. What is the difference between offensive and defensive security?
2. What is lost from RAM when the power goes off, and why does that matter?
3. Who starts the conversation in the client-server model?
4. What does DNS turn a name into?
5. Why is HTTPS safer than HTTP?
6. Which port does HTTPS use?
7. Is VirtualBox a Type 1 or Type 2 hypervisor?
8. How is a container different from a VM?
9. Gmail is which cloud model?
10. In the cloud, who is responsible for a misconfigured storage bucket?
