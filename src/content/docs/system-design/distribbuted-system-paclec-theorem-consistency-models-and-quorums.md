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


    ![Screenshot_2026-07-28_at_7.52.18_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/a2096aee-3b93-4304-9c32-443029f2259c/Screenshot_2026-07-28_at_7.52.18_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WQFJGTTU%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T053035Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQD7Oeo4ncvmWoEo%2Bs9GjYOkykZjBOES6xjFHKqGekmK%2BAIgWZtOvxG%2BCOSO2bE1pdV4mw3ZHaT6YGBXDKI2RSbLyCAqiAQIlP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDADG0KZq%2BIG2%2B1kH%2BCrcA4ZxYMw%2FnBZIW0EZRVptiUy%2B1mVN%2B7N7CdYr8xSpGqvrobyyqZBJq93XXtLCovyxABwaba4I%2FXBB80BebBOnotZZjCKONHhgHGOnP6zSLLcn8UHZUzXXBUlZkh8m70BSKwLDO%2F%2BTuffeQRZRzZUR%2F43pWA2zIan%2FUmT1k8oEP7D8Dqc7AB8jGdJ7tzI%2F36FQjfE6xgIGUS1f9GBqdeTFMFxBxtLM%2F%2FUXqOA%2Ftcm%2Fr%2BU2KZQiiOoWRU0w%2FG497bvaxZLfSCMKz2EykqGvng2%2Fpgw%2FF7UlPAzOcK1XfXYUYbrtXfxJT17Ah7XRIg692XG%2FSLnJy2VjrdbAnKObdAi4XqXe6FxIdDKdR6RUtFC1LNvRMcfdCzDCeP8Lac11Bu9J1YwYh6HnPrDewBoTsyWv4R2OtInjo3YH5crvPLR4DFFnVCUvpyVe6LDn6KK5o8pMPLVWlIpQA0AZKFJabthwi5yxAAPhaeC7JQf%2FkTSAFCk%2FujL3XtXeSXkS08Bq7K0ziUgG%2BHBI7uCzoeE7Gry2CkLhdrhEQfTKLAQLUJ3F1s7dVG4sjhcgirvJwgtPl%2BxF%2BtB5Xng4z1yWsq9x%2FMGISgru0vkm5pPKvWVMFnJQo4G%2BcIkUs25ScSnVJsyRMJ6AiNkGOqUBLKQD76orbR2BQp8d6Uvf0r0%2B2%2Bn4jieCq%2BeKQPVYttE91LDDqWqFhInprjVmSZqz7oGLi9kvRLYTMXib2fdSYWh1s7rPey3MinH36Pdzri%2Bhqu3zdB8JfxideM0x9laMlqLweV9evg3QPoh9g1P3q7ec93Z8s%2ByowZSHSzsiX4c9MLZjYzocKmdJvAaDpZ66o6%2BMk0vwoaQ2gXzSGNqMwsu8x%2B9C&X-Amz-Signature=9f2fd91e7526931c85d8aab128534ecec1e8fe703d458f7d4da51074168bf2a1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a65066ddd2e57bfb&x-notion-source=api)


    **How to read this**: There's one moment — the dashed line — when the write "takes effect." Every read to the left of that line (on any replica) is allowed to return **A** (the old value). Every single read to the right — no matter which replica answers it, R1, R2, or R3 — **must** return **B**. Not "probably will," not "eventually will" — must, every time, no exceptions.


    This is why it's expensive: to guarantee this, the system usually needs every read to check in with a majority of replicas (or a single authoritative leader) before answering, so it never accidentally answers from a replica that hasn't caught up yet.


    **Cost**: Requires coordination on every operation — typically consensus (Raft/Paxos) or a single leader that all reads/writes funnel through. This adds **latency** and, per CAP, **cannot remain available during a network partition** (a CP choice).


    **Used by**: ZooKeeper, etcd, Google Spanner (via TrueTime), single-leader databases configured for synchronous reads from the leader.


