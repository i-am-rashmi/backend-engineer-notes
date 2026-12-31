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


    ![Screenshot_2026-07-28_at_7.52.18_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/a2096aee-3b93-4304-9c32-443029f2259c/Screenshot_2026-07-28_at_7.52.18_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663ZIQKASE%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T044419Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJIMEYCIQCvOleeIo5JoaWKeK7F9wALxI55z53525WxyCH45ZrnrQIhAO0Z0ccygNCKOSBvYEUTvFsK6t%2BMyWqeUTNI9FaK7gOOKpcECPj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igxjewpy0O%2BberTjH5Mq6wPwP1FMiTrmFHBljaS4KSNSxhi0s8IUVN%2BLYf3ydCgX9GS5BP4P%2BQ6dteaETCP6y4RouMEkvlrE%2FYx9gRc6eOe5CeGkyfO9q3xB59boWjx0WUgRfYIxJYf3RldkVD%2FCbfNUoDMgTuGnebJ51H4VhvsxdehHon%2FimlsSn5gPDb6UyhRyOhb0IGuIBGUDzoukDtfzkHFS%2BCV%2B8dlNNPRZRfclxA8R5pfkLwEvlanHOIhhxuIfo6KuyRFs9hpMoLKxCJ%2F8w4V95oWzc9IXAwSoP7fDWKWH2gruC0UDpKoIF0KQUSLqsq38vwPmolYOaanRZOEPxo3%2Fe%2FCcMaN8vAdQ3ofOPrlJOKDJO3PMSpe%2FUGJ30l6TSyhx5pHY%2BtfdrMrrxybQYw9gblnb7%2F0Uw1X%2FhlEkzZcV%2B3s6nPJfi8PDffrUf8CqZK0H1NZE5v2Sr1iIA12P1r4F68JaU4AYnRnJX6hWhapUeO5b0TRa70IJVwVMVFMDfPiJbQeQmJWTUCOh5RKSgW1QLeuwVHeoePoC6zXFaQb%2FZD%2F4E7YpCiR5iksBgMMg5XzPkdeyMe2eVtQdEV%2B9uV7SZCiBcBZ5Atr2XWP2LwQ07kMB2qfvEBEjIAXk77l4KyoQe%2BqjJ2JS9zC0V%2Fl9l91FGEzXXVzYwzCyqdbZBjqVAVDarymb1nzSb%2FueQD6J%2FnqOlbb4PN9W2Lki%2BowFzcUrXA9SQFe6YCSG4KZfauVx8f0B%2BnvtUbuPmnI%2B2m97rnLhY3OIOQERr8N1h7y6pJx2uBEDmjjXUk7g1rXWYsn6idhkK7F9RC1jCTINBdKEPPqhPmqBd%2FrSqE5sfK7UkLw%2FLZ1eStCh6qxlqjruXqL66dR7OCBK&X-Amz-Signature=bfc99abe68c7da26bcddf7cc316c75997b8a66f10dd912cd608a6f2dee18757d&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=31e92c30ee3016e8&x-notion-source=api)


    **How to read this**: There's one moment — the dashed line — when the write "takes effect." Every read to the left of that line (on any replica) is allowed to return **A** (the old value). Every single read to the right — no matter which replica answers it, R1, R2, or R3 — **must** return **B**. Not "probably will," not "eventually will" — must, every time, no exceptions.


    This is why it's expensive: to guarantee this, the system usually needs every read to check in with a majority of replicas (or a single authoritative leader) before answering, so it never accidentally answers from a replica that hasn't caught up yet.


    **Cost**: Requires coordination on every operation — typically consensus (Raft/Paxos) or a single leader that all reads/writes funnel through. This adds **latency** and, per CAP, **cannot remain available during a network partition** (a CP choice).


    **Used by**: ZooKeeper, etcd, Google Spanner (via TrueTime), single-leader databases configured for synchronous reads from the leader.


