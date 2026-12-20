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


    ![Screenshot_2026-07-28_at_7.52.18_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/a2096aee-3b93-4304-9c32-443029f2259c/Screenshot_2026-07-28_at_7.52.18_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664VZ4XX2N%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T210044Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDwaCXVzLXdlc3QtMiJHMEUCIAW1t9fsXGPnpdg0iyh16YFnesaG%2FmQNpM0TSC72F7HpAiEAnRaZNRFcOkymXMAszFXxHCUtMzR7IZ%2FRm0KNqpfNExUqjgQIBBAAGgw2Mzc0MjMxODM4MDUiDAkFzHaecJbo6avP0yrrAzOAQhpf3fLS96Xi3Ae61iKEZExTWkmObV0W1YqpiFVcbLANkbTEn%2BoTvFosuS0J3m%2BdWHvXWSguuwNL%2Fr2I7gy0PjusYN9JvImSQM89bu%2FINYh5VGRb3hBqcq05PAwXX7Y3U%2BJBd1IW%2FJpWHXYSJodQg4wR1tecUeSBRC%2BTiG%2Bfhvqp9gL0%2FvfajH3vfO%2BaVbf3eomUaNm2Px6iaeypmPVd5GpS3zaeePVRyyZWxqWocO94I3yEN%2BTktZnzyTQ9pGKz%2FsJ%2FANdYqgJi6ldf7uaNtb5m1DgNjwivIbFCwmfYq0O9GDRULwaLtN6PL%2Fy6wB4G%2FcsjT6QHZ0pgFPb1GS5Uf17Bt0sPU%2BXZpbkDqvh8JT6CYyf3e2hR592DTCdzVYCweJBNanwT8Kt03E%2BqHA9yOmxeoyz02qyg9xClDMkN7fRvCPE5o39aBdF%2B5lFj7HDHMwaJCjh6YsW4ziEW3btM4BYZFF7wlfSl3zQA63pR3h7TupN2vo9iJ8TWxFg23zciedOcP%2BO0dyOqyGKjvkk9phxVDcUPC1eY%2FSKZlSWRNVBB4vLaGryfLzeADa64yDZtw04%2B0CLXLotAp5OdXsuKxA8HnVPZV7Hr549rVI%2FCWetn9qRGhKyNX%2BaAfSSp99iMNoFOcFOYlpgHMJvWoNkGOpYBfwNo8pqJCPdp9sCyiWGkS8ZrSwzfc%2FFOVAUaYlQns8gBqtmEzeHlg32Bs%2BiXxESK8qidwKuPNoinj%2BitEo8VF2fbqLN8hmPqpLHFgDY2Xzl3axWHXxXwArLf1%2Fb2iK4lWeF43fpWeeJu3jler%2F1yz37c8CHuCZJ1Cb6bOxbA9fw7T%2FqV19L%2Bx%2FzczL8jGsSZifzFAH3Q&X-Amz-Signature=18fa03e3e74e5a81b68fa14e897676c4e50dc30c9991eef61fcb93489fd263b4&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=553ae4b74fd431ed&x-notion-source=api)


    **How to read this**: There's one moment — the dashed line — when the write "takes effect." Every read to the left of that line (on any replica) is allowed to return **A** (the old value). Every single read to the right — no matter which replica answers it, R1, R2, or R3 — **must** return **B**. Not "probably will," not "eventually will" — must, every time, no exceptions.


    This is why it's expensive: to guarantee this, the system usually needs every read to check in with a majority of replicas (or a single authoritative leader) before answering, so it never accidentally answers from a replica that hasn't caught up yet.


    **Cost**: Requires coordination on every operation — typically consensus (Raft/Paxos) or a single leader that all reads/writes funnel through. This adds **latency** and, per CAP, **cannot remain available during a network partition** (a CP choice).


    **Used by**: ZooKeeper, etcd, Google Spanner (via TrueTime), single-leader databases configured for synchronous reads from the leader.


