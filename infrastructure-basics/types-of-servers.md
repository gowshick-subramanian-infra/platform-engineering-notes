# Types of servers: what happens when you send money

`Infrastructure basics` · `Concept` · `Beginner`

You tap "Send" in your banking app, and a few seconds later it's done. In between, several servers each do one small job. This page follows the money and explains each one.

![Animated: a coin moves from a phone through nine servers, each shown as a person or object: a phone book, traffic police, front desk, security guard, manager, sticky note, bank vault, other banks and a messenger](../images/types-of-servers-animated.svg)

*The picture moves by itself. Follow the coin and read the line at the bottom. It starts again after 36 seconds.*

> This is a simplified example. A real bank has many more parts, such as fraud checks, firewalls and a second data centre.

## What is a server?

A **server** is a program that waits for requests and answers them. People also use the word for the computer it runs on. One computer can run several servers, and one busy server can run on many computers.

It's like a restaurant: the waiter, the chef and the cashier each have one job, and your meal needs all of them.

## Follow the money

| Step | Server | What it does | Examples |
|---|---|---|---|
| 1 | **DNS**: the phone book | Turns a name like `bank.example.com` into an address the phone can use | BIND, Route 53 |
| 2 | **Load balancer**: the traffic police | Receives the request and picks a healthy server to handle it | HAProxy, AWS ELB |
| 3 | **Web server or API gateway**: the front desk | Receives the request and passes it to the right place | NGINX, Apache |
| 4 | **Authentication**: the security guard | Checks that you are who you say you are | Keycloak, Active Directory |
| 5 | **Application**: the manager | Checks your balance, limits and the bank's rules | Spring Boot, JBoss |
| 6 | **Cache**: the sticky note | Keeps copies of data that's needed often, so it's quick to read | Redis, Memcached |
| 7 | **Database**: the bank vault | Keeps the official record of balances and transfers | Oracle, PostgreSQL |
| 8 | **Payment network**: the road to other banks | Moves the money to the other bank | UPI, IMPS, NEFT |
| 9 | **Notification**: the messenger | Sends you the SMS, email or app alert | Amazon SNS, Postfix |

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

## Behind the scenes

These aren't part of your transfer, but the bank couldn't run without them.

| Server | What it does | Examples |
|---|---|---|
| **File** | Stores shared files, such as statements and reports | Samba, Windows File Server |
| **Proxy** | Stands between staff and the internet, and checks the traffic | Squid |
| **DHCP** | Gives each device in an office an IP address | Kea, Windows DHCP |
| **Backup** | Keeps copies, so data can be restored after a problem | Veeam, Bacula |

**Proxy or reverse proxy?** A **proxy** stands in front of the users. A **reverse proxy** stands in front of the servers. NGINX in step 3 is a reverse proxy.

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
