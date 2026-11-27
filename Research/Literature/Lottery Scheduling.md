---
type: literature
status: queued
project:
  - IEEE-IoT
authors: Waldspurger and Weihl
year: "1984"
venue:
doi:
pdf: "[[_pdfs/IEEE-IoT/filename.pdf]]"
tags:
  - project/ieee-iot
  - domain/iot
---

# Paper title: Lottery Scheduling: Flexible Proportional-Share Resource Management

## Why am I reading this?

This paper is particularly important for me because it provides the scheduling foundation on which I can build the beacon-derived allocation mechansim. 

With Jain et al., I learned how to measure fairness. Now I need to understand how a randomized scheduler can "produce" fair resource allocations. 

## Triage

**Problem:**
The authors attempted to a solve a problem involving the allocation of limited computing resources among competing applications with different priorities or resource requirements. 

Conventional priority-based schedulers do not always provide precise control over the relative amount of service each application receives.  


**Main contribution:**
A lotter-based scheduling: a randomized mechanism that allocates resources in proportion to the number of lottery tickets assigned to each participant. 
**Relevance to my work:**

The authors describe the lottery tickets having three properties: > ([[waldspurger.pdf#page=2&selection=42,0,65,39&color=yellow|waldspurger, p.2]])
> Lottery tickets encapsulate resource rights that are abstract, relative, and uniform. They are abstract because they quantify resource rights independently of machine details. Lottery tickets are relative, since the fraction of a resource that they represent varies dynamically in proportion to the contention for that resource. Thus, a client will obtain more of a lightly contended resource than one that is highly contended; in the worst case, it will receive a share proportional to its share of tickets in the system. Finally, tickets are uniform because rights for heterogeneous resources can be homogeneously represented as tickets


Waldspurger and Weihl (1994), Sections 1–2

1. Lottery scheduling provides probabilistic proportional-share allocation using resource tickets.
2. Resource rights are abstract, relative, and uniform. Relative entitlement depends on the total active ticket pool.
3. For a single-winner lottery, $p_i = t_i / sum_j t_j.$ 
4. For n independent identical lotteries: $E[W_i] = np_i$ and $Var(W_i) = np_i(1-p_i)$.
5. The expected number of draws until the first win is $1/p_i$ ; finite waiting times are not guaranteed.
6. For our equal-weight batch allocation of m distinct winners among N eligible devices, the individual inclusion probability is $m/N$, but device outcomes within one epoch are dependent.
7. Our proposed extension is not a new proportional-share lottery: it is a publicly reproducible, bias-resistant instantiation with eligibility commitments and externally verifiable selection.


Observation 1 — Resource rights affect fairness independently of randomness.

Ticket inflation demonstrates that an unbiased lottery can still produce an undesirable allocation if ticket rights are improperly manipulated.

In our system, the corresponding concern is manipulation of the eligible-device set or allocation weights.

Observation 2 — Freezing eligibility is necessary but insufficient.

Our commitment $C_e$ can bind the scheduler to a particular eligibility set before the beacon output becomes known. However, it does not establish that the committed set was legitimate. We still need a defined eligibility policy and evidence sufficient to verify compliance with that policy.

The ticket-currency mechanism illustrates how the original authors separate resource rights across trust boundaries. We do not need to reproduce their currency system.

## Reading notes

**Takeaway:**

Waldspurger and Weihl (1994), Section 5.1 — Fairness

1. The paper experimentally validates lottery scheduling by comparing intended ticket-allocation ratios with observed execution-rate ratios.
2. Figure 4 measures allocation accuracy across different ticket ratios. Finite randomized scheduling windows produce deviations from expected proportions.
3. Figure 5 studies fairness over shorter time windows, showing that overall proportional allocation can be maintained despite local fluctuations.
4. Lottery fairness means agreement with intended proportional resource rights, not necessarily equal allocation.
5. For our beacon scheduler, compare expected and observed per-device selection probabilities across epochs, evaluate convergence over observation windows, and separately quantify favored-group advantage under adversarial seed grinding.
6. A verifiable beacon should match honest PRNG scheduling in statistical fairness; its distinct contribution is publicly reproducible, manipulation-resistant random selection.

**What I can use:**

1. Fig 4 and Fig 5 and its relevance in my work are as following: 

| Fig 4                                                                                                                                                                | Fig 5                                                                                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Compare intended allocation with realized allocation<br><br>Evaluate allocation across shorter observation windows<br><br>Test different resource-entitlement ratios | Determine how quickly the scheduler approaches its intended proportions<br><br>Quantify deviations from expected service<br><br>Reveal short-term fluctuations hidden by long-run averages |
For the initial equal-weight beacon lottery, the intended selection probability is 

$$p_{i} = \frac{m}{N}$$

If $N=100$ devices compete for $m=10$ opportunities each epoch, every device has an expected allocation probability of 0.1.
Across $T$ independent epochs: 

$$E[a_{i}(T)] = 0.1 T$$
I can compare each device's observed allocation count with this expected value. 

A useful normalized allocation deviation would be: 

$$\epsilon_{i}(T) = \frac{a_{i}(T) - E[a_{i}(T)]}{E[a_{i}(T)]}$$
This is the proposed evaluation measure, not an equation taken directly from Waldspurger and Weihl. It can be helpful in quantifying my beacon-derived scheduler follows the intended lottery distribution. 


2. A summary 

| Section                        | Important observation                                                                                                                           | Relevance                                                                   |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| 5.2–5.4                        | Lottery scheduling can adjust resource shares dynamically, but observed performance also depends on other system components                     | Relevant to distinguishing allocation decisions from actual IoT/NTN service |
| 5.6 — System Overhead          | A scheduling mechanism must demonstrate acceptable computational overhead, not just good fairness                                               | Directly relevant to our constrained-device benchmarks                      |
| 6 — Managing Diverse Resources | The authors explicitly identify communication resources, including network-port access and congested channels, as possible lottery applications | Supports the motivation for our IoT/NTN access-allocation model             |



**Limitations:**

Not sure if it is a limitation or not but reading throught the work I found out that the authors have prioritised "speed" of the RNG. No mention of its quality has been observed. 

**Observations:

The Section 5.4 MPEG experiment is particularly instructive: the authors found that the X server's round-robin request processing distorted the intended lottery allocation ratios. Changing the scheduling policy did not eliminate that external bottleneck.

My equivalent problem could be NTN propagation delay, gateway processing, missed contact windows, or physical-layer failures. A fair allocation of transmission opportunities does not necessarily produce fair delivered throughput. We should measure these separately.

Waldspurger and Weihl (1994) — Final Research Extraction

1. Lottery scheduling implements probabilistic proportional-share allocation using abstract resource tickets. For a single draw, p_i = t_i / sum_j t_j.
2. Realized allocations fluctuate around expected values. Under independent fixed-probability lotteries, $E[W_i] = np_i and Var(W_i) = np_i(1-p_i)$.
3. Waiting time until the first win is geometrically distributed, with expectation 1/p_i. There is no deterministic finite waiting-time guarantee.
4. Fairness should be validated by comparing expected versus observed allocation, including short and long observation windows.
5. Ticket inflation demonstrates that unbiased randomness does not guarantee legitimate resource entitlements. Eligibility and weighting policies must be separately controlled.
6. Random-number generation and resource-selection logic are separate functions. Our extension derives reproducible selection from a public authenticated beacon and precommitted eligibility.
7. The original paper identifies communication-channel scheduling as a potential lottery application. Our novelty must therefore emphasize public verifiability, bias resistance, and practical constrained IoT/NTN deployment rather than the idea of network lottery scheduling itself.
8. Normalize allocation against intended expectation when evaluating heterogeneous rights or targeted advantage; also report statistical uncertainty. A nonzero deviation alone does not establish manipulation.
9. Benchmark scheduling and verification overhead against conventional schemes under matched workloads.

Not needed for the initial paper: Mach kernel APIs, Park–Miller implementation, ticket-currency implementation details, Monte Carlo task scheduling, MPEG experiments, lock management, inverse lotteries, and multiple-resource optimization.

***Possible Threat model
Verifiable Beacon-Derived Lottery Scheduling — Model v0.1

System: At epoch $e$, $N_e$ eligible devices compete for m_e identical resource opportunities, with $m_e <= N_e$. Each device can receive at most one opportunity per epoch.

Commitment: Before the designated beacon round becomes known, a unique authenticated commitment C_e binds the canonical eligible set, epoch, capacity, allocation policy, and beacon-round identifier.

Selection: After authenticating B_e, compute $s_i,e = H('alloc-v1' || e || B_e || C_e || i)$ for each eligible device. Select the m_e devices with the smallest scores, resolving ties canonically.

Uniformity: Under ideal pseudorandom hash rankings, fixed eligibility, and a nonselectable unpredictable beacon, each eligible device has selection probability $m_e/N_e$.

Repeated epochs: With fixed N,m and independent epochs, cumulative wins for each device have expectation $Tm/N$ and variance $T(m/N)(1-m/N)$.

Threat model: An untrusted centralized PRNG scheduler may choose the best of k candidate seeds to favor subset F. Expected group-share inflation is modeled using the maximum of k independent hypergeometric draws.

Security boundary: Beacon unpredictability and deterministic verification do not themselves establish legitimate eligibility, prevent omission before commitment, enforce execution, or guarantee bounded waiting times.

Evaluation: Compare honest PRNG and beacon lotteries under matched workloads; benchmark seed-grinding advantage, Jain fairness, waiting time, verification, and overhead.

**Connections:**