### 2.2 Sequential Consistency


    **The guarantee**: All clients see operations in **the same order** as each other — but that order doesn't have to match real-world (wall-clock) time. It just has to be _some_ order consistent with each individual client's own program order. 
    


    ![Screenshot_2026-07-28_at_8.20.29_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/921d6988-49b9-4746-92d1-f8f29eb64d4f/Screenshot_2026-07-28_at_8.20.29_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663C4CL6ES%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T053038Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQCW%2FMYHxS44W3F%2BxwDrxIIFpcia60wrqa%2FXi4Sr9s5hYgIhAPkBwI9PqMQnPNa7XNXhSKO9emLc25watLlD6S9y77OLKogECJP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgxzwCmal2K0uxVlC8wq3APGqww0TS4celn3m5BKO8ubSCoRRwEQs3IJFjEDVjbOEjtH5HPXr%2BRFsr%2FyJUca%2Bz9BOesgJ9JNbRguyA83yL%2B1MLife7%2FWOL4VwO0TunUPTCgciwy0xlW5gu3VtYz01m4%2FhaYcYpzTGKHVF%2FAFBEH0UAuy3NaGIVZIn4eLEz%2FZMXJuNeRsup7D2E9fYbDydiRmXcM8YY4ffWCQdup38fRDEsbIavN6AAETIiSUQFkGmnoGRhEeKQ7u32ucZs9cTXXVAkhYwxenbfYDCq8JYOhBWe6R3AizrMdeP9StcCqH344YkM%2B58PGwuYtWtwTHQl4JUjk6F4IypXI6kJi2PDvaTVQyW0LVZcS31u2Or3no76EnyxGYZldGfbEJ4eds48Tq7iG3kBmM8vFC7wzJDVdVL9LH0PfTevw3tV23RD4K10Vf73sC8r5e%2F5QkgJGmw%2FNz4FgkI6ri%2Fo%2FSvgyYbMG29Z11xEIX1EX4KJSDVGq%2FbLXWORji8JWjvlnauIBWcRJWt6Q9qWwcHtuHTHvoFNEcBRi1%2B%2FFO2qc6iw8XE8Q88sYL6tS0b1ziSeGBBGXYI7FTuEPLdSZqz356dJ1w6OE%2BJPXNL2rkQW%2BbubBQkyXSTko53vJBaVzhjWjNMjDh9YfZBjqkAX5RZM29T8NGtsqa5FHRuT8PzwlKBWI31qhWlTiiOKNKTyduuTqIPHjX90a3k2Vrk1LP7H7Qhs2nJjMoOdGi7V092iApFRaSc%2B0gvFzkFe3244cS%2Bj5nsgM8d1E7iYoIWuyxUsnDt1gRIhmpUxKTEXE6MYMi2zCr%2FenhmDy1YT2a%2F3lzmAhW8FnFAvYAZzLOurrkSv6jWFuWtCQMHu19ZLoMlJvC&X-Amz-Signature=ff462b172b2b2eefdca0eeb40f35d6896a92d55cd11bac9ef04d60aa4fb425ed&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=d4f0188aa474983e&x-notion-source=api)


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


    ![Screenshot_2026-07-28_at_8.19.58_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/c487cd6a-0a88-439c-a598-4e7dcfb1e0ef/Screenshot_2026-07-28_at_8.19.58_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB46626PGR3TS%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T053038Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJIMEYCIQC2trcfyVDxCdEjnyR6lyUgpAwzuvawapB07cRxIwoPugIhAIX5teLHvbb4gKFMBW%2Fhkx5xbKcQRskqOarVwvVEWc3NKogECJT%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEQABoMNjM3NDIzMTgzODA1IgyhxGQLRQBYecMSEmwq3APoe3RUitDdNXjhO%2Bm05VQUOO3c9st4L34rioilZNjKRY8gRPqmpCgZg6zKUZwVh1tpESsYG2TkQXYwRVE45FiLgFzEsWBcIql31MuUm%2FPHPCThYmZeRK8ie4Ykbc1u5VZWgYQclr4Wct7AFaF5KersoFQ4fzDQKP3aKPeBRzfRu27SvsR1iyzwqLOxHaZ79H8LfRnmO6GKhcRBi%2B7LG%2FVlbn5%2FSY0SqbB3fNkmtKVgSdO82nllM2q0ih0SVZodz5xZFHwgm27R03Veoki8N%2FWQyTdOqhV8bxSn0PKV10Ogrr1Je4R6PyLhR0F067URLz6SSxPOS5pEA9rtaXRzUdnb9ReGkAoopyvr6iMQuPrMqo5IHukyWNbohO1frwByigRpqzJdEQkNVTeJMr3DwUENdizMmm6FD8%2Bf2%2BWnro5v9N7EYywNS%2BneBC%2FO5G%2FyBWja%2FwxIyrxRLUdaodYIsoYQhnGoYAu8OdbdLayfh4z15sBsZlBcgSFCA1D9STHthLpmWorH1nVsCvpZ1nB8Df4aE7AVZhRLiHd8FY17FkunvwRs3r9mczvjkMK2FcFCAZ7Yp%2Ff11Ck9SwLIJXEIlf%2FtkqBzByvw26L6ddFgVzYpLe4xozM3uuVM7em2TzDW%2FIfZBjqkAevTI94xERNNzRV9IZwLKBWQ7m731XkfcGHXngytqdrqJoVeXNzSO9JLse1QuGrCA%2FfPDSCXa7ZJjHEBwGTbIqDAbCPvtctUON0ud5BF7B6t8rW%2B6YWov0qBK0UkpjGP%2Bkcmkx8aJn3l7w0BAeHx%2FFfMd1TdSkr0auAW06cMjf7Z2nldqg2Ls0YkdmWbt3GoOy9Djg3W5Oj7KOapW7cvlK24DL5d&X-Amz-Signature=afe06c0e72f244442eb8af04caaec2c421c53458c9fc3350e3734d82d4e53e19&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=df46192b8954772b&x-notion-source=api)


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


    ![Screenshot_2026-07-28_at_8.23.06_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/4daecef7-9ed0-43b4-abcc-000f24308600/Screenshot_2026-07-28_at_8.23.06_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466Y7GRA2AD%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T053040Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCHyu8dM2rMm0h3fP9yIuIc4XNia5LNIg6Ib9jCjItsyACIQDb9X2UoMuz5iNH1DM7%2BYnIcwxogGactQgTqMvulTxtfyqIBAiU%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMQK4iHYK20aypGQ7KKtwDPXQvCcMJp6dt%2BJ0qFr9L%2F9wBdU6wM9qYAxG6idk1X3SaiRzO8E%2BIPxdOM3d6bo1djzPcVohEHFhcJdC1%2BapIt5pX9D%2BqK07emY%2B%2FKpjXivC1vN0LNXvc3ov6i8qhv68G6z4TDapMmCTxU2eJUj%2BfhoE2IwFi0NXuKeduUwgWHNWtLN5JftHEQLXERarh%2FGAL5jf5AsvV5jkkHagLZQmaYwWdd3oLOu2xI0WqsMUunkNeqoOv20A8EyQEyO9RW1A%2BhPuhlrfQsNVBrts00kDjp4CHDNWaIdvCorg%2Fz%2BBz1r1gIT1FxjnXjG6fD0vdA%2FsybZb3ad7Q0PkU2%2FH3ZVRjapVxUwrU86gh2AtOSA191WtATloojtQPr1hUn3fn9m27lDfwyirbc11lVd1i3BjJxzqGkIP8EZfz6pgyHb%2FFbcZa3ivMU2cc02XvT%2FOMJao%2BrRkWlqzdtEVeEK2wVDImRZg%2F8AHTbqGX7awaHfSNMSNu1mpyg89K7JlRWKypBESRNnqwzSftHdeQEcMVs49%2BqQAS3RvZKcjK4nb7H2PZ2cDtqNP3eycWd4dbKf%2F7cy9bUcG6oeABmnEN0%2BY0HfDTaS5ZxyYx3d%2F4ccjhTTg83GxTAu2q58Stf2bMIfAwi%2FqH2QY6pgH1r2VkNyw1B2Hq%2B0LQA6A411qf3DDOX47f%2BNlEmQf3Rv2PSGGmqwrildWyu4piUmHeKmM9VbAdBsWuuMzq99jXDCB3GvQfIcoKkFhjmlho1Kzs59CD8hRTSjG1F7xGEoPwQbIbl6x8t6JfwkPGDMSQSKgG0UoBAHY%2FqADBjyGrzObqP00wUc0XlD5Sq0ZkC92K%2FpW2%2FxCpbbGrkqXLm%2BT55hKvgNOA&X-Amz-Signature=204d9fcf34d6f874ad8fa15840d5fbd7b55723fb2e72a5149a73d6240c299def&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=82e462ffc53a1cb9&x-notion-source=api)


    **Why it's popular**: It requires the _least_ coordination → lowest latency, highest availability, survives partitions gracefully (an AP choice). This is the default for many NoSQL / leaderless systems (Cassandra, DynamoDB, Riak).


    **The catch**: Application code must be written defensively — expect reads to sometimes return stale data, and design around it (see "read-your-writes," "monotonic reads" below — DDIA calls these useful _client-centric_ guarantees that soften pure eventual consistency without paying for full linearizability).

    - **Read-your-writes consistency**: A client always sees its _own_ writes reflected in subsequent reads (even if it doesn't see others' writes immediately).
    - **Monotonic reads**: If a client has seen a value, it will never later see an _older_ value (no time-travel backwards).