### 2.2 Sequential Consistency


    **The guarantee**: All clients see operations in **the same order** as each other — but that order doesn't have to match real-world (wall-clock) time. It just has to be _some_ order consistent with each individual client's own program order. 
    


    ![Screenshot_2026-07-28_at_8.20.29_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/921d6988-49b9-4746-92d1-f8f29eb64d4f/Screenshot_2026-07-28_at_8.20.29_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466VIGXSVBT%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T210044Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJGMEQCIG8PIjIQQ7w3kmLEsY1C9HzX9R20Zk6nFCGWpxiZbshDAiAtuUIMxdgjh4DJJ%2FrZZLyc3U0zTkS4Rw197kIN2%2BzcXiqOBAgEEAAaDDYzNzQyMzE4MzgwNSIMEvGeBl3fD4CHI8HVKusDMplJeoyzHWvB1eItuH2JhROyjRZqQtNK75Tr0V4xMmoGSEKu60y5Kov%2FLWbTIBt8o%2FXlCvV1brKToCB%2Bi9QZWWvvXhA8BamMeKEzCHH0iE1dIgE4%2BTOfkDwejwhjTnxqUv99411p2uTnCpgJr2Fu%2BeEhB%2F7h%2BUC87Af3dGpk%2Bn9dOWk5tv9UeTlGgqVucPWCGgJspp90PdrT7EN8%2Fi2EbtIHm6Z7O9wnxZwqahpM6l0tsUmV7teNLD0m6ibsOPeNqx%2BsCg0Uak32KX%2FxxJrbwbKLBxJOD%2BzPaVVbG0OYKDx9YHmfy7CF6bKJ3tv2IMLHnX0vWt4rWXRKkN%2B6dAh%2BynWdwW6e2kjXT97NEklMdunznJxodET9nkZvg%2BPgv4IdcGvYGlJIDJ5bMoZgG4NoJQkb2vq1pZ0Y%2BifAvGAT31hiflRhNdlyccRqjLsppnS3bL4S%2Bk9c8PJOUkBP%2BhIQv4t3uCsgpKAbKDOavff14MT%2BLpvKWIY2SGg%2FzdKS66rT%2BAvCv%2B8PM1HIb%2FLEj%2B8Ztdubqo4TkDlMOSXj2aVNP7XbwrEEhuaDV4wQmQnyiyMDq51y6QRaBO42N5ywSILwtX5mh0jbP8%2F%2BienqU0WdUo1dy0wmkZlmJ9%2FlpYDwhwsIXB6qx1WcyIc8AuQwy9Og2QY6lwEsXoUMjH08vos%2BOgFRh9SJw%2BM8wWrEtKErQVfpOqlRuSuROvk65H6JxeupKAsT23InCpPlo8kRgZm%2FsiQw5LKfbnhUJGdZz%2BtvxD%2FMB2YS0KUiYyTacefqIJVomxOdHpht2QBp%2BXHLnMVXWeec0qWppKL3ep9wJdrUJtdutJy4jY6ESwRmi%2F67265UQ66gE6Jn6wCyXpHV&X-Amz-Signature=228ed9f6fe306ea9d707c0d86a6205e0e11b322bcecfc40ef1592eadde75e860&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=0eabd04b52515677&x-notion-source=api)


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


    ![Screenshot_2026-07-28_at_8.19.58_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/c487cd6a-0a88-439c-a598-4e7dcfb1e0ef/Screenshot_2026-07-28_at_8.19.58_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4662XVD22NV%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T210045Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDwaCXVzLXdlc3QtMiJHMEUCIQCySJ9Ef21fA4IFr4eAQdwiuM3BQlT27Bmot8D7dO6XvwIgZB00xi7xCE3hsC%2FykkHXRX60OncJB1Qo1bWn8c1HXFwqjgQIAxAAGgw2Mzc0MjMxODM4MDUiDGR%2B10BBM3JjqrjnnSrrA9y6lBB7FAZEJ7uM4UgYytuPbu3fhdGcCs6WV2trl5ceZa5WxSaNY9F%2B0vw1GIByBW%2FKudt6vmalf5qp1CYVx8DH5lxNBDybll1zh3iCw5eMIwozfSWo%2BrzPxDw4aRT9MY3vg6MIVhBAAvgHj6Ip%2F9lnqXKJMGSitE590tUZrqNLIhk9pYcFTVUiqXR%2BHlnJzfGeLrnHGcz4GIGuXgXWWgb9vYjNXSGbbf20YWc6Up7cCpqeKKJc0wxPwE%2F%2FWpNvfr%2BjN%2FDN8l9YzOtQB9IsyklOs0yZLc%2FURZhiBhRfw39CTNKEU%2FhaVzNGvVd1il%2BhosSgnqCeVcOQi6PaHNozfo9gpfCmsNMFCaBt7lolc5S59AVQrnM9Rji89NevCYOyZTwaLhtMUfSGxUchVEjo9GpkFVYRMx0i8%2FeYVdm3aO%2BLX%2BAEU%2BQCXiZldk0sEOOuiSFs07y3Wag7CB7dt2ugueq9knm84JnkII5KbJsFuBZud0eGWIyT8UjuIWLVjuXRo3334zdszgBB3XTWJYc9RytraTM20ja2UcY5YL6FbEz01I2bHlOXrtNj0xuOJjBt6oI6WEquF79qtYpKn8xcjh2YN7OTh%2FfzSlcP6cLj%2Fmg8ejeveBvhL37%2FU0kgFOP0cC4gj91H3TggKv5rML3UoNkGOpYB5l0Hlcw%2Bjmev7HVxw3vMqlkO6HUGnGueS2vY1VnBIV7DxE6XkmW0Eb9FIg%2BPYc5w2UUjPOS5PqwSDVPgR%2FLXjof2T5xIpbCeh4XDgltBmWGeCVZJ2ZME1Soi8y4yj9RLKRs%2FQKU45x4o1EoMg%2FiF4VfMxxoJgvjqjC3P3ViWhHzQ79KtwRIRyQlwqVdjyq514LKhUGru&X-Amz-Signature=0754ef99c1425688801cc6f1d7acd35e5241631de4112c971c4dcd355f1e13f1&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2328414a5c30a53d&x-notion-source=api)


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


    ![Screenshot_2026-07-28_at_8.23.06_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/4daecef7-9ed0-43b4-abcc-000f24308600/Screenshot_2026-07-28_at_8.23.06_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663L4WZIT6%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T210046Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDwaCXVzLXdlc3QtMiJHMEUCIQDmTXuLt62DUp87a%2BsYiWw70mjZ6BXYnZ3MoON1YYWT6wIgbHlTb2mMAjXeVSRLUd8Kjpj5t9IaimS7fbJFDsKHgtsqjgQIBBAAGgw2Mzc0MjMxODM4MDUiDGoz0BCIJqQXBEIDZyrrA3g01hFuXAYlWyUdwl4zHXn7hMg%2FuQEbSlPeJ3rI%2FZIdk3yuCK3Nda10nqB3t8lqZnVRXLNrEb9H2C0AEL1aRG4NLK5KJ8jQ0Lcd%2BwLw64vPZEN%2B%2BiwH9rcKOQbtKCPEqk%2Fk0%2FVqnbUEPwYX%2FW1maML0oMxFg0KssBxpsuAdW1%2BcOTVj%2BU5TENen%2FayZcfrmKYGEIZ%2F%2FbGkVWwPkr691ikw47Gd8ZcMO8nx50aZuZExdDqjbM3XdtelefdqnAY2H%2FJxXEAWb8A2kUKpH1nOo9Rl3Kdn%2FXqH%2BINbelMRUBWkSkFXIqnMoxBHZzRrtaxyZJzNfP3j3DpRBM7H7%2BLmpXd3OH%2FgyzwNYs6L%2Bk9Dc2Gt6YUMWJzsf3lcEz3KUBIogeTlBLPhJg0HJs0brWDJ%2F3nldE8%2Fw6P9UiHykrmCYFM1OeRTgPsJacVAPOGai1P%2BbMzOrx1%2F4OSl6%2FG3RfFoy4VoJJdj%2Fy9WSfln8wPban3T6kWuY4g3wjL7bHfbRs7CUHx0aTQAR1VRk9kVM7G1IgrWZQU8gokX%2Bcb8heCAQxgxu4yl778xwj1ki5nqNbuFpAmzjyB6kKnHKs3tHXLM2WDDD%2B5C98kUQnd5846zw086y1k5goQwefTEyHb1mBcwZHpfr8z9%2BKc%2FEuF88MLrVoNkGOpYBgBr%2F43QgYZJ1l7ecFqEogfwWn%2BM8YQa8Jc8TgAMiOLnX6kpj30076yrDdNWChClw3sdOuXYzttkyDa16Go5oGPptEeTq9%2FUzFWEk5ebxi7BP52lu8run4AgwpxY0pct9yaa04fjqMvpYgmTMz2sGOkmqDQLSGOIOI4sy%2B9EUQE%2Bb57jbJU6xbWI0TsZ%2FaGkfe23hwXMH&X-Amz-Signature=7fd4cc1f474462caf892a5eca5c5eff29133c2b3576772c55caa849eb059d4a7&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=a0a4731745d9512d&x-notion-source=api)


    **Why it's popular**: It requires the _least_ coordination → lowest latency, highest availability, survives partitions gracefully (an AP choice). This is the default for many NoSQL / leaderless systems (Cassandra, DynamoDB, Riak).


    **The catch**: Application code must be written defensively — expect reads to sometimes return stale data, and design around it (see "read-your-writes," "monotonic reads" below — DDIA calls these useful _client-centric_ guarantees that soften pure eventual consistency without paying for full linearizability).

    - **Read-your-writes consistency**: A client always sees its _own_ writes reflected in subsequent reads (even if it doesn't see others' writes immediately).
    - **Monotonic reads**: If a client has seen a value, it will never later see an _older_ value (no time-travel backwards).

