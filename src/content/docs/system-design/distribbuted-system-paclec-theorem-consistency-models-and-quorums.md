---
title: "Distribbuted System : PACLEC Theorem, Consistency Models and Quorums "
---


## Pre-requisite Definitions for context


    To kick things off, let's start with **Scalability vs. Performance**.


    Imagine you run a small local bakery 🥐.

    - **Performance** is how fast your baker can bake a single batch of cookies for one customer.
    - **Scalability** is your ability to handle 1,000 customers ordering cookies at the exact same time without the bakery collapsing!

    In software terms:

    - A **performance problem** means the system is slow even when only **one** user is using it.
    - A **scalability problem** means the system is fast for one user, but becomes extremely slow or crashes under heavy load.

    ### Latency vs. Throughput


    Now let's look at how we measure work in a system.

    - **Latency** ⏱️: The time it takes to perform a single action or produce a single result. (Think: How long a single customer waits in line for their coffee ☕).
    - **Throughput** 🚀: The number of actions or results produced per unit of time. (Think: How many total cups of coffee the shop serves per hour ☕).

    In system design, your goal is generally to achieve **maximum throughput** while maintaining an **acceptable latency**.


    An Analogy: The Assembly Line


    Imagine a car factory:

    - **Latency**: It takes **8 hours** to build 1 car from start to finish.
    - **Throughput**: By running an assembly line with multiple stages, the factory produces **60 cars per hour**.

    Notice that the time to make _one_ car (latency) didn't necessarily get faster, but the _overall capacity_ of the factory (throughput) went way up!


    > ### 💡 ❓ Quick Check  
    >   
    > Let's test this concept:  
    >   
    > Suppose you have a database system. You modify it so that:  
    >   
    > 1. Every individual database query now takes **100 milliseconds** instead of **50 milliseconds**.  
    >   
    > 2. However, the system can now process **10,000 queries per second** instead of **2,000 queries per second**.  
    >   
    > - **Latency got worse** because a single query takes longer (100 ms instead of 50 ms).  
    >   
    > - **Throughput got better** because total volume increased (10,000 queries per second instead of 2,000 queries per second).  
    >   
    > Balancing these two trade-offs is a core responsibility when designing system architectures.


Every distributed system that replicates data (multiple copies on multiple machines) has to answer one question:

> **When a write happens on one node, and a read happens on another node a moment later —** **what is the reader guaranteed to see?**

The answer to that question is a **consistency model**. Different databases pick different answers, and the choice trades off against latency, availability, and complexity. This module builds up the vocabulary to reason about that trade-off precisely instead of vaguely.


Prerequisite mental model: assume data is **replicated** across N nodes (for durability/availability) and possibly **partitioned/sharded** (for scale). Consistency is about the replication side.


---


## 1. The CAP Theorem


### 1.1 The three letters

- **C — Consistency** (specifically _linearizability_, see §3.1): every read receives the most recent write, and all nodes appear as a single up-to-date copy.
- **A — Availability**: every request to a non-failing node receives a response (eventually, in bounded time) — it can't just hang or error out.
- **P — Partition tolerance**: the system keeps operating despite the network dropping/delaying messages between nodes.