### 2.2 Sequential Consistency


    **The guarantee**: All clients see operations in **the same order** as each other — but that order doesn't have to match real-world (wall-clock) time. It just has to be _some_ order consistent with each individual client's own program order. 
    


    ![Screenshot_2026-07-28_at_8.20.29_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/921d6988-49b9-4746-92d1-f8f29eb64d4f/Screenshot_2026-07-28_at_8.20.29_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466YQDR2WQK%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T044420Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQDhUpDKzrcwvAi8AfpQw7yHMabSxstAm4CCSy98UtqoSgIgZ9pyuu8MgsL5LEiHUyFPJEcJIYliZtYwSsneJ4ZMsFMqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDH1LvI9Qu3BnFvUjdyrrAz4l3B1TLFkYlKlUaGBo%2FzbFQhKqOh%2FHbW%2FZtFRwRjBPkX5z0EMdGA6jTE6bXTV2XoFcW0Egx8RUDzjxeQqSQf6zvj09fzPPWhWMURt1pFAjGwKUWyr%2BXl2nog1XJSgfWdscmkcFD00eiRgIKQ5BFn1f1O0r3d4Tcj7c2FWXqbySTQ9SExfHzvayqAFcDGPol3QyBZHM2wam5%2BkrSVwqg%2BdCCggIQXVm10oFAPP6KY7pdyE9Ts8t2Cnt4XTp9fuPTECNZDbhc9RZRpeasQT6bOPs%2FNc45NUfN6hUO0oGVxsHUKTMlwWwJq2kRwYIy%2Bwpk8S4lxBzvmt1HGGud1wfeYbeAUJJe6ewQ6m4SfEfpFt5ODSM0ZXw%2FMFBk52LvEZW456yF1AidbxEl8GNp5%2BDtgAPH8xF2FwOxZE3s3yI4%2B9uAvh6nojMklyYFWlxPhlcy9XVQE6oaFhaiwHZSVEZqCFjv%2FJ437fKo9xytf1q3aZpxzf%2FJxlgq9gGDsllaacs6s%2Fm%2BJYwQ8maIIFCCNLFofu7eHQqWyyXLwMds85XFg4p2hK3NK22F9f4ELyhayLUuIyKm2DrlzTV%2BJYds9OsSKKO5fU3J1eZovo9TqE9vV7X8EH6Cc9Hzi1B%2Bo0cBPRksdSdr%2Byoz%2F%2Fsjv8wMMue1tkGOpYBtlo4OC0mCl3cZglQrQ%2Fpieri%2BWqhwjEPDWjVAEauFg9ME0F3agyPQW04U8rv0q0BBlU%2Fxq26t8ipjMJ2pD5gOIbi%2B9c00EX73fI%2B%2B%2BKfMRvu5%2BbgQ5XDpFiVppGQa6SfzIiPfavgBsp0B5waHGtZrvEJps6ZRJ5Ojnp2%2BAXlZa8eDOct33XFY%2Bub4eZUAdo9luXw5MpX&X-Amz-Signature=eec50c1bf7ae8c3a3936b673db5f51c20fae435ebe06f55279498a42eaf232ff&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=6aa130e76fb6dc31&x-notion-source=api)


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


    ![Screenshot_2026-07-28_at_8.19.58_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/c487cd6a-0a88-439c-a598-4e7dcfb1e0ef/Screenshot_2026-07-28_at_8.19.58_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SVKXO4AF%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T044420Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJGMEQCIFp50Csy%2BCt%2BYNeSiUdPEgz7DaDx6rsW%2FIuhxBqDipi8AiAejYiF1Tcvmj7wnB%2B9%2FtGczaktYN6IK93BBqlD2rjX6SqXBAj4%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIM2JOIx431eOQQdHi5KusDbKLLZfoEaWhayJ8TNQhuo5FRtrkCb%2BM8fLAeb9oqYANeYWvcGESp1pHRrbgVwGQRNSZr6bBSvRCaloJVcEXNsPDOwnHVOPh0349WhI%2BjOohCP8iPRR4cQIzQf6UISLJvBgWtsJNi8rt%2B02w1aq9W6ldAjyg71%2BSv%2BQt2s5pRaUgjIpiFbtOEUTNL9yNp3fuZpIe0frrKlG8InWAKFL8QRwHLDI69K0lb%2FaRih82hdix%2F20Q4wzk6mX50wMxQjwUQ5R30repoFYronG1%2B3p2CxdcR%2ForFZ1qBVk6UGAmhnERhmL%2BR7u9KTozAyiZs%2B5Yn91cj6kvVzUsWL%2BQlczZwz0W73MSh8MyvB8sxVxWrjRwQq%2FjUih3Ybx37eh8NTHInvRPl0llzauLyXmMRMSERK%2BUdQY7hG4tTBLT2pbT5cIuyAL9GRjVk4koJRmL8Zgs2uYlJd0YuQXFkP3hNfVgNm4reLPy%2BkaHx19Rh4d95evuC1QB1%2B%2B%2BeN3aWgTvG0ENWBNyjp%2F1KPdJIXY0sjPlNK2EWL4XzzupkxP0ItoMf7bnF9gnNYoV%2BHyAfhXeZsDlsUL57WZmo%2BAEhaNng%2Be2u%2B3mK5d6sutZTg9OoaNdDmmeZS150XjgG0b9ME%2BOpHGcSGq9tJIJ%2FpdW%2BVCAwp63W2QY6lwFxX3g1LUF0CWeZLz9k22pvFPg2X8K5%2FZNXVAJvXS5y5BgnfKjs3MQV9nKIdKPEkjLZo4taztds4U6UeJe3AvYa8cYCXsV1Idi5hAEZbRWaJvpnlc8hgGbNtLNJ5G7ULz13yg%2BeLxyZ61I%2BQ%2FvaKNsT%2FE3K9iqCymv7POy9y8JJgJ1p0LUgugApuVZsZFTrnOhzXX4BwrvX&X-Amz-Signature=e8b893b104daa8f8c0e98572b1f07f0274850a2f178377081330de318bdf5059&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=518a22f9d25d3482&x-notion-source=api)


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


    ![Screenshot_2026-07-28_at_8.23.06_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/4daecef7-9ed0-43b4-abcc-000f24308600/Screenshot_2026-07-28_at_8.23.06_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4667RMYD223%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T044421Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJIMEYCIQCR0Ohwmm93JlfoBNwNi9nY9jlR8L%2FW7CKUEo9r9DLgZAIhAOxOgaSSkJsGT1SdeyMA1KObbMW54MJlyQU%2Bq%2FZzzUy3KpcECPj%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1Igws7xr6L7%2FR35Hr%2FUIq6wPGKTu29w5CHN7tXCaEZqfs4IoWGAeSxfxikXuD78DDIC8rtdcvCqgyAELcBGKbP6yj8WR3g4Z0TMIZJOcGrDNI750%2FG%2BWWNbBdTx1J9sU4OTpPGDe4Acs%2FIlS2k45qWnOLWVU7BTKOkQ3n2KwzprhWBoHLjnirpgqR8amVtJFoxSuzl6oc4m9FmqABt1ztyRXrJCaj1J3jefcmyO2zttxsNQ9Gc6b%2BpDoQ%2FLjbR9hPuwX6lvZyQ2%2F4LEtYxiEqJTAbK99SBnu4FTkMbYXIbMlhkG0niJ77O%2F2%2Bt5ekLXL1sGVgoHgPNDfEsf5pvEx6wgJ0KMWhxiBIz8V2Is3h4SPQWwvX%2FRo43jqcRKoUwmOn3y6Oyucv5vqNk%2FTi%2Fbzn5se7gtYWTClIdQP4OKyKtYjl5gpREIp1HYdEPsgydLETXRAt4O8nOyVBptf5L5Uqk2JNIEDt1aR6hoj0%2BAVvzrfnFUW1jrMp9tqg2sbvCwHh0jVDLDCBTuufo0lI4jwBjIW3cXGKrd8armbVedd2U2hpo%2F3Jy4SRmL8osgumrX7oUAZMKK%2F5%2BdaTFsBth%2FSYWZzr%2FtbpYLXqvAdUxT%2Bqvs2w3FOI1X9dOvGLs1eWbML2AGmgtnmRLzSyjtIBmfSj%2Bziny9gmnUA31s5yijDSqNbZBjqVAcjgRuiMAxDqrI6YERQzKslfurl2QpDr8xgamUjY6e%2BqNh6Ey4ooJRnBwpNf04LFL9b5IA8%2BH%2BpazDep%2Bn1T4kl8j2udB3QAgcYtaOFr6xmbzlzH2zWb2zqp%2ByiF6v5TTv0%2FYmYQ5s0GoRSIYF2Dv%2FYvuW79tp0EKZ%2Frvo1u%2BEXAVk6r2UGcahjlsuQDR7oLarvIBtL8&X-Amz-Signature=7e90e241c9d4a7c630cf6a3fec1a695eff3e60c578b59cc822536e116eecd787&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b772e948801d2d5d&x-notion-source=api)


    **Why it's popular**: It requires the _least_ coordination → lowest latency, highest availability, survives partitions gracefully (an AP choice). This is the default for many NoSQL / leaderless systems (Cassandra, DynamoDB, Riak).


    **The catch**: Application code must be written defensively — expect reads to sometimes return stale data, and design around it (see "read-your-writes," "monotonic reads" below — DDIA calls these useful _client-centric_ guarantees that soften pure eventual consistency without paying for full linearizability).

    - **Read-your-writes consistency**: A client always sees its _own_ writes reflected in subsequent reads (even if it doesn't see others' writes immediately).
    - **Monotonic reads**: If a client has seen a value, it will never later see an _older_ value (no time-travel backwards).