### 2.4a Weak Consistency (a related but distinct term worth knowing)


    You'll sometimes see "weak consistency" used alongside "eventual consistency" — worth distinguishing:

    - **Weak consistency**: after a write, subsequent reads _may or may not_ see it — there's no promise the system will ever converge either. It's a best-effort approach, common in systems like memcached, and shows up in latency-sensitive real-time use cases (VoIP calls, video chat, multiplayer games) where a momentary gap is acceptable and not worth re-syncing later — if you drop out of a call for a few seconds, nobody replays what you missed.
    - **Eventual consistency** (§3.4) is actually a _stronger_ promise than weak consistency: it guarantees convergence _eventually_, just not immediately. Weak consistency makes no convergence guarantee at all.

    ![Screenshot_2026-07-28_at_8.33.17_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/e2b69a9d-7fc1-4f41-8571-10a27b7ed417/Screenshot_2026-07-28_at_8.33.17_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665DP376VF%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T210046Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJIMEYCIQD9ud%2FpXrktzsjdIiKw9Ahqjk7WwKmXez19lRSDSppYtQIhALX7Nl6xL6GTQbK9jBJ0k53jGyQcoUnW7czj9TvHy1w%2FKo4ECAQQABoMNjM3NDIzMTgzODA1IgyhS53znnWjTuJF9Wsq6wN7KpmuBl62IW9rNcOcsSNe6aJ9AjXASggUmR1X8rpLtirIt20iYiv2VDthLJ0g7d7gSCKIgJEs%2F21QwbKzckLlPvO%2ByiN4vcPnEO%2BYASbcRqRFhT5IfokmwlXzOuv3%2BLbp0ILCqrq1uJyLEMxuTNl2syGpn8JCGbGPb9pzjkuz6rJWLfKa7lQb2TeJFIfLmWymYG1Kuf8SqLWt5Nnxaj6dsTGdXVRl8ofl3GGBQEuM1QQIsK7clmnYomx0YP2ArY2GL734m4%2Bku%2BDqV2bo%2FaJh%2FERcYG8b6SR52V4UogyhfQj9eNkt%2BKIHF0PRUbHQvw0NJZkhz7p3m3g63d5OZGFBICq0pOcJu3VFzHmKjTcaVcudVk0vi87xH2r91wVBeNmm0MnPd%2FVqJFyHvgKXQz%2FUo4B6tFcWVPkYzq5seqsSd6PSONJWSf%2FD42mRYDaSxTWrCTp2oi827pOMU6oFVhU%2BjvehL8WHis7L3wWYyg181DyQKVMCVd2N7N7pef3%2F38mVig96p5RCQ6azjRCn5C0s5POovkTs97ydVBz7htRQChe%2BOoJMHqmBArkpsR70UmtcA%2BU2DEfXxAy%2FU8PyKJ0IWA4FmyN3O2Fztf1cARS%2FClV2O%2B%2FNLS8U3K3w7TKBpHAXO%2FkWX1%2BYfJjPRjDI06DZBjqVAfUadIhm2rffO2%2FXn9Spd9DK1AO7alHq9C%2Bl9RB4swxpupvoPe7lPW2BDAmJy3WQySdqd4Xp%2Bw5MQXa6JUmB2qN1ZIw2XhMLGIsqaurg7NiC3yUTn765BvgC1umlc2xiLzkjNMIubNGqdhy%2FBhKZuFyFDaGu4Y6e3%2FzUsPvILMBfEKkMk4N%2BLa%2F3Qm%2BypLfkHhaZVEyf&X-Amz-Signature=88fa55a9673b5717b58576fa9fedafd07167fbb9dcca8b6d5d499e230e2480ee&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=8da6642683040a94&x-notion-source=api)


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