### Clarifying the meaning of partition


    ### Partition sense #1: Data partitioning (a.k.a. sharding)


    This is **splitting your data across multiple machines** so no single machine has to hold everything.


    Example: You have 100 million users. Instead of one giant database holding all of them, you split it — users A-M go on Server 1, users N-Z go on Server 2. Each server holds a **partition** (a slice) of the data.


    This is a _deliberate design choice_ you make for scale. It has nothing to do with failures — it's just "how do I split up my data."


    ### Partition sense #2: Network partition (this is the one in CAP)


    This is **a failure** — a break in communication between nodes that are otherwise supposed to be talking to each other.


    Example: You have 3 database replicas (all holding the _same_ copy of data, for redundancy — not sharded). A network cable gets cut, or a router fails, or there's congestion. Now Node 1 can't reach Node 2 and Node 3, even though all three are still running fine individually. From Node 1's point of view, it's alone. From Node 2 and 3's point of view, Node 1 has vanished.


    **This is what CAP means by "P."** It's not a design choice — it's something that _happens to you_, unpredictably, because networks are unreliable (packet loss, switch failures, misconfigured firewalls, a cloud provider's cross-AZ link having a bad day, even just a slow/overloaded network that acts like a partition because messages arrive too late to be useful).


    ### Your actual question: are distributed systems _always_ partitioned?


    No — partitions (sense #2) are **intermittent events**, not a constant state. Most of the time, your nodes can all talk to each other fine. A partition is what happens **during** a network failure — it's temporary (though "temporary" can mean anything from milliseconds to hours).


    The reason CAP treats P as non-negotiable isn't "you're always partitioned" — it's:

    > **Over a long enough time horizon, running on real networks, partitions** _**will**_ **happen eventually — so your system needs a defined behavior for when they do.**

    You don't get to opt out of ever having a partition happen (unless you control every cable and switch perfectly forever, which nobody does). So CAP's real message is: _decide right now, in your design, what you want to happen on the rare day a partition does occur_ — do you freeze up and refuse traffic (CP), or keep serving and risk staleness (AP)?


    ### Putting them together


    Confusingly, a real system often has **both** kinds of partitioning at once:

    - Your data is **sharded** (sense #1) across, say, 10 groups of servers.
    - Each shard is also **replicated** (multiple copies of that shard's data, for durability).
    - A **network partition** (sense #2) can then happen _within_ one shard's replica group, even while the other 9 shards are perfectly healthy.

    So "partition tolerance" in CAP is really asking: _if the replicas holding one piece of your data temporarily can't talk to each other, what does your system do?_ — it's a question about handling replica communication failures, evaluated separately from however you've chosen to shard the data in the first place.


### 1.2 The actual claim


CAP is often stated as "pick 2 of 3," which is a **misleading simplification**. The precise claim is:

> **When a network partition occurs, you must choose between Consistency and Availability. You cannot have both.**

Partitions _will_ happen (cables get cut, switches fail, packets get delayed past timeout) — so P is not really optional in any real distributed system. That means the real choice is:

- **CP system**: during a partition, nodes that can't confirm they have the latest data **refuse to respond** (sacrifice availability) to avoid serving stale/wrong data.
- **AP system**: during a partition, every node **keeps responding**, even if that means different nodes give different answers temporarily (sacrifice consistency).

When there's **no partition**, you can have both C and A — CAP only bites during failure.


### 1.3 Why CAP is considered too blunt a tool today


DDIA (and most modern practitioners) criticise CAP for:

- Only describing _one_ failure mode (network partition) out of many (node crashes, slow disks, GC pauses, clock skew).
- Treating "Consistency" as one binary thing, when in reality there's a whole spectrum (Section 3).
- Not accounting for **latency** — a system can be "available" per CAP's definition but still unusably slow.

### 1.4 PACELC — the more useful extension

> **If Partitioned: choose Availability or Consistency. Else (normal operation): choose Latency or Consistency.**

This matters because even _without_ a partition, requiring strong consistency (e.g., synchronously confirming with a remote replica) adds latency. PACELC captures that every-day trade-off, not just the rare-partition one.


| System                        | During partition | Normal operation |
| ----------------------------- | ---------------- | ---------------- |
| DynamoDB, Cassandra (default) | A (Available)    | L (low Latency)  |
| MongoDB (default), HBase      | C (Consistent)   | C (Consistent)   |
| PostgreSQL (single primary)   | C (Consistent)   | C (Consistent)   |


---


## 2. The Consistency Model


### The core situation


Imagine you have the **same piece of information stored in multiple places** at once. Not one database — several copies, sitting on different machines, possibly in different cities.


Why would you do that? For safety (if one machine dies, you still have the data) and for speed (people near each copy can read it fast, without talking to a server on the other side of the world).


But now you have a problem: **when you update the information, it takes time for that update to travel to all the other copies.** During that window, some copies have the new value and some still have the old value.



Where inconsistency actually comes from


Two structural reasons replicas can disagree:

1. **Replication lag** — a write hits the leader/primary first, then is copied to followers asynchronously. A read on a follower before the copy arrives sees stale data.
2. **Concurrent writes** — two clients write to different replicas (in leaderless systems) at nearly the same time; the system must decide which one "wins" or how to merge them.

Every consistency model below is really a **promise about how much of this messiness is hidden from the application**.


### So what's a "consistency model," really?


A consistency model is just **a promise — a set of rules — about what a reader is allowed to see, given that this messiness exists.**


That's it. It's not a technology, not a protocol, not code. It's a **contract** the system makes with you, the programmer, saying: "here's what you can count on, and here's what you can't."


Ordered from **strongest guarantee / most expensive** → **weakest guarantee / cheapest**.


### Why does this matter to you as an engineer?


Because **it tells you what your code is allowed to assume.**

- If your database gives you linearizability, you can write code assuming "whatever I just saved, I (and everyone else) will see it immediately, no matter which server answers." Simple to reason about.
- If your database only gives you eventual consistency, your code **cannot** assume that — you have to write defensively: "the value I read might be stale, so let me handle that gracefully" (e.g., don't let two people both think they got the last concert ticket).

### One-sentence version

> **A consistency model is the answer to: "After I write something, what am I — and everyone else — guaranteed to see when we read it back?"** Different databases answer that question differently, and picking a database means accepting _its_ answer to that question.

### 2.1 Linearizability (a.k.a. "strong consistency," "atomic consistency")


    **The guarantee**: The system behaves as if there were only **one copy of the data**, and every operation takes effect atomically at some single point in time between when it was invoked and when it returned. Once any client sees a new value, _every_ subsequent read by _any_ client sees that value or a newer one — never an older one. 


    **Setup**: 3 replicas of the same data (R1, R2, R3), all starting at value **A**. A client writes **B**.


    ![Screenshot_2026-07-28_at_7.52.18_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/a2096aee-3b93-4304-9c32-443029f2259c/Screenshot_2026-07-28_at_7.52.18_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VL5T4575%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T043824Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBkaCXVzLXdlc3QtMiJHMEUCIEtMhPmErUxdVXLqfVueNk%2B01xDVcgs70Dp5%2FDaeEssxAiEA6l%2BXac838Z%2BOkxJB%2FOr61ZAclqATQJKTTNCDrVtsqnIqlwQI4f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDKGISDa7dgiY55dyEyrrA%2F0PQYIzXM0GofLzK0u8nhKsCDAqN31hNCPGQ%2BJ%2FebXDs1No1aPqnZ4wHKTVACqbTyeRtKgw0uUeyIQXVZEGLe%2Bt0VP0LmDV3lFyjj8LDxdy7ASBum2mEExhuc6NmT4mJ5gZUastBfA5vlL2GIrOgWlUm08SNMwq2saQDm8tAKTZUzxu9fOjjsBgNP49sM5%2BOF8Hr%2Fb7ZhM14P82Q2Pdp8R3Wri3fjP9msQMvJQzbEma%2Fwc2oNab%2Fm8EkyJ57QI8mJH3dlFE38NG%2B9JUZY6MbEAihcXwGArEyZW9MHOe9q0B4ZBqL%2BBTtKDQchnEIdpTT9n2FlZUntsyMkeoSp2euE%2BH82g%2FuEs2e%2FtLXOn6BkF72WfcVvtGDEiLNPu9JTRbT%2BMnGRagn4x62s%2FGCcFjdcag74N43Xzn1JIPvkQFEXNvg1XdIvzf6n2r1AuCI3Wn9wKtUYePDvejsyIZP2WdmkSlhImL%2B5IEBA%2FgdAIeLJNmv%2FB5BAbETmj7NCOyOj0%2BuuvDyUdGEKfHxdTg9FyfaOvcgCwCBp95c%2BobCehKjAvev%2F4zGeEyjqEoHJ6XKIA67TfW1IGDG2isuNkT5DzTD6mFxAEUVhkQerptQczdxaD5J7liv33tqrXRQPUO1NvwvcAaMNcE9mfVan8aMNWg0dkGOpYBzlzlCME49sSo9LROozkKmwVboOEC6GRitSN0bmetkQ5Ew5fTmYscqDYek8nbab3V50hxbXHWyqT9bAlW3qP8e%2BObm3%2BgcudETNKFYn0RLOo%2FJEHZMiRO395MKiYVCZCifQgTfkYua3y2Sirj4X4nOrTp5nRzBhzxOAAvd1gukCZpeGn2flh%2BS5OJYHKp20%2F32X7DMaP1&X-Amz-Signature=1b67c6850e9b9a5a3756570920b8af12010dc46f8583c909882362c85e1e9652&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f4e810de8a020271&x-notion-source=api)


    **How to read this**: There's one moment — the dashed line — when the write "takes effect." Every read to the left of that line (on any replica) is allowed to return **A** (the old value). Every single read to the right — no matter which replica answers it, R1, R2, or R3 — **must** return **B**. Not "probably will," not "eventually will" — must, every time, no exceptions.


    This is why it's expensive: to guarantee this, the system usually needs every read to check in with a majority of replicas (or a single authoritative leader) before answering, so it never accidentally answers from a replica that hasn't caught up yet.


    **Cost**: Requires coordination on every operation — typically consensus (Raft/Paxos) or a single leader that all reads/writes funnel through. This adds **latency** and, per CAP, **cannot remain available during a network partition** (a CP choice).


    **Used by**: ZooKeeper, etcd, Google Spanner (via TrueTime), single-leader databases configured for synchronous reads from the leader.


### 2.2 Sequential Consistency


    **The guarantee**: All clients see operations in **the same order** as each other — but that order doesn't have to match real-world (wall-clock) time. It just has to be _some_ order consistent with each individual client's own program order. 
    


    ![Screenshot_2026-07-28_at_8.20.29_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/921d6988-49b9-4746-92d1-f8f29eb64d4f/Screenshot_2026-07-28_at_8.20.29_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46633PYG56S%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T043824Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBgaCXVzLXdlc3QtMiJHMEUCIQCsgjY%2FU59Y8HfHnLEAENTV9XB4QYrutzgsGKDnm0tDGQIgWmErwv6%2FZNUR%2FKB5otiHd59nqjjV5PGgGbTHytJKXrkqlwQI4f%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDD6hS3gq2gYidiXguCrrA%2BFtlJg6n5jgDngRGuGJtjydz5K0L%2FlAJIjnYoQhs20slRvJSS1bU00PrIBNV1xf0UE9De%2BAfZoXBjpu4RlsrjJ1gD%2FzDlkCfZ6rCwOtWnFU9EOgytB%2FmMcqN5YDxo2gPaz6jVm3WFHs6c4UCSqzujvoSW08YIK2w1E4jhItbkmWO2GplP9%2FnTGXy%2B%2B93cYW049UyM7z39nA7LfIlxnRpZjFoInXRjLZjtjeGT4Tu%2FGV2NCzWfoMJWhueRKH38XcEKFm1FshguCTW82AsRs9z3rnqd5LzC5CpFphW4wlqgmXRSYCQhyUHEYcg%2FOEJMSYM54q0EWy4QJJaC%2BmTmTNzGwHZ2M2uGSeJtgke8p69w7H0en18xCeEjTh%2BFAJYd%2FgYhMLmnRqUe53AF97NEUqNB4C2IR5UN1YNLqOB%2BYMOxRsR%2FfZuWmKLbqpNFs7r3MYPX9izK6a4YDFgHmLJTQ0mUqvRMXf%2FuwrsP3Ou9PUNzcyzH4zlIosLuYndrBbZj7Q7LDoXCihb9O8qBs9YYC6exw%2F7Rzrz9aFDq38cAE8qqlhBEKBBNsneHrFZfxlzl0%2BOcgZLm0gfK57pctDMxqvfkwr6EtC5pgRJdc7qKw570X6HCQU0ZnK%2ByYy%2BH4X%2BFAsBNAMOYqZBRtWsttJMNqF0dkGOpYBfs4JZBdZ%2FB%2B78%2BSUmFjhAr25apzzQ9I%2FZ9kt5vyZ3yaAqPpVoif8uKMex2I5%2BkxvDssVapQGd52Q8tVcP21P8VWDBwTlYE0qR2g1AftreZ3cSd%2FUZ9dbk9uIsvca5lKYphjxZwjvo55n1b7VGeFSbnr%2BNt2bP5goPX932OGoinafxtIWcZW66VgA%2BSJFMp0T7c9QRroi&X-Amz-Signature=9165e7a6fb2730446f7f8f4b2cd2a8e8b638cd4fab085309bdf246fe1eded427&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5ecddfe38d06281c&x-notion-source=api)


    Real world example : Group chat :


    > ☝🏻 You and your friend Priya are both texting into the same group chat. Here's the thing about group chats: **everyone in the chat sees the messages in the same order, top to bottom.** Not different order for different people — same order for everyone.  
    > That's basically the whole idea. That's it.  
    >   
    > ### Now here's the twist  
    >   
    > Sequential consistency says: the order the messages appear in the chat **doesn't have to match the exact real-world millisecond each message was actually typed**.  
    >   
    > Weird, right? Let's make it concrete:  
    >   
    > - In real life: you type "hey" at 3:00:00.001pm. Priya types "yo" at 3:00:00.002pm (one millisecond _after_ you, genuinely).  
    >   
    > - The group chat is allowed to show: **Priya's "yo" first, then your "hey"** — even though in real life you typed first.  
    >   
    > Why is that allowed? Because **nobody can tell the difference anyway** — a millisecond doesn't matter to a human, and as long as _everybody_ sees the same final order (Priya's message on top, yours below), nobody's confused, nobody's plans break. The chat just picked _a_ valid order, not necessarily the exact-real-time one.  
    >   
    > ### The one rule that never breaks  
    >   
    > Now — one thing the chat can **never** do: mess up the order of **your own** messages relative to each other.  
    >   
    > Say you personally type "hey" and then, two seconds later, "you free tonight?" In that order, from your own phone.  
    >   
    > The chat is **never** allowed to show "you free tonight?" before "hey" — not to you, not to anyone. Your own two messages have to stay in the order you sent them.  
    >   
    > But it's totally fine if Priya's messages get shuffled in between yours in some order that doesn't perfectly match the real clock — as long as everyone sees the same shuffle.  
    >   
    > ### So, two rules, that's genuinely all it is:  
    >   
    > 1. **Everyone sees the same one story** of what order things happened in. (No two people disagree.)  
    >   
    > 2. **Your own actions can never come out scrambled relative to each other** — you always see your own stuff in the order you actually did it.  
    >   
    > What it does **not** require: that the "story" everyone agrees on has to be the literal, true, to-the-millisecond real-world order. It just has to be _one consistent_ order, and your own actions have to be internally in order.


    **How it differs from linearizability**: Linearizability additionally requires that the shared order **respects real-time** — if operation A completed (in real time) before operation B started, A must appear before B. Sequential consistency drops that real-time constraint; it only needs _one_ agreed-upon order, not necessarily the "true" chronological one.


    **Why it's useful**: It's weaker (cheaper) than linearizability but still strong enough that programmers can reason about a single global sequence of events — useful in some in-memory/multiprocessor systems. It's less commonly the headline feature in distributed databases (most either go full linearizable or drop to causal/eventual), but it's an important rung on the ladder conceptually.


### 2.3 Causal Consistency


    **The guarantee**: Operations that are **causally related** (one happened-because-of or happened-after the other, e.g., a reply to a comment) are seen by everyone in the same order. Operations that are **causally independent** (unrelated) can be seen in different orders by different clients — that's allowed.


    ![Screenshot_2026-07-28_at_8.19.58_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/c487cd6a-0a88-439c-a598-4e7dcfb1e0ef/Screenshot_2026-07-28_at_8.19.58_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TMWAHXKO%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T043825Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBgaCXVzLXdlc3QtMiJIMEYCIQDFI26xr2MwShQKJBZOGb5pFSnx2C8kDwOnc9FWqWq1QwIhAN9KxylcxbHskhEFlxe%2F9LKTKy5T49eE7UFYaf8UP7dAKpcECOD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwHLIEakcRKw3CIOlsq6wPEsULhWsfl2x4hJrs6shbzrdoZV6Vjx%2FjElI6mJB4DPfNQPigYMj%2F8DfHiYRGJxHcN5OsBIy28lkB3q9oQ%2F%2F8Y0F0W1yGMf0ACuKt0H1qRpS2wD7%2FvCA%2BnFOdRg2nxQ4%2FAyetY3nrleWGQjgspsLAkFBDtHZuEKcJHGeMfKsaL0bBeW7UmdSUS8He3kyPwgwErHd5o2jt8cAvVu4%2BCY6wLxwCc7q0OFKwMcNsqmPhmefKs3XaH8hwHyezxzRtBtd%2Fc5UCX5lIq0R0RUPa%2FxfX%2FfQE1T2muQApjWLg5GmxJbaimE5BIDd6lrBWc7H9aw00ucEkv83ztV0tjEVW8kwS096S3Mb1hMZu%2FmEb4r%2BCvk5lX0MG1JRSk7kFOmlo0i8S9tZKAiW0cyC9XypuMOj6BwhISWqpCqd%2BKJ4hFIGntuKrQW9Ekou366uN85fjzT%2BwAYX9nSy%2BLgUHifZGBvXqOa4QVMmLA0D88SzA0hcmiHhdRd80CtvVu1rJEpXRVYpI3aWxziNya2%2BTFCU6%2BvbCuhr1sMkUr%2FUysmWMGUTc3kE%2FrNHNWCKjUW4v%2FIbQoxQcBvSCAF9WysUwMC%2BxEDNFOh9ed5x5LysOwD5Ey%2FbJax9Tz7JMoDp2RiAzLA3WKmpl%2BZxfSocZNrq7v2TDkgtHZBjqVAb%2B5nX7MyjXDCREl80aisan9gtNoO6vUffyPm2kd0L%2BJZWiQr%2FgTMB5JGKnyhrU6Nbv5q9HsLX9osQ1GBNmtOadX7GL44mvYKKn5RbzMy4nrDyYPlxkU8UVK%2ByLycZx5e0PJmiCW4wFFIuJGUIvYTZ8v04KuPYbL%2BoheKk4d5oENMtn6qtNvKKY3BVYsK6TUmwlzmBlC&X-Amz-Signature=3aafe17c45fa7299536893c9107c038c30be770881697cad1f42a9a905d8605e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=30ba2acee9a9dbf8&x-notion-source=api)


    > ### ☝🏻 The group chat, but now with replies  
    >   
    > Imagine the group chat, but now people can **reply to specific messages** — like a thread. Someone asks "what's for lunch?" and someone else replies "pizza!" right under it.  
    >   
    > Here's the obvious thing about replies: **you can't see the reply "pizza!" before you've seen the question it's replying to.** That would be nonsense — a reply floating around with no question above it, or worse, appearing before the question. Nobody would understand it.  
    >   
    > That "reply must come after its question" rule — that's **cause and effect**. The question _caused_ the reply to exist. Causal consistency's entire rule is just:  
    >   
    > > **Things that are cause-and-effect related must appear in that order for everyone. Things that are NOT related to each other — no rule at all. Total free-for-all.**  
    >   
    > ### Now here's the difference from sequential consistency  
    >   
    > Remember sequential consistency's rule: **everyone must see the exact same one big order for absolutely everything** — even totally unrelated messages.  
    >   
    > Causal consistency is way more relaxed. It says: **I only care about ordering things that are actually connected. Unrelated stuff? I genuinely don't care what order different people see it in.**  
    >   
    > ### Concrete example, side by side  
    >   
    > Say in the group chat:  
    >   
    > - You ask: "what's for lunch?"  
    >   
    > - Priya replies: "pizza!"  
    >   
    > - At the same random moment, some other person, totally unconnected, posts: "just adopted a cat 🐱"  
    >   
    > **Under sequential consistency**: everyone in the chat must see these three messages in the _exact same single order_ — say, question → cat → pizza. Every single person's chat has to show that exact same sequence, no variation allowed, even though the cat post has nothing to do with lunch.  
    >   
    > **Under causal consistency**: the only rule is question-before-pizza (because pizza is a reply to the question — that's a real cause-effect link). The cat post is unrelated to both, so:  
    >   
    > - Your phone might show: question → cat → pizza  
    >   
    > - Priya's phone might show: question → pizza → cat  
    >   
    > **And that's fine.** Nobody's confused, because the cat post was never connected to the lunch conversation in the first place. It just doesn't matter where it lands relative to that conversation.


    The one-line difference

    - **Sequential consistency**: "Everyone must agree on one single order for _everything_, related or not."
    - **Causal consistency**: "Everyone must agree on the order _only_ for things that are actually connected. Unrelated stuff can land wherever, differently for different people — nobody cares."

    Causal consistency is basically sequential consistency's more laid-back cousin: it does the minimum ordering work actually needed to keep things making sense, and doesn't bother enforcing agreement on stuff that was never going to confuse anyone anyway.


    Real systems that implement causal consistency

    - **WhatsApp / Signal / any chat app's message ordering** — replies must appear after the message they're replying to, but two unrelated conversations (or two unrelated messages in a group) don't need a strict global order. This is almost exactly the group-chat example we just walked through.
    - **Facebook/Instagram comment threads** — a comment must show up after the post it's commenting on, and a reply-to-a-comment must show up after that comment. But comments on completely different posts have zero ordering requirement between them.
    - **Google Docs / collaborative editing** — if you type a sentence, then someone else edits _that_ sentence, their edit has to be applied after your typing, not before (otherwise they'd be editing something that doesn't exist yet from their view). But their edit on a totally different paragraph has no ordering dependency on yours.
    - **COPS** (Clusters of Order-Preserving Servers) — an actual research system built specifically to demonstrate causal consistency at scale for web applications, showing you can get much better latency/availability than a fully linearizable system while still avoiding the "reply before the question" nonsense.
    - **MongoDB's causal consistency sessions** — MongoDB explicitly offers a "causally consistent session" mode: within one client session, your reads are guaranteed to reflect your own prior writes and reads in causal order, even in a replicated, eventually-consistent-by-default cluster.
    - **Git** — sort of a fun one to think about: commit history preserves causal order (a commit's parent must exist before it), but two unrelated branches don't need any agreed global order between their commits until they merge.

    ### Why teams actually pick it (the real trade-off)


    Engineers reach for causal consistency specifically when:

    1. **Full linearizability is too slow/expensive** — coordinating every single operation globally kills latency, especially across data centers continents apart.
    2. **But pure eventual consistency would confuse users** — if replies could show up before questions, or edits could apply out of order, the _user experience_ breaks, even if the data eventually "converges."

    So causal consistency is the answer to: **"I don't need perfect global ordering, but I do need things to make logical sense to a human reading them."** Comments, chat, collaborative docs, social feeds — anywhere a person is going to be confused by seeing effect-before-cause, but wouldn't notice or care about strict ordering between unrelated items — that's the sweet spot for causal consistency.


    > ☝🏻 Why Casual Consistency is picked over Sequential consistency ?   
    >   
    > because on paper sequential sounds "safer" (stricter ordering), so why not just always use the stronger one? A few concrete reasons:  
    >   
    > ### 1. Enforcing a _total_ order costs coordination — even for stuff nobody cares about  
    >   
    > Sequential consistency requires **every single operation, related or not**, to slot into one agreed global sequence that everyone sees identically. That means the system has to coordinate on ordering _your unrelated cat photo post_ against _someone else's totally separate grocery list edit_ — even though literally nobody will ever notice or care what order those two land in.  
    >   
    > That coordination isn't free. Every operation now has to check in with some central point of agreement (or run a consensus protocol) to get its place in the one true sequence — even when there was no real dependency forcing that coordination. You're paying a synchronization tax for ordering guarantees that provide zero user-facing benefit.  
    >   
    > Causal consistency only pays that tax **where it's actually needed** — for things that are genuinely related. Unrelated operations skip the coordination entirely, which is dramatically cheaper at scale.  
    >   
    > ### 2. Availability during partitions  
    >   
    > This connects straight back to CAP/PACELC. Recall: **causal consistency is the strongest model that can still stay available during a network partition.** Sequential consistency generally can't make that claim — because to guarantee one global order for _everything_, nodes typically need to coordinate in ways that break down when the network splits. Causal consistency only needs to track and preserve dependency chains (usually via version vectors), which is something replicas can keep doing even while partially cut off from each other.  
    >   
    > So: pick sequential → you often lose availability guarantees during a partition. Pick causal → you can usually keep serving traffic even when parts of the network are unreachable.  
    >   
    > ### 3. It solves a problem users don't actually have  
    >   
    > Users get confused by "effect before cause" (a reply showing up before its question). Users do **not** get confused by "unrelated thing A happened to render before unrelated thing B on my screen vs. yours." There's no real user-facing benefit to strict total ordering of unrelated events — so systems that pay for it are spending latency and availability on a guarantee nobody will ever notice.  
    >   
    > ### The blunt summary  
    >   
    > > Sequential consistency gives you a stronger guarantee than almost any real application actually needs, at a cost (latency, coordination, reduced availability) that almost no application wants to pay. Causal consistency gives you exactly the guarantee humans actually care about — things that are connected stay in order — for a fraction of the cost.  
    >   
    > This is why, in practice, sequential consistency mostly shows up in more academic/theoretical discussions or specialized in-memory/multiprocessor systems, while real-world distributed databases and applications cluster around either the two extremes (linearizable when correctness is non-negotiable, e.g. bank balances) or causal/eventual (when "makes sense to a human" is enough, e.g. social media, chat, collaborative docs).


2.4 Eventual Consistency


    **The guarantee**: If no new writes are made, **eventually** all replicas will converge to the same value. That's it — no promise about _when_, and no promise about what you'll see _in the meantime_ (you could read stale data, or even see writes out of order).


    **Mental model**: Gossip. Information spreads through the system like a rumor — everyone eventually hears the same final version, but at any given moment, different people might have heard different partial/older versions.


    ![Screenshot_2026-07-28_at_8.23.06_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/4daecef7-9ed0-43b4-abcc-000f24308600/Screenshot_2026-07-28_at_8.23.06_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466QJ5VZIAV%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T043826Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBcaCXVzLXdlc3QtMiJHMEUCIGoJzQB0QBqiTK9HT6uQD6fHIA042kBI2RQHW3ATpfBYAiEA2bAAAPOrEiV%2Bld%2BPuif%2FWOLlHn4rxgpGg4O3%2FYCrshQqlwQI4P%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDBeZ4NNL0wvV6j%2FtMCrrA3EhG56WpBQdWAlTokjXZt9uDIAvlsi9DlS1WEHxdyPSpvjhsPuIWCldtAjJILelNKCGJfdCmOE6qER3XU98E32OAljKW50PiqjzfGDPfsXle3uBiRDwtRTRTANt4lpnxeS63crnzQkhD1jFe2TKId%2FN4jH1HH6jSAMz2zsL9ZpRpVjbOLLpns8M3yw0NRnDc8d5B4nAZBKjYrlF2n9vCmnlJKz1C3jFQA%2FgUuOLxj5moWKQ%2FHVanxpvsJhQAaSCVoquBz%2Fe6A%2FD7aEKm0ZSoeYlrDjlQzFKg3MmuTcNgy6gQ7QUeToe2jFkc3J5iYrE2CNjOL4ZiUFs6vfaEjnlyyOeNANH%2FmDuPSJJan0H4JfM2Usy%2FjVhaOsx%2BuXCi1k7I28AtYblVLH0Cu2B%2Fk%2Fr4vY%2FR67UvAf51UR9l3Y6VsDaQC1irSSkcB0AK%2BrRX302%2F8vYspaWJE4u3w0pB7kc%2FxKYG9ETgen6fZGHAf%2FqxZz%2FLEHxHkyGB9TfMYQehyI0miO9U1kILMn0Ncmlxh0rzFUi%2FgfeSYBkLyO4MFL5VxVUlZStrPnlSS%2F4Lrtebp5gz%2FSlQMz22GhPvt65NqKoArcgk6tgzSJCI47TivkhKDakEJPJBlucQBaRdxmq5fzK1fc6HeFjdHAOJkvnMLz70NkGOpYBMCjqN210hdV3t%2BXQ9kpTzZsPPzgF0omY8pS9ry9BU53WYBYz%2FGhyeXvNPf0XybLKd0SBt98NGg%2F9YO%2BtDLyX9lt4UzNOM1AMuafBHD0s%2BIrZ6htO07pIj3tOpLQpkSIV63l1C19j0LOgq0klWjTW3bS49Y%2B0Ib0EVxrZUAEcd4T2ZmVBNaSjmmHRKnalNSmdRaIfvvO7&X-Amz-Signature=cd44f9752f1dcf207a8e21d5c172b6a927832c274132492e04ee86b19e87f314&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b2ece65b0e8fceab&x-notion-source=api)


    **Why it's popular**: It requires the _least_ coordination → lowest latency, highest availability, survives partitions gracefully (an AP choice). This is the default for many NoSQL / leaderless systems (Cassandra, DynamoDB, Riak).


    **The catch**: Application code must be written defensively — expect reads to sometimes return stale data, and design around it (see "read-your-writes," "monotonic reads" below — DDIA calls these useful _client-centric_ guarantees that soften pure eventual consistency without paying for full linearizability).

    - **Read-your-writes consistency**: A client always sees its _own_ writes reflected in subsequent reads (even if it doesn't see others' writes immediately).
    - **Monotonic reads**: If a client has seen a value, it will never later see an _older_ value (no time-travel backwards).

### 2.4a Weak Consistency (a related but distinct term worth knowing)


    You'll sometimes see "weak consistency" used alongside "eventual consistency" — worth distinguishing:

    - **Weak consistency**: after a write, subsequent reads _may or may not_ see it — there's no promise the system will ever converge either. It's a best-effort approach, common in systems like memcached, and shows up in latency-sensitive real-time use cases (VoIP calls, video chat, multiplayer games) where a momentary gap is acceptable and not worth re-syncing later — if you drop out of a call for a few seconds, nobody replays what you missed.
    - **Eventual consistency** (§3.4) is actually a _stronger_ promise than weak consistency: it guarantees convergence _eventually_, just not immediately. Weak consistency makes no convergence guarantee at all.

    ![Screenshot_2026-07-28_at_8.33.17_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/e2b69a9d-7fc1-4f41-8571-10a27b7ed417/Screenshot_2026-07-28_at_8.33.17_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WFMPKS4S%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T043826Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBgaCXVzLXdlc3QtMiJGMEQCIHnwc%2BAxCeR1om31o0YAbDvR%2FBUm4iM19pv0EqGoFN0MAiAWrrR19bXOAn%2F1trtZyR7lFKgZTssv69t70dGwiPNc6yqXBAjg%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMCOTTQqr%2FyQ%2ByRv9UKusDUTvEJ6SUBDlsKSkBB0y9uGMEEwdZpcMnTgmhUn8zCXuV07RJ2bqNHM36OND4sQxEBLWAwiu6%2BDMMFkM6D%2FmN4sxljEpy2V1aL%2F6DJyDiW%2BlLmjlNZtJU1%2FLxfUBWU2GGalJnG2zbzcMRkOaEmcQlznXEM0xNWsIxfk9v%2B5ddLVW7n3OqLIWw0Ly8n%2BlyWk84ZkddI9DwaWH4NKoh0WmdbK8gDiA74nzgdgQ5IbwaxrsaQkvmJBLYDrcndY8LgHlKGwTbEFFlYHNunm%2BE%2BNDKRgR3kfuTwbmFW9OQb9AoebzJ7CIiaP3vYEp38ma7lRceeWs5RR1%2B6B7AecJNuLhllqZj4B89oAvgBowsIDS9vXdEsY9fa2seRnjxOAv%2FS3fTD1ErGMpq5g3xw0adRYzOghH2BtZ5eyDaxB1Kw78ElEuXqDHIdHeDLLEP3YDCm37nYT6FGx909StECh2MJTZrQIZayUkBWJzDYwSfILOp6Cyk6Y02aa8lQY8RytQCJHkRsbXtpQtgchCtvKSFrdEAE6rdDr8KTCj6GKB%2Ba9Ck0dXxHusl2GyZL65AJuN4M%2Blga033CCNYiThIptZDSarmEDTPyyDUPjwTbIegdtptS5QFNNFxE%2BUghO%2FuHjmx4H%2BqDaQ3NMXXdC942W8wnYHR2QY6lwGjFwhfiSz75ssaLMBcf6lnswlpU0CIJCJn459gFynsAvcHjeGoa8hz7wmOL14NsR7B1U1oZKjcpA7o643lH3yRhKLuxq4NLKXED5%2FYHHR6MI39iOadV04vGTl4UveW4f%2B9SSRbFLKu24zdv7cEBoJZ%2BhhbB7AbBMXj6ZIyS%2Fu7rEugvCBUddUUmc5CgkrjkRsCr9zzDL6l&X-Amz-Signature=ff3f824ade49944fb7171bd99f2f4f94800f1a128bc96b7efed22a27b3e9e656&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d191b4b2e5b99152&x-notion-source=api)


### 2.5 The spectrum at a glance


    | Model        | Global real-time order? | Same order for all clients? | Preserves causality? | Availability under partition | Typical cost                               |
    | ------------ | ----------------------- | --------------------------- | -------------------- | ---------------------------- | ------------------------------------------ |
    | Linearizable | ✅                       | ✅                           | ✅                    | ❌ (CP)                       | Highest latency, consensus/leader required |
    | Sequential   | ❌                       | ✅                           | ✅                    | Usually ❌                    | High                                       |
    | Causal       | ❌                       | ❌ (only for related ops)    | ✅                    | ✅ (AP-capable)               | Medium                                     |
    | Eventual     | ❌                       | ❌                           | ❌                    | ✅ (AP)                       | Lowest latency                             |


---


## **3. Quorum Reads and Writes**


This is the concrete mechanism many leaderless (Dynamo-style) systems use to _tune_ where they sit on the consistency spectrum, rather than picking one extreme.


So basically in leaderless systems, all system fixes their data by either:

1. Read repair
2. Anti- entropy

Refer the page on replication : 


Quorum Writes and reads are a way somebody can write to a leaderless schema and somebody else will be able to instantly read those writes. instead of having ot rely on read repair or anti entropy to propagate those updates. 


### 4.1 The setup

- **N** = total number of replicas holding a copy of the data.
- **W** = number of replicas that must acknowledge a **write** before it's considered successful.
- **R** = number of replicas a **read** must query (and reconcile answers from) before returning a result.

### 4.2 The quorum condition


![ChatGPT_Image_Jul_28_2026_09_44_37_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/5a124edc-0070-4787-9b49-cd7532e5e64e/ChatGPT_Image_Jul_28_2026_09_44_37_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VY42J6EV%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T043827Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBkaCXVzLXdlc3QtMiJIMEYCIQDkapYZPclfwJvgvq%2FOBleURygpI5HyT1Hy7p1ER20BEAIhAOsSh88WK9l%2B7v2jPqBhL%2BV12y7caxbMC6uY7pA%2Fkn8TKpcECOL%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgwMkarXvcqgQ%2FH7OWwq6wMyxN77R%2BpWYn5H6NC9uPNFPwD4AfkXvB87JOx9xYUsNr2t30SgGlMwoA7GwK8lP5z9TL91%2FpGqGNGFqs9Xgi0ubQFWV58mO9V65MZFb504GsMuotR3Jq6M14i0kYQSLJ4gHJxFDpzrSWX2ADUfJLy087of7HN72SaUFG9QOeibK4shGJXq%2BgNdNf5Ul56cL7h5fW0epyWgcklXpXrDPzYRe21O1hb2vZtwWFujlK0asD0GBpDfy94YxX9scMiUsgvvLXjUtFRTv%2Fde%2F8KgChem2CJ31fL7dNDiZsDqjQuAKTGMihhYmGlTkjwtQzSmrXYybVifoTtGzHWWoDvUU%2FRmxrInqveGKZ9T%2FfdNf8GcPyWct48CXeVZgYi5vGeTFQf4sAuQZKoF6R3WffCwPthWOBa9j6Y9bik7YxlUwnbElJRo2baI6h%2BsSYXD7uc8SUUbt3B7bjfvPWK1TT6i9pZn%2BDwWY3uRo%2FCOmx7C4bS9ZdVXq0JKKv8SfBhc0oSU5UR9nuqzMrMWp6YCohPzdUJLY%2FUpkFRdZARf4RLu3AZ9psP8apBgi0PyOuYVbDIU9%2Bx77xuAex%2BI13c%2Bi5mYop6DL7LGZwDmz3kZJq81lKhvJYSSWzOCSpw3CJpNsxzT4j%2Fa5grU6hmo7WgyFjD4rNHZBjqVAYXezTbLBWMP1B9srRvQ96zRjq6XOTCRvq2p3Q%2BuT4h0cPIL26bDwHtl1qkguyeFHPSnXvmmMTN7ZrYzj51h0%2BBeKPSXB6gaRR7i7iBnhn7VN%2BQsMKJ%2B8Ep6pfpSCptrVAlbD8%2FS3DXqVPfsyjKZkvOg53KfGyuL88rgOTv3wijiZyOsL9B5T1dMl%2FfacwDOQjagKYHK&X-Amz-Signature=c8174decd47528342011c18076923f8355ad35bd856f1efbd9d33f686470a798&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7bdb12a6e9404784&x-notion-source=api)


![ChatGPT_Image_Jul_28_2026_09_44_32_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/345b6e1b-573c-47be-a478-2796bc215f40/ChatGPT_Image_Jul_28_2026_09_44_32_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VUOWL6T3%2F20261230%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261230T043827Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEBgaCXVzLXdlc3QtMiJIMEYCIQDT32mxcTVL2jKj0RnT3Hhn93oJBWVDn5a%2BkE6%2BhUzS%2BQIhALV5zDjjXn4YTgchk%2FlbitHk2BWHAC77UNHi5Gg4a1mOKpcECOD%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igx%2Faoh%2F5mbgliIA%2FVIq6wO5zo6T1KSBApmQztqPufWwWMYAqh8Hb65i4DbRnMu1Zfh60IeJBwZ5rMr5rdYWMVcdN%2Be8SLlAqldgiNhUVjh2rVPTBgLcEDvSQZBbP0beObq6aXF%2BIVmhtICt04ulTfUL1%2BBWfXBV2fbS2FQv2r4DL2R9IjpBxlXJ0C8qa8sIr53cUY2ei5zlBzaWGoBZnBdTpo34RyPwkHgh4bXlQDtthtGwdxd9cXo46XoP%2Bt%2BzDPXlAkzri6nlAPtnOvbbT%2F236QhhaZoaZHqJNqf4Qz%2BSOa8HcIQftVe%2B2j7vPHFQ5oxI0njjaHyk%2FEUa047iAgezD0eRWBd4CQsRo%2BXzqcyJxY1PBYjy%2F15TSGcHG0VLgNYHtlIsx4TCES49nU%2FSuGK93GTxVutaTj2ss%2BoA88Llm7no3V34kF50yMstqfpXDn2eo1OCoZ8sHmecP3d%2FaCt%2FlfLyCOcaaTHpfwIZ%2B0qQMQVy9t7GHu4vGeqXlg2%2FLPZdznPLLCFkiDQ8mxmhcq89ZayZyuYo0sRlVfqhiwo2qjuxMrdrQxRkzJ3vDN80U%2BtTv8KTrdfK1pcyzctj5hDPcuRZS7gjCVOSFyvjROv%2FYlC4VXFD2JIUy1L%2FVUFVOv72UWrGB1nagf3CHthV5idSvtVjSfl946LnmzDO%2F9DZBjqVAYpoT2YzIeZ0F7mtKDsPCAztFwZyN%2B7gynVRQv2RX%2BG6iOgO2xc2zcEWyNwcbAbpcMRVQ8U2Wt1FE1HgUqzSw9WIWU4izQwso9XCHGpSfv5Eq1eAa7oF%2F%2BXfxGax9y2Gi8B8PXz6F1nPUrhkI3Ea8879piKJDqB64Tv6Smc5m%2FFw%2BOOgOp%2Fs66SrPEGHbt0TGjqxl3gE&X-Amz-Signature=74d1975b6d6ef595ee4999fedac500919eaa1095586410046a2e8ebd71326eca&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6c561f8d6285c6fd&x-notion-source=api)

> **If W + R > N, every read is guaranteed to overlap with at least one replica that has the most recent write.**

Why: any set of W nodes (that got the write) and any set of R nodes (queried on read) — if their sizes sum to more than N — must share at least one common node (pigeonhole principle). That common node has the latest write, so the read will "see" it (possibly among some stale responses, which the client reconciles by version/timestamp).


### 4.3 Common configurations (N=3 example)


| W | R | W+R vs N | Behavior                                                                                        |
| - | - | -------- | ----------------------------------------------------------------------------------------------- |
| 3 | 1 | 4 > 3 ✅  | Writes slow (must reach all 3), reads fast, strong-ish guarantee                                |
| 1 | 3 | 4 > 3 ✅  | Writes fast, reads slow, strong-ish guarantee                                                   |
| 2 | 2 | 4 > 3 ✅  | Balanced — the classic "quorum" (majority) setup                                                |
| 1 | 1 | 2 ≤ 3 ❌  | Fast both ways, but **no overlap guarantee** — pure eventual consistency, can read stale data

 |


### First, remind yourself what the quorum math _actually_ promises


W+R > N guarantees: **at least one node in your read-set also received the write.** That's it. It's a mathematical overlap guarantee — nothing more.


What it does _not_ automatically guarantee: that you can tell _which_ of the answers you got back is the right one, or that the "right one" is unambiguous in the first place. That's where the 4 holes come in.


### Hole 1: Concurrent writes — there's no "latest" to find


Imagine two people update the same shopping cart **at the exact same time**, hitting different replicas (no leader coordinating them). Replica 1 gets "add banana." Replica 2 gets "add milk." Neither write knew about the other.


Now you do a quorum read. You're guaranteed to hit at least one node with each of these writes — but there's no way to say one is "more recent" than the other. They weren't sequential. They were simultaneous. The quorum overlap guarantee tells you "you'll see the data," it does **not** tell you "the data will make obvious sense" — you might now have to merge "banana" and "milk" together, or pick one and lose the other.


### Hole 2: Sloppy quorums — the overlap guarantee quietly breaks


This one's sneaky. Sloppy quorum is a trick some systems use for **availability**: if the "correct" home nodes for a piece of data are temporarily unreachable, the system writes to _whatever nodes are reachable_ instead, and plans to shuffle the data back later.


Problem: the whole W+R > N math assumed writes and reads both hit the same designated set of N nodes. If a write got redirected to a _substitute_ node during an outage, and your read still queries the original designated nodes — **you might miss it entirely**, even though W+R > N was technically satisfied on paper. The guarantee was built on an assumption (writes go to the "real" home nodes) that sloppy quorums intentionally violate for the sake of staying available.


### Hole 3: Clock issues — the tiebreaker itself can be wrong


When two versions of the data disagree, many systems (Cassandra, DynamoDB-style, etc.) fall back to **"last write wins" using timestamps** to decide which version survives. But those timestamps come from each individual machine's own clock.


If Machine A's clock is running 3 seconds fast, its write might get stamped as "later" even though it actually happened _before_ Machine B's write in real time. So the system confidently picks the "wrong" winner and silently throws away the other write — not because of a math failure, but because the tiebreaker (the clock) itself lied.


### Hole 4: Read repair hasn't happened yet — you can still get burned mid-transition


Read repair is the background process where the system notices "oh, this replica is behind" and quietly patches it up. But that patching takes a moment. If you read _during_ that gap — right after the quorum contacted the up-to-date replica, but before the stale replica has been corrected — you can get inconsistent behavior on your _next_ read too, because the system's internal bookkeeping hasn't fully settled yet.


### The one-line takeaway for all 4

> **W+R > N is a guarantee about** _**contacting**_ **the right data — it says nothing about the tricky business of** _**disambiguating**_ **it once you have it (concurrent writes), nothing about systems that bend the rules for availability (sloppy quorums), nothing about the tools used to break ties (clocks), and nothing about** _**when**_ **the cleanup actually finishes (read repair timing).**

This is exactly why DDIA is careful to say quorums give you a **tunable probability of freshness**, not a hard linearizability guarantee — real linearizability requires extra machinery on top of quorums (consensus protocols, vector clocks, careful conflict resolution) to close these specific gaps.