### 2.4a Weak Consistency (a related but distinct term worth knowing)


    You'll sometimes see "weak consistency" used alongside "eventual consistency" — worth distinguishing:

    - **Weak consistency**: after a write, subsequent reads _may or may not_ see it — there's no promise the system will ever converge either. It's a best-effort approach, common in systems like memcached, and shows up in latency-sensitive real-time use cases (VoIP calls, video chat, multiplayer games) where a momentary gap is acceptable and not worth re-syncing later — if you drop out of a call for a few seconds, nobody replays what you missed.
    - **Eventual consistency** (§3.4) is actually a _stronger_ promise than weak consistency: it guarantees convergence _eventually_, just not immediately. Weak consistency makes no convergence guarantee at all.

    ![Screenshot_2026-07-28_at_8.33.17_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/e2b69a9d-7fc1-4f41-8571-10a27b7ed417/Screenshot_2026-07-28_at_8.33.17_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466SMNLUH3H%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T044421Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIHtuRE4tThA1UpOZDlIT3xjwtkmkbE0V5O5bGfzEI5nSAiEA53NSwhrJPxWfHScHa4sVr3FdoHzddgAqV1bC2I%2F5SNwqlwQI%2BP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDOa0bZjH%2FEOtqpA4JSrrA8q2ORLTcTZ1eF0ZeyGautlSytIum8eh%2FnhU4hJtrDXh549tQUuZTWpbeS8uev5yoxHfcHZR5HdEuo20iXpXS8GeLvTznMsopxM5BCkD3EB52Xe6zGb9u3EqaW5hH%2FdhprCwNuu9pPdRtLSiK9rdrH5oTcnd6rr%2F1oVhu00zA8WyiRn8PgiirQNkmhnlQnM4Zjw6CoDxigSbnzjyiOdCxcz6cZuVhgrwtGbG9iMT9gw7wmwFBm72z4ugp%2FRGYLVUOsLufA6vMeq6AY7BbmoaWSnjXHZkpbvLPSLgbHfuVHVmBPAkJPi9Q1RoVfhjNA7Nm%2FNJqYdGNM9lacStoatknB9n1OUPTPRrPbe8Hj0t22IL7cc7I%2FwE9peFVGsfcuLjTJIqH540YOu5xLySWjAk8wwujM%2Fc2udasotB7CRCJ08VhQbt%2B%2BM%2BklEwJZuTzktahRMnpa1%2B8eJNvrv1H%2F11ol%2FowYw2QOKpMj2n1MtMQu1TTaas1PJNDo0jfLFEcjCsWE5OX26%2B%2BfyU8NbJ243yUfTdajXRllq%2FTT0ob2BkM9voWAanqBL7Y0uhvvtzV%2BikzQuUZghFFGAHslbg16BxdP95fBiCj4BU6M5JxW8TFhsR2Va7daBUXKimRdy0djSnEtDHZa%2By6g5fKQI8MMOd1tkGOpYBcR8UqXk0gY8DUTz4GGJVBP9hxoiOzSqJcKuWgbwwcxuZqLNDW%2Bm384QU64reJgs1B1N4owewqMxBa4rVOPaBqiqmUbSayfVMJp1o7lkDUk%2BChEaAD5ptpjoc7UdC0TmzK1%2FVgg5hrcyvg8nw9cvgG4uQVqe4CinXwXw9wLKbd43VpOfmmFDhw1KVoVzJp3ikMlg%2FlwsR&X-Amz-Signature=52470a78c81b2d61b1a604189eff081b17986eca07ab6036e9bfde6be16ec35e&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=877572a1e074c444&x-notion-source=api)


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