![ChatGPT_Image_Jul_28_2026_09_44_37_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/5a124edc-0070-4787-9b49-cd7532e5e64e/ChatGPT_Image_Jul_28_2026_09_44_37_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466UU6XWK2D%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T210047Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDwaCXVzLXdlc3QtMiJHMEUCIQCCLIFnqKdkdVbcw0XJrfoCGcAMUECMftd8ftfQPYYznwIgRo7KG1oC5nZWyFMUzjcqmGJHyycRSN3d7nDGNXXQqPwqjgQIBBAAGgw2Mzc0MjMxODM4MDUiDHS6MXny%2FjOj6NGfhirrA%2BdMrvPo2zE0Ey5rjxk1sARLBAAmtPqGjIku3td0NF8P3964DTRriLlxXwfNmnaPgc1Fwq7OqzHDhT%2BqVb8EPPULdawWGVUSwcvGvmayTZnUhvQVeKXJzZm7cFiYRCNlwOakylwGaZB0%2FPYdIp9OAJWA8d4qoOXQcLp1IAAFh7HVlDPcxp%2Bx1eYnn0SjIQDRGmg0zQd7uJoi%2B7jR5jQAqeHPspLWgzx0UgXwcInjD%2B5YKp5vhYeGUU1sDCJH3Bwcy0ux3ShU6hH4SF%2FNqkPk%2FI2eMwFeDxGThFFVjbbxZKuvnvmFWk2ezJi7XQmcWKc3CsdbKGAHBBcG798L4G%2F%2BbOiEDkSjpYSyA4pZdjCRWyX5m45xbbP07eU97PO1SoTc8Z8SrsBcD2tA%2F7yMHQOp5GVQ940Bigll0%2BA0VKc4qT88gN7weKARCXy5xShv05S94P%2BhNl3mdvDy04YhE%2B081KkHeD07Xo4Nzf0aJYF%2FkcC1o7CptJXsfBSZyW6NYuGuui23IK4cs4yQ6Ar7BKAqkuQBYKICgoh%2FRR9shQiXK1CnBXtwxWCYgDQ%2B76leNRi7Gy%2Bf5jlM8uO%2F082naWF4OarB6Gz%2FT6jk4TgRzzOnM0wBWgxTJYD8AD46%2FjF%2FPuH0eKBEbM%2BCnRvVG%2FPaMIHVoNkGOpYBPxkO9eQkFtO%2FWIKxfOfNNS%2FHWYrb%2B3BpM9ufMUy%2BS%2Bj06%2FON7i25SsrQxnVtiVRqrfW1OERaQDfohphFFjBQKWfLqffakffJ3GxB3TLvH0J0Em6Q366ANRfEexbl5RUsCIreo5VSAdCmrXk1zjCfT1OICUi%2FQocrE8fAcxh%2BZjZdW4QDBeuyrhH4fQpjbN7HC7WM8EFP&X-Amz-Signature=69a5a5004526783412c42241d3d909148a6dd285346f24217d547d1dccd8c49b&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=371f94e81e96a212&x-notion-source=api)


