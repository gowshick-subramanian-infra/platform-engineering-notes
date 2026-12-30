# Types of servers: what happens when you send money

`Infrastructure basics` · `Concept` · `Beginner`

You tap "Send" in your banking app, and a few seconds later it's done. In between, several servers each do one small job. This page follows the money and explains each one.

![Animated: a coin moves from a phone through nine servers, each shown as a person or object: a phone book, traffic police, front desk, security guard, manager, sticky note, bank vault, other banks and a messenger](../images/types-of-servers-animated.svg)

*The picture moves by itself. Follow the coin and read the line at the bottom. It starts again after 36 seconds.*

> This is a simplified example. A real bank has many more parts, such as fraud checks, firewalls and a second data centre.

## What is a server?

A **server** is a program that waits for requests and answers them. People also use the word for the computer it runs on. One computer can run several servers, and one busy server can run on many computers.

It's like a restaurant: the waiter, the chef and the cashier each have one job, and your meal needs all of them.

## All the servers, and what each one does

**Part of your transfer.** The numbers match the moving picture above.

| # | Server | Think of it as | What it does | Examples |
|---|---|---|---|---|
| 1 | **DNS server** | The phone book | Turns a name like `bank.example.com` into an IP address, which is the number computers use to find each other | BIND, Route 53 |
| 2 | **Load balancer** | The traffic police | Receives every request and sends it to a server that's healthy and not too busy | HAProxy, AWS ELB |
| 3 | **Web server or API gateway** | The front desk | Receives the secure (HTTPS) request, sends back pages and images, and passes the rest to the application server | NGINX, Apache |
| 4 | **Authentication server** | The security guard | Checks who you are with a password, OTP or fingerprint, and keeps you logged in for a while | Keycloak, Active Directory |
| 5 | **Application server** | The manager | Runs the bank's rules: is the balance enough, is it under the limit, does it look like fraud? | Tomcat, JBoss |
| 6 | **Cache server** | The sticky note | Keeps copies of data that's needed often, such as your name or branch details, so the database has less work | Redis, Memcached |
| 7 | **Database server** | The bank vault | Keeps the official record of accounts, balances and every transfer | Oracle, PostgreSQL, MySQL |
| 8 | **Payment network** | The road to other banks | Carries the transfer to the other bank and brings back the result. It's a service shared by banks, not one server | UPI, IMPS, NEFT |
| 9 | **Notification server** | The messenger | Tells you the result by SMS, email or app alert | Amazon SNS, Postfix |

**Working behind the scenes.** These aren't part of your transfer, but the bank couldn't run without them.

| # | Server | Think of it as | What it does | Examples |
|---|---|---|---|---|
| 10 | **File server** | The filing cabinet | Stores shared files, such as statements and reports | Samba, Windows File Server |
| 11 | **Proxy server** | The gatekeeper | Stands between staff and the internet, and checks or blocks traffic | Squid |
| 12 | **DHCP server** | The receptionist giving out badges | Gives each computer or ATM in the network its own IP address | Kea, Windows DHCP |
| 13 | **Backup server** | The spare key | Keeps copies of databases and settings, so they can be restored after a problem | Veeam, Bacula |

**Three things people often mix up**

- **DNS isn't on the road.** Your phone asks DNS for the address first, gets an answer, and then contacts the bank directly.
- **The application server does the talking.** The cache, database and payment network don't pass the request along to each other. The application server asks each one.
- **The cache isn't the truth.** It's a fast copy. For something like your balance, the bank must check the database before moving money.

## Will it go through?

The picture above shows **who** does each job. This one shows **what decides** the result.

![Flow chart: after finding the bank and a free server, three questions decide the transfer. Is it really you, is there enough money, and does the other bank say yes. Each no stops the transfer safely](../images/transfer-decisions-flow.svg)

1. **Is it really you?** If not, nothing is sent and you log in again.
2. **Is there enough money?** The bank also checks your daily limit here. If either check fails, the transfer is refused and the money stays with you.
3. **Does the other bank say yes?** The account may be closed, or not exist. Then the money comes back to you, which can take longer than the transfer itself. If you typed a number that belongs to **someone else**, the transfer can go through to them, so always check it first.

## Two that sound the same

