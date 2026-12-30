# Three-tier architecture: on-premises, AWS cloud and hybrid

`Infrastructure basics` · `Design` · `Beginner`

Most business apps are split into three parts, called **tiers**: web, application and database. This page explains what each tier does. Then it shows the same app running in three places: on-premises, in AWS, and in a hybrid setup.

## New to this? Words to know first

| Word | Meaning |
|---|---|
| **Tier** | A part of the app with one job, running separately from the others |
| **Request and response** | What the user's browser asks for, and what comes back |
| **Load balancer** | Shares requests between several servers |
| **Pod** | A running copy of an app in Kubernetes |
| **Scaling** | Adding or removing servers or Pods as traffic changes |
| **Data centre** | A building full of servers |

## Part 1: The three tiers

![Animated: a request for order 42 goes in three numbered steps from the browser to the web tier, the application tier and the database tier, and the response comes back in steps four to six. Next to each step you see what is sent](../images/three-tiers-animated.svg)

*All six steps are in one picture, so you don't have to wait. Follow the numbers on the arrows. The list shows what is sent at each step.*

| Tier | What it does | Examples | Common port |
|---|---|---|---|
| **Web tier** | Receives requests from the browser, sends pages and images, and passes other requests on | NGINX, Apache | 443 (HTTPS) |
| **Application tier** | Runs the business logic: checks rules, does calculations, and talks to the database | Tomcat, JBoss, .NET | 8080 |
| **Database tier** | Stores the data and keeps it safe | PostgreSQL, Oracle, MySQL | 5432 for PostgreSQL |

**Why split the app into three?**

- **Security.** Users can only reach the web tier. The database accepts connections only from the application tier.
- **Scaling.** If the application tier is busy, you add servers there and leave the rest alone.
- **Maintenance.** You can update one tier without rebuilding the other two.

## Part 2: Where can it run?

| | Meaning |
|---|---|
| **On-premises** | On servers your company owns, in its own data centre |
| **Cloud** | On servers owned by a provider such as AWS. You pay for what you use |
| **Hybrid** | On both, joined by a private network link |

The difference is easiest to see when traffic grows:

![Animated: when traffic becomes three times higher, on-premises servers reach 100 percent CPU, while AWS and hybrid add servers in minutes and remove them later](../images/traffic-growth-animated.svg)

*This is a simplified example. The numbers are only for illustration.*

On-premises, you could buy six servers from the start. Then high traffic isn't a problem, but four of them do nothing on normal days, and you've already paid for them. This is called **overprovisioning**.

## Part 3: What each one looks like

### On-premises

![On-premises: users pass a firewall and load balancer to a Kubernetes cluster with web and application Pods, then a primary database with a standby copy, all in your own data centre](../images/architecture-on-premises.svg)

1. The **firewall** allows only permitted traffic, such as HTTPS on port 443, and blocks the rest.
2. The **load balancer** shares the work between healthy servers.
3. **Web Pods** and **app Pods** run on Kubernetes or OpenShift.
4. The **primary database** has a **standby**, a live copy that takes over if the first one fails.

| Good | Not so good |
|---|---|
| Full control over hardware and data | High cost before you start |
| Steady, predictable speed | New servers can take weeks or months |
| Can be cheaper when the work never changes | Your team does all repairs and updates |
| Data stays in your building | A second site for emergencies costs extra |

### AWS cloud

![AWS: users get the address from Route 53, then reach a load balancer in a public subnet. Web and application Pods on EKS and an RDS primary and standby database are in private subnets](../images/architecture-aws.svg)

1. **Route 53** gives the user the address. The request itself doesn't go through it.
2. The **load balancer** is the only part open to the internet. A filter called **WAF** is attached to it, and blocks harmful requests.
3. **Web and app Pods** run on Amazon EKS, which is Kubernetes run by AWS. They could also run on plain virtual machines (EC2).
4. **Amazon RDS** looks after the database. The standby is in another **Availability Zone**, which means a separate group of buildings.

**Public or private subnet?** A **public subnet** has a route to the internet through an internet gateway. A **private subnet** doesn't, so nobody can open a connection to it from outside. Keep everything private except the load balancer.

| Good | Not so good |
|---|---|
| Add or remove servers in minutes | The bill grows if nobody watches it |
| Little to pay at the start | You can still get the security settings wrong |
| AWS looks after buildings and hardware | Moving away later can be hard |
| Many regions around the world | You depend on AWS and your internet link |

**Who looks after what?** AWS protects the building and the machines. **You** still protect your app, your data, and who can log in. This is called **shared responsibility**, and it surprises many beginners.

### Hybrid

![Hybrid: DNS decides whether users go to your data centre or to AWS. Both have a load balancer, web tier, application tier and database, joined by a private link that keeps the database copy up to date](../images/architecture-hybrid.svg)

1. **DNS** decides which site a user goes to. The solid arrow is the normal way, and the dashed arrow is for busy days or emergencies.
2. Both sites can run the same Pods.
3. A **private link** joins them: a VPN over the internet, or Direct Connect, which is a dedicated line.
4. The **main database** is on-premises, and AWS keeps a copy.