![ChatGPT_Image_Jul_28_2026_09_44_37_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/5a124edc-0070-4787-9b49-cd7532e5e64e/ChatGPT_Image_Jul_28_2026_09_44_37_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662HUXFOCO%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T044421Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDAaCXVzLXdlc3QtMiJHMEUCIAnCOruE%2FdX8tEa3%2FBwk9WCVWrEcTrlzeD7f3IfgdqklAiEAwBM%2B4Tb498X%2FEFUGGS2uJ9Bz2orP5wbY7urcLvchJKcqlwQI%2BP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDD9g8s3D5I65yC4VPirrA6zIkpTYscOGdpM2VHxNc%2B09GMKtEEqanCQD8%2Fpx4zrWH1BczgQXM2Vrlxw4BRwPyBFKodubhsAI6KkyudksrDGpR3U6GqhxlgtrxNg89Lo3lCcZBDnxWq4x%2Fs47nAmm3vT8D0HU5B%2FYcqzkWigO9P0YFXZF%2BOsZV8e5QoiPTy73xOdqryTjivZsY%2F0pTXC97ip9BRs8jMRnpjH4A5n5Tjt2IUmBXDpsW3PFPpv6jvXTH07aQrGGMMwv3E44AKnWHCc%2FDHBM66bzFsMos0zZWeng2DDJWRNrhQSks2FXS91ws1AKIFSCfBYuV%2BXx5LgJxT5xmYxB8DzYdsr7MCC3UiYolIZVSOdN0Bwk7sxVwflRpECOflFJ9UI72OObyWdPEon8%2F94uQN%2Fd6M%2FuXKKOSEru7xq%2BIalAvLtzmbP7n5YRyS3yf8y5lz7kjIfVXdx4vYIQ9HsD0hNJls3%2FP0MqH1My5jV2vA30n8FIcylHzLBFEENMVad9OUpE9g61VF9hlXnHdbofFsha4b9qX1BgUx3JAqzOSMic5FU2t6K5rcAUzCOSKKsGVqY3JyO8RErO9ehuliEhGS32dRfIKhx4yi325rCJYhbOZ0blbDm%2FM3Y4smJLls3mWGVHOov2lCdK28OZhTU5ML9%2BP3qwMMyi1tkGOpYBzRnLb%2BrT4cfUqTWQ7G%2BVX%2FYIWT6CQ%2FZpJWnN1L%2F4BzKOUFTzbdWibGWeXDqs0ZEUJ%2FuvaPU0jlYZvE0McIh0QCLVVzufIRbTmM2zI9V04mp2OnxhLBwqCNAtH4yJlbMA3rcw7zVnJ%2FmSXp%2BK%2BJpUFgAc8NE3YZpfrLNhgKpGEqk1I8bU65xbvgl4tEypVyPIGxpWVy0L&X-Amz-Signature=77bc70793c3959e507ba9f0fa622f7ceaab0bca36dd3d7f668dd786c4f018ef5&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5d3576afd168f6a8&x-notion-source=api)