### 2.4a Weak Consistency (a related but distinct term worth knowing)


    You'll sometimes see "weak consistency" used alongside "eventual consistency" — worth distinguishing:

    - **Weak consistency**: after a write, subsequent reads _may or may not_ see it — there's no promise the system will ever converge either. It's a best-effort approach, common in systems like memcached, and shows up in latency-sensitive real-time use cases (VoIP calls, video chat, multiplayer games) where a momentary gap is acceptable and not worth re-syncing later — if you drop out of a call for a few seconds, nobody replays what you missed.
    - **Eventual consistency** (§3.4) is actually a _stronger_ promise than weak consistency: it guarantees convergence _eventually_, just not immediately. Weak consistency makes no convergence guarantee at all.

    ![Screenshot_2026-07-28_at_8.33.17_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/e2b69a9d-7fc1-4f41-8571-10a27b7ed417/Screenshot_2026-07-28_at_8.33.17_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466RJPKJNIK%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T053040Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJHMEUCIQDG%2BBdHqfuCrRSLWRfaAkzIqVfjO46mB5BBh0d4hL6nQgIgJAWKz2mZ7ESjtORSg66G2xThQW0ivR305%2BeryX5mdUoqiAQIlP%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDHPLTZ2pP8YPeE%2BIWCrcA1u%2FAG1hezVbOWs8rXqvd%2B05LQvmuvNHp%2B7WZbcBM44s3TnHr6OmR4pI0imq1%2BEtlDB51GTpu3kaaLXJRwGl%2FEgagNUsnXgB%2FWpmwR0tkXe8k7m2nMWtTi1GUNpXK8U38n%2BKM5G5oGafWLmSO8OjDaSGTI4ZzK077bORfi8f2BRImUysFHqH3zNv4OcM%2BYkyLYDGDMLn%2Bs8%2F3xNh7Wcv8FlmgltFWnTUM%2FUZDEMTr60gFlh1%2BZwC4VnUC91xk0ZVs%2FJdrkJlTHqsLzEQaRjMgsTNQelTiyk9LprmRbnYCFnvDPE78rvFElDVRNnwpz%2FrGtd3QSFUu%2B2ikr1RM%2F3QKAef8lZTnNjKP1SKVnFohofQIp4JN5ieYwWcfrF6NHDXpsVtXBTxQhwoJMxSMjRa1fQiU85yPLpWAMV4lUOlmi2L%2F1ykvKreTxRsTsScA15qh2BhYMObIOTfb3lLYGlHNpR9Pb9KMJKKuRqfBLshWS0ksdBaSSYQ%2FNJfzTuxb8faAwPEvaWElGM5BXFPTx7UuwteXMoXoRSKlKyWxsidYWkLIy47m8CJkxAu8J6MATR0sbAS%2B6OLToU32ecyaV4wO1q%2Fr0UktOFbP5H1YG%2FPGN7w5upXC5ST8cEkhD0TMPf7h9kGOqUBvGd0J0z5lwWc7MrpR4gQpzO3G5P3pM6ZMC7AwDjfeBRDqrekFpqo55xYl8HfpQbkeqiJJ7VjM8nUsuWeRUGdKMLxKCAaPZnzjy%2BB9Os1lOp2Le4%2FnknyEf%2F5HzcHawtWtAm0ahNIMM7eAm0ShD09b1fsZIsXFP8rIp9CdJDvZTEm0Uv9M7gtvqH9teLXZbWJmBvVphADlecGJMaNIulg%2Bv8dJPw5&X-Amz-Signature=05646f751bcad2cc1f9a5e5ca02c1f056fb652b0eb476ebfeb4a6f833cd12ea3&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=880869cbf0c22f84&x-notion-source=api)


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