![ChatGPT_Image_Jul_28_2026_09_44_32_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/345b6e1b-573c-47be-a478-2796bc215f40/ChatGPT_Image_Jul_28_2026_09_44_32_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4664YV6QVJW%2F20261220%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261220T210047Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEDsaCXVzLXdlc3QtMiJGMEQCIBCNswDwpmvVlLGq3R0HMQo2SFpLLeo9xx%2B72xwfTbOUAiARvnUJUskKx942NMSTqczElqqY4grtk7tmO9w3Z%2FwjlyqOBAgEEAAaDDYzNzQyMzE4MzgwNSIM4oliHODOlkRMYhsVKusDAVklIZKlhCf7WER8Kk5fG4WopTkr%2FWbOKUWeY2ATmjmUYubEjdj4WF0qp2YLqW2bN6leN18JrCNMGzonQ7PG%2BLLviXVINjdBfiO50JhEFHGlWW8hVaUt5wZ7qZY1vUfqqK%2FYI5RVB4p1Fe84CZGmsSK69wsUbcSglDQuL7sMXOgrgQfiwJIQYJi3OfNm1O%2FuRDXOZR2%2F17wqu5xNzQhLyxhIqfhtoIH1Mc62%2Bdpym4pMQTqjPsAshAt1JaQpBSCzhUYD%2FrGwbTOlii1ZL7GVsyQCV7ygohPF0lzB08N63vBxg6LMasCaK2Cv7SbRxoF9GQv617Lg%2FP7B8iFbZtnlSz%2FQ5y4e3sghrN96NlXSUAknfFESEjADqbsXtek59w1TgpUrzQb0%2Fylwy%2F5goy%2B0D4xT0d1l%2BMvAbHQtOUUgmE%2FhJIZwuMmD0QY7Ghdc0CASMLenKnHL4SPINuBJZT1RmEbr7OlYrsAyMbi%2BJD%2BrqD6x8IyUYqF8PH5FCFQT57TwRGDLiRTJ9zTBJA6J6VmTw8GDBBG1rMdP94AnizSXyaic52VJg3j6Pwz0qpy0aEH6D64DLluquBPvuoMU1l%2FLxEQJNowiXqz4AqY8WlSE%2BVmvXcRwfnuRmbCtAP3TbEc78%2BED5lhECzgP5cQwqNOg2QY6lwHpM4800DrTEq2RXLIBPvz53m9Y3d%2FjJ6%2BKpDaUEivvp%2FCH%2BpRJryrA%2BWyQfaow5i4mS8eCygSx95KkHB5QL77AZt1oXoSqHPYv7%2BRQmLJruOCYni%2BBZ%2Fku2EXP5EShhyHKmfXp5v1Xv4ZlEGU07%2FhOh%2FPvgQZHmO3hZlv434BI2c%2FNDHJU3c2CM8zYB9l%2BADjLCIRsXit%2B&X-Amz-Signature=85e361e82784280e9ce69a8777f0fa500fcd8d9393db8a86cb210a98e7ea117a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=5b3320bba0ab786f&x-notion-source=api)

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