**Proxy or reverse proxy?** A **proxy** stands in front of the users. A **reverse proxy** stands in front of the servers. NGINX, number 3 in the list, is often used as a reverse proxy.

## UPI, IMPS, NEFT or RTGS?

These are ways to move money between banks in India, not servers.

| Name | How it works |
|---|---|
| **UPI, IMPS** | Sent straight away. Used for everyday payments |
| **NEFT** | Sent in batches through the day |
| **RTGS** | Sent one by one, straight away. For large amounts, [₹2 lakh or more](https://rbi.org.in/SCRIPts/FAQDisplay.aspx?Id=65) |

So a small everyday transfer can't go by RTGS.

## What if one of them stops?

| What stops | What you'd notice |
|---|---|
| DNS | The app can't find the bank at all |
| One web server | Nothing. The load balancer uses another one |
| Authentication | Nobody can log in |
| Cache | Usually just slower, but the database gets much busier |
| Database | No transfers |
| Notification | The money moves, but the SMS is late |

This is why important servers run as two or more copies.

**What if the connection drops after you tap Send?** The app shouldn't simply send it again, or you might pay twice. Banks give each transfer its own number, so the same one isn't processed two times.

## The same jobs in Kubernetes

| Job | In Kubernetes | In OpenShift |
|---|---|---|
| Names inside the cluster | CoreDNS | OpenShift DNS, which uses CoreDNS |
| Load balancing | Service, Ingress or Gateway | Service, Route |
| Web and application servers | Deployment | Deployment |
| Database | StatefulSet, or a database outside the cluster | The same |
| Login to the cluster | An outside identity provider | Built-in OAuth server, connected to one |
| Files | PersistentVolume | PersistentVolume |

Ready for that part? Go to [Start here](../start-here.md).

## Try it yourself

You can do steps 1 and 3 from your own computer:

```bash
nslookup example.com              # step 1: ask DNS for the address
curl -I https://example.com       # step 3: ask the web server for a page's headers
```

In the second answer, `200` means it worked.

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                   WHICH SERVER DOES WHAT WHEN YOU SEND MONEY
================================================================================

[ 1. REACH THE BANK ]
=====================
Purpose: Find the bank, and get to a free server.

  YOU TAP SEND
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. DNS Server                                                                │
│    - Your phone asks: where is bank.example.com?                             │
│    - DNS answers with an IP address. The money never passes through DNS.     │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Load Balancer                                                             │
│    - Receives the request, and picks a healthy server.                       │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Web Server or API Gateway                                                 │
│    - Handles HTTPS, and passes the request to the application server.        │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. CHECK AND DECIDE ]
=======================
Purpose: Make sure that this transfer is allowed.

  THE REQUEST IS INSIDE THE BANK
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Authentication Server                                                     │
│    - Is it really you?                                                       │
│    - No: nothing is sent. You log in again.                                  │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Application Server                                                        │
│    - Runs the bank's rules. It asks the other servers one by one:            │
│        Cache server    : quick copies, such as your name                     │
│        Database server : the official balance                                │
│    - Not enough money, or over the limit: the transfer is refused.           │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. MOVE THE MONEY AND TELL YOU ]
==================================
Purpose: Finish the transfer, and report the result.

  THE TRANSFER IS ALLOWED
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Payment Network                                                           │
│    - Carries the transfer to the other bank.                                 │
│    - The other bank says no: the money comes back to you.                    │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Database Server                                                           │
│    - Keeps the official record of the transfer.                              │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Notification Server                                                       │
│    - Sends the SMS, email or app alert.                                      │
│    - No SMS doesn't mean that the transfer failed. Check your balance.       │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. Does your transfer pass through the DNS server?</summary>

No. DNS only gives your phone the address. The phone then contacts the bank directly.
</details>

<details><summary>2. Your money has gone, but there's no SMS. Did the transfer fail?</summary>

Not necessarily. The notification server has a separate job. Check your balance or transaction list before trying again.
</details>

<details><summary>3. Why not keep balances only in the cache? It's faster.</summary>

A cache holds copies and can lose them. Money needs one official record, and that's the database.
</details>

## Remember this

Each server does one job well. When something breaks, ask "which job isn't being done?" and you'll know where to look.