![ChatGPT_Image_Jul_28_2026_09_44_32_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/345b6e1b-573c-47be-a478-2796bc215f40/ChatGPT_Image_Jul_28_2026_09_44_32_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VDJJCMN2%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T044422Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQCz64hexkcap%2B82R84FqWNWV0HrNYeQRxmnybcx3ixsVQIgaBAXIlfWu2%2BuxgwH1GAmHB5ei04Gv390SaAo7LRZyb8qlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDCD0lFE0llIEUynZ6irrAwP2ZWGNdIgLW6YFZBu0aR275GWJpldNR%2BTh9RbIgy3e8GE0CC2358jnTvbkf5qrvWFYdcv5wG2pupiPk%2BKNSeDJ3J%2BDqWDvQa%2FrYys0y1YdXKO5xud0MQbp%2BZopKj89%2BmkdlrTLO4zrrAB1GRzSW0qXWRxuLWsJ1oMpVLrQCzt5pPZUXbkTYdIWcxCtDSlwFgcw4yRs4aOMa8hxD6nGoeoouAtrGGMYQ7sJb1ht9%2BDrgb8IhLzktCSHq9rTN%2Bl8xsVokxN9kie1c4WsrPOfncIdeOBp0Fl%2BElJ4Hc6wAofWbPTe9Le6Z0FdLiS9KnWgzI3cmRsFJ7DD5id1LMHcFTbdAVsN1KpkzaHIZ52rTOnNtsd0DgzRLO3y7S3OVAfAyuDUCHozpi2oGHvP195hCQxusS1D0aCqZ%2F1%2BibJYkmyNEB3ppBFw3B6KrNlBjJU2hAmCzXM9fc1bEAPq6ZMuFgwMqOxqijAl3vnio316y5FBmH2uLeV27JGLD6LXZxD7SFrYe82qt46zQtdTB87VVap4lTluT3kj3CtqVuvpftvRWGXNivhX7j4H2tB4Xfk6JUA1pXfn%2BqpOH1W0SQrbw%2FBsgIG%2FmibZXpii8IDzPXBW0JZmXqIn6M6dDJi%2FoJDh%2FaqXNre5DqzfzR0OMLaf1tkGOpYBC6dCLXBFYrgZJYapztIa3wRs7CHp81YNk7nGxZV4KjVVIn2XvvK3vO%2FJlMcXjihhBCmS%2BmG3P%2Fl40uhH9uUOalWOU06AtaT9LQWqaUtJnqM56xKXh35u7NHcMpTZmFdVfAtrn8Ph9pznGcSEro64CKVhV%2FUheVbuMfoNXc0N7YImupOO5MW7youMgfz8p8jo1py27sXe&X-Amz-Signature=fbc8e2103e33a56ccf8c60335bc9638c6465871ce72a911acccf2b85c69ac753&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=f89282b2b7fbbc10&x-notion-source=api)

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