![ChatGPT_Image_Jul_28_2026_09_44_37_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/5a124edc-0070-4787-9b49-cd7532e5e64e/ChatGPT_Image_Jul_28_2026_09_44_37_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665RUSDA27%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T053041Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIECLRvD9ouoF6JyMQL9hLIP0IOhnWEWuzl9tNSKa7EDFAiBXOL5NsDC9iy3r9XKdSnvR4dFI10XKZb3MzkzDV%2F4KDyqIBAiU%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMzpGU3cKrlfzWVNz6KtwDFtU8W%2FifnEEVwGkMOA2yzNxJVLxRDMEoCFfn2Pkgy9kzAs4UMKdi%2Bcr9vuVS3vQY8H9ghNla%2FU441wACs7hEhA20XD%2BR10AD8dM0CBdMDgRCUp9iSw4c4vhlWgEeaeH1S6xBFpL5cS3WSc0PlvJANhayPrFE9Wg7toTzkylSo0xksT9sDYT59N5mlLLC48JnzZT2MgstH%2Bvi2%2F9yFPKAUCZA1SgUfgl04z4%2Bf7areVm2JmSInMND2SvCvlpNTczUeoPxO%2BLX%2Bk70q71HuvJTx%2F47oaqrqtPvSMXhF3EkbB0LigwxzZGVNQfKmLsyeYjVqqa0wKjpyvkKlgFpF6mNcZSeXJXCFwtrSFx8BrM1affbbw7nzlm2JnIT0AHkI8sbvweRV7dBYWfYW3nXWtmylRwIR3f4zvv2YfYvKkIvTFhuqzMwYmYlKzUNjHcxOQhaSWAqCpEe9YFtsg7bTSJ%2BjClH8KW6%2BuE5qYL0FuxVKT4j4IV9D4Ch8mA6UjKdcEP84AJmqG8zfXFnav5emV7kArOGTJk5%2FJvNRkafhmZS38r2d7Rskcn4ss6ku5lyJqPMTyK4hz%2ByDZOoygNTIkwllfjt9wZotyF9MBQ%2FZWlF6aJvar7XKYfbBOmfcWIwtfyH2QY6pgFY0mqhXbVM4FMotmbtGMUgV2YuiuSJVajaEngxGJE3CjrOdaRlTiOecBCrVIPkGSrySQDWoJ%2B7ci1u84bJSzTLfR%2BvxVQ58aklYSLj8jirP9cmoUVciD6vc1SRNXKiuMMgphbpnF3Y9YVsGBjzRPcmV3VckTBLa7gI0zImOfJ3TGtiCuHkVfb7z6SONC5F3ofwctkaIHCVg%2B%2BSDeyURsHXhw2y%2FGdB&X-Amz-Signature=02b118a0beb0284d83e11d7b47c21fc861192f17eaee845bb0cf5fc4012d10e9&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=167a436085074dd6&x-notion-source=api)