**The database is the hard part.** You have to set up the copying yourself, and the copy is usually **read-only** until it takes over. It can also be a few seconds behind. Practise switching to it before you need it.

| Good | Not so good |
|---|---|
| Uses the servers you already have | The most complicated of the three |
| Extra room on busy days | Needs a reliable link between the sites |
| A second site if the first one fails | Two environments to secure |
| Sensitive data can stay on-premises | Two kinds of cost to follow |

## Side by side

| | On-premises | AWS cloud | Hybrid |
|---|---|---|---|
| **Who owns the hardware?** | You | AWS | Both |
| **Cost at the start** | High | Low | Medium |
| **How you pay** | Buy it once, then run it | For what you use | Both |
| **Adding servers** | Weeks or months | Minutes | Minutes, on the AWS side |
| **Who repairs hardware?** | Your team | AWS | Shared |
| **Control** | Highest | Lower | Mixed |
| **How complicated?** | Medium | Medium | High |

## Which one should you choose?

Answer these in order, and stop at the first "yes":

1. **Must the data stay in your building, by law or company rules?** → On-premises. Or hybrid, if only some of it must stay.
2. **Do you already own good servers, but need more room or a second site?** → Hybrid
3. **Does your traffic go up and down a lot, or are you starting something new?** → Cloud
4. **Is the work steady all year, and do you have a team to run it?** → On-premises can cost less

There's no single best answer. Many companies start in one and move over time.

## The same thing in Kubernetes

| Job | On-premises | AWS |
|---|---|---|
| Kubernetes | Kubernetes, OpenShift | EKS, ROSA |
| Load balancer | F5, HAProxy, MetalLB | ALB, NLB |
| Database | PostgreSQL, Oracle on your servers | RDS |
| App images | Harbor, Nexus, Quay | ECR |
| Monitoring | Prometheus, Grafana | CloudWatch, or Prometheus |

**Add more Pods or more nodes?** They're different. The **Horizontal Pod Autoscaler** adds Pods. If the nodes are full, those Pods wait in [Pending](../kubernetes/production-issues/pod-stuck-in-pending.md). In the cloud, a tool can add nodes as well. On-premises, you need spare servers, or you have to buy more.

## The flow in one view

The same steps as plain text, so you can copy them into your own notes.

```text
================================================================================
                            THREE-TIER ARCHITECTURE
================================================================================

[ 1. THE REQUEST GOES IN ]
==========================
Purpose: Follow one request to the database.

  A USER OPENS ORDER 42
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Web Tier (NGINX, port 443)                                                │
│    - Receives:  GET https://shop.example.com/orders/42                       │
│    - Passes the request to the application tier.                             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Application Tier (Tomcat, port 8080)                                      │
│    - Checks the rules, and asks the database.                                │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Database Tier (PostgreSQL, port 5432)                                     │
│    - Runs:  SELECT * FROM orders WHERE id = 42;                              │
└──────────────────────────────────────────────────────────────────────────────┘


[ 2. THE RESPONSE COMES BACK ]
==============================
Purpose: Return the result the same way.

  THE DATABASE HAS THE ROW
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Database Tier                                                             │
│    - Returns:  42 | Phone | Shipped                                          │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Application Tier                                                          │
│    - Returns:  { "id": 42, "item": "Phone", "status": "Shipped" }            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Web Tier                                                                  │
│    - Returns the page with status 200 OK. The browser shows it.              │
└──────────────────────────────────────────────────────────────────────────────┘


[ 3. CHOOSE WHERE TO RUN IT ]
=============================
Purpose: Answer in order, and stop at the first yes.

  YOU KNOW THE THREE TIERS
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 1. Must the Data Stay in Your Building?                                      │
│    - Yes: on-premises. If only some of it must stay: hybrid.                 │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 2. Own Good Servers, but Need More Room or a Second Site?                    │
│    - Yes: hybrid.                                                            │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 3. Does Traffic Go Up and Down a Lot, or Is It a New App?                    │
│    - Yes: cloud.                                                             │
└──────┬───────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│ 4. Is the Work Steady, and Do You Have a Team to Run It?                     │
│    - Yes: on-premises can cost less.                                         │
└──────────────────────────────────────────────────────────────────────────────┘

================================================================================
```

## Check yourself

<details><summary>1. A user wants to see an old order. Which tier keeps that data, and can the user reach it directly?</summary>

The database tier. The user can't reach it directly. The request goes through the web tier and the application tier.
</details>

<details><summary>2. An online shop has low traffic all year and very high traffic for one week. Which choice wastes the least money?</summary>

Cloud, or hybrid if you already own servers. You pay for the extra servers for that week only.
</details>

<details><summary>3. You moved to AWS. Who is responsible if a password is weak and someone gets in?</summary>

You are. AWS protects the buildings and hardware, but logins, data and settings are yours.
</details>

## Remember this

**Three tiers** describes *how the app is split*. **On-premises, cloud and hybrid** describe *where it runs*. They're separate choices: the same three tiers can run in any of them.

## Read more

- [Types of servers](types-of-servers.md)
- [AWS shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- [Kubernetes components](https://kubernetes.io/docs/concepts/overview/components/)