![ChatGPT_Image_Jul_28_2026_09_44_32_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/345b6e1b-573c-47be-a478-2796bc215f40/ChatGPT_Image_Jul_28_2026_09_44_32_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466WYMN4DKI%2F20261216%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261216T053041Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEMv%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FwEaCXVzLXdlc3QtMiJGMEQCIGeeGkyM8wm0RgHIENf21LaDz2f4TAH3bwetw6bkAK9wAiALGNxfbF0ZuS0mjY0ANz2ee6NI7ovpjIAMZyrP4sMNHyqIBAiU%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F8BEAAaDDYzNzQyMzE4MzgwNSIMw1pzkwY5d%2BlAt4DiKtwD8G7zX2p9Bsh0CzI6%2BtevVPr3mt5zz9eGXLDVno2QJ8EvlwYcnm7fJmuT1iVXtcvWJxTM%2FmlYC08fqPlf9o0synnyLKrLFHtFHoGMc1ubHRhxsfA8k4hpcLvKTvV68powW6HPDbpwWKqGwCL2Jt1V84WWJ0F5N3hus%2BF2YbsLu0%2BDlLHXsA%2FiT75BRi7%2B4Ko40x7SOUr63Qg2QBY8%2Fb6vSaj71Wx4ROBSIWN6eXpDX8BMCHxoly2MVlfHLhS7cY4cbJ55BUZHoIo0uVhPn%2BkDt%2B1%2F383FPcw9kAAi2aJXZdbTpVNr%2FQ6P9V9%2Bx1mLGLXfyvQs9twK%2B46fcPKbNzvGKlRcF%2FjaYIrwg53y47vJPl%2BkaD5QwLVmKktRdFb3U8I9xvQgWHdsPIidPXb86SDlbQH1I5c7olsmCrWi8I2AbgUFu%2BHNGdHClRZtlBUy%2Fcq%2BN9vzqMp5eC4G8bPFu50WUmhcT0JYREZC9WC5aAVbp6aoECIF%2FKipbcmUhhlC4iJmxDO%2BLQyZ23e2nYE7OfyWvlk0tNWjbo01DQ2X6u0F669fqUrJd%2BUcxG88fNW6MkCgV8HA6t01iOW0TyRPGoZliv7QsdL%2BN0UzM76ZRLqVbjyHdNNA6cxAWxQ3TLMwsPyH2QY6pgG5EjMZvX9KEKUrrADxT0za%2FDibSdue5agZ2SZGy5KG4hFMA7TACcxTluGuRKOmzNNQQdc4LV%2FRgm8fuWKayUnQ%2F8lsQX7%2B6NxZk6Obna2hWDXgbesD328w1ex8JyHV1bhZSmtMppdFLRO9UoLSVz3bRRph%2B4IaPmEfLaUWdU2pATOOKELpPGNwoKBnZ7ZaUeDBUKr0s4bGnFwjxqEADERnNmzfLf%2Fl&X-Amz-Signature=e26ab8b138b94bc2f3f3ffb903c8113f8fd5f9197a25d15e2ba2fb7a481d531b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=3c5861eceb7220be&x-notion-source=api)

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

