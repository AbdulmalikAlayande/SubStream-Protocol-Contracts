# SubStream Protocol: FlowRate and Cliff Whitepaper Draft

## 1. Introduction

This document defines the mathematical model used by SubStream to stream subscription payments over time on Stellar via Soroban smart contracts.

The goal is to make the protocol reviewable at the formula level. In particular, this paper explains:

- how a stream's flow rate is represented and charged,
- how the free-trial cliff delays billing,
- how balances are depleted over time,
- how cancellation refunds are computed,
- how the minimum-duration rule constrains churn, and
- how group subscriptions split revenue among multiple creators.

The emphasis is correctness, implementation fidelity, and reviewer comprehension rather than product positioning.

## 2. Protocol Overview

At subscription creation, a payer deposits tokens into the contract and selects a streaming rate. The contract then treats the deposit as prepaid balance that is consumed over time after an initial free-trial period.

SubStream uses two related views of value:

- Conceptual units: human-readable tokens per second.
- Internal units: nano-token units used to preserve sub-token precision between collections.

### Notation

| Symbol | Meaning |
| --- | --- |
| $t_0$ | subscription start timestamp |
| $t$ | current timestamp |
| $\ell$ | `last_collected` timestamp |
| $L$ | trial duration, fixed at $604{,}800$ seconds (7 days) |
| $D_{\min}$ | minimum penalty window for early cancellation, fixed at $86{,}400$ seconds (24 hours) |
| $G$ | grace period after depletion, fixed at $86{,}400$ seconds (24 hours) |
| $P$ | precision multiplier, fixed at $10^9$ |
| $r$ | configured flow rate in whole-token units per second |
| $\hat r$ | internal rate in nano-token units per second, $\hat r = rP$ |
| $B_0$ | deposited balance in whole-token units |
| $\hat B_0$ | internal deposited balance, $\hat B_0 = B_0 P$ |
| $\rho$ | `accrued_remainder` carried between collections |

### Core State Variables

For a subscription, the contract tracks:

- `start_time = t_0`
- `last_collected = \ell`
- `tier.rate_per_second = \hat r`
- `tier.trial_duration = L`
- `balance = \hat B`
- `accrued_remainder = \rho`

### Scope Note

The contract also contains secondary modifiers such as creator pause state, referral rebates, and a long-lived discount schedule. This paper focuses on the base streaming and cliff model first, then notes the implementation modifiers where they affect the formulas.

## 3. FlowRate Model

### 3.1 Base Flow Rate

Conceptually, a stream is defined by a constant rate:

$$
r = \text{tokens per second}
$$

If billing is active for $\Delta t$ seconds and no rate-change boundary is crossed, the accrued amount in whole-token units is:

$$
A(\Delta t) = r \cdot \Delta t
$$

On-chain, the contract stores the rate in nano-token precision:

$$
\hat r = r \cdot P
\quad\text{where}\quad
P = 10^9
$$

The corresponding internal accrual is:

$$
\hat A(\Delta t) = \hat r \cdot \Delta t
$$

This allows SubStream to represent rates below one whole token per second without losing precision.

### 3.2 Why Precision Scaling Exists

Without scaling, a rate such as $0.5$ tokens per second or $10$ tokens per week would be truncated to zero in integer arithmetic. With scaling:

$$
0.5 \text{ tokens/s} \Rightarrow \hat r = 0.5 \cdot 10^9 = 500{,}000{,}000
$$

and the contract can continue accumulating value exactly in internal units even when the transferable whole-token amount is not yet an integer.

### 3.3 Implementation Rate Schedule

The helper used by the contract is `calculate_discounted_charge`. For long-lived subscriptions, it applies a piecewise discount schedule in 180-day periods:

$$
S = 180 \text{ days}
$$

$$
k(\tau) = \left\lfloor \frac{\tau - t_0}{S} \right\rfloor
$$

$$
d_k = \min(5k, 100)
$$

$$
\hat r_k = \hat r \cdot \frac{100 - d_k}{100}
$$

The total internal charge from $t_a$ to $t_b$ is then:

$$
\hat A(t_a, t_b)
=
\sum_j \hat r_{k_j} \cdot \Delta t_j
$$

where each $\Delta t_j$ is the overlap of $[t_a, t_b)$ with one discount window.

For any stream that remains within the first 180 days, $d_k = 0$ and the formula reduces to the simpler constant-rate model:

$$
\hat A(t_a, t_b) = \hat r \cdot (t_b - t_a)
$$

## 4. Trial Period (Cliff)

### 4.1 Cliff Definition

Every new subscription starts with a free trial:

$$
L = 7 \text{ days} = 604{,}800 \text{ seconds}
$$

Let the trial end timestamp be:

$$
t_{\text{trial}} = t_0 + L
$$

No streaming charge is applied before $t_{\text{trial}}$.

### 4.2 Piecewise Charging Function

Ignoring long-lived discount windows for clarity, the charge from the moment of subscription is:

$$
\operatorname{charge}(t) =
\begin{cases}
0, & t \le t_0 + L \\
\hat r \cdot (t - t_0 - L), & t > t_0 + L
\end{cases}
$$

In the actual collection path, the contract charges only the interval that has not already been settled. Define:

$$
t_s = \max(\ell, t_{\text{trial}})
$$

Then the newly chargeable amount at time $t$ is:

$$
\hat A_{\text{new}}(\ell, t) =
\begin{cases}
0, & t \le t_s \\
\hat A(t_s, t), & t > t_s
\end{cases}
$$

### 4.3 Transition Condition

The protocol emits a one-time free-to-paid transition event the first time a collection occurs after the cliff and the configured rate is positive:

$$
t > t_{\text{trial}} \land \hat r > 0
$$

This is an observability event only; it does not change the mathematical model.

### 4.4 State Transition Diagram

```mermaid
flowchart LR
    A["Subscribe at t0"] --> B["Trial window [t0, t0 + L)"]
    B --> C["Paid streaming window"]
    C --> D{"Balance exhausted?"}
    D -- "No" --> C
    D -- "Yes" --> E["Grace period of G seconds"]
    E --> F["Inactive unless topped up"]
```

## 5. Balance Accumulation Logic

### 5.1 Internal Balance Accounting

At creation, a deposit of $B_0$ whole tokens is stored internally as:

$$
\hat B_0 = B_0 \cdot P
$$

After a collection cycle with newly accrued charge $\hat A_{\text{new}}$, the raw internal balance updates as:

$$
\hat B' = \hat B - \hat A_{\text{new}}
$$

Conceptually this is the same as:

$$
\text{remaining balance} = \text{deposit} - \text{accrued amount}
$$

but performed in nano-token precision.

### 5.2 Whole-Token Payout and Remainder Carry

Because token transfers occur in whole token units as represented by the contract's token interface, the protocol floors each payout and carries forward the remainder.

Let:

$$
\hat A_{\text{gross}} = \hat A_{\text{new}} + \rho
$$

and let the currently spendable internal balance be:

$$
\hat B_{\text{avail}} = \max(\hat B, 0)
$$

The contract caps the payout numerator at available funds:

$$
\hat A_{\text{pay}} = \min(\hat A_{\text{gross}}, \hat B_{\text{avail}} + \rho)
$$

The transfer amount in whole tokens is:

$$
X = \left\lfloor \frac{\hat A_{\text{pay}}}{P} \right\rfloor
$$

The carried remainder becomes:

$$
\rho' = \hat A_{\text{gross}} - X P
$$

Under normal funded operation, $\rho'$ is sub-token dust in the interval $[0, P)$. If the stream becomes underfunded, the same field can temporarily carry forward unpaid nano-units as well as dust, because payout is capped while raw accrual is still accounted for.

### 5.3 Depletion Condition

Ignoring grace-period handling, depletion occurs when cumulative charge reaches or exceeds available balance:

$$
\hat A_{\text{cumulative}} \ge \hat B_0
$$

Equivalently:

$$
\hat B(t) \le 0
$$

The active-check path uses a strict inequality:

$$
\hat B > \hat A_{\text{potential}}
$$

not $\ge$. This means a stream is considered inactive exactly at the point where pending charge equals remaining balance.

### 5.4 Grace Period After Exhaustion

When a collection determines that:

$$
\hat A_{\text{new}} > \hat B
$$

the contract marks the timestamp of first exhaustion, caps the payout at available funds, and grants a grace window:

$$
G = 86{,}400 \text{ seconds}
$$

The stream can still report as active during:

$$
t \le t_{\text{exhausted}} + G
$$

but this does not permit the contract to overdraw the vault. Payout remains capped by available balance.

## 6. Cancellation and Refund Model

### 6.1 Cancellation Sequence

At cancellation time $t_c$, the contract performs the following steps:

1. settle any charge that has accrued up to the cancellation timestamp,
2. if $t_c - t_0 < D_{\min}$, apply an early-cancel penalty,
3. subtract the subscription's configured rate from the channel-level aggregate flow tracker, and
4. refund the unspent whole-token amount to the payer.

### 6.2 Settlement Before Refund

If cancellation occurs at time $t_c$, the contract first applies the same collection formula used by `collect`:

$$
\hat A_{\text{cancel}} = \hat A_{\text{new}}(\ell, t_c)
$$

After settlement:

$$
\hat B_{\text{post}} = \hat B - \hat A_{\text{cancel}}
$$

### 6.3 Early-Cancel Penalty

The minimum-duration rule is implemented as a penalty floor, not as a rejection. Define the penalty in internal units as:

$$
\hat \Pi(t_c) =
\begin{cases}
\min(\hat r D_{\min}, \hat B_{\text{post}}), & t_c - t_0 < D_{\min} \\
0, & t_c - t_0 \ge D_{\min}
\end{cases}
$$

For zero-rate tiers, $\hat r = 0$, so $\hat \Pi(t_c) = 0$ even inside the penalty window.

After the penalty is applied, the final internal balance is:

$$
\hat B_{\text{final}} = \hat B_{\text{post}} - \hat \Pi(t_c)
$$

This mechanism guarantees a minimum creator entitlement against flash subscribe/cancel behavior. If the remaining balance is smaller than the penalty floor, the entire remaining balance is consumed and the refund becomes zero.

### 6.4 Refund Formula

The refund is the whole-token floor of the positive post-settlement, post-penalty balance:

$$
R =
\begin{cases}
\left\lfloor \dfrac{\hat B_{\text{final}}}{P} \right\rfloor, & \hat B_{\text{final}} > 0 \\
0, & \hat B_{\text{final}} \le 0
\end{cases}
$$

This is the on-chain form of the simpler conceptual rule:

$$
\text{refund} = \text{deposit} - \text{accrued amount} - \text{early-cancel penalty}
$$

subject to flooring and non-negativity.

### 6.5 Important Trial Interaction

Because the current constants satisfy:

$$
D_{\min} = 1 \text{ day} < L = 7 \text{ days}
$$

there are two distinct cancellation regimes during the trial itself:

$$
0 \le t_c - t_0 < D_{\min}
\Rightarrow
\hat A_{\text{cancel}} = 0,\quad
\hat \Pi(t_c) = \min(\hat r D_{\min}, \hat B_{\text{post}})
$$

$$
D_{\min} \le t_c - t_0 < L
\Rightarrow
\hat A_{\text{cancel}} = 0,\quad
\hat \Pi(t_c) = 0
$$

So trial status alone does not determine refund size. The first 24 hours are governed by the penalty window, while the remainder of the 7-day cliff can still be cancelled with a full refund (up to whole-token flooring).

## 7. Minimum Duration Constraint

### 7.1 Formal Rule

The contract does not reject cancellation before $D_{\min}$. Instead, $D_{\min}$ defines the interval in which the creator's minimum entitlement is enforced:

$$
\hat \Pi(t_c) =
\begin{cases}
\min(\hat r D_{\min}, \hat B_{\text{post}}), & t_c - t_0 < D_{\min} \\
0, & t_c - t_0 \ge D_{\min}
\end{cases}
$$

with:

$$
D_{\min} = 86{,}400 \text{ seconds}
$$

Because token transfers occur in whole tokens, the effective transfer value is:

$$
\Pi = \left\lfloor \dfrac{\hat \Pi(t_c)}{P} \right\rfloor
$$

### 7.2 Security Rationale

This rule raises the cost of very short subscribe/cancel cycles without forcing the contract to keep a subscription locked until a hard unlock timestamp. A subscriber may still cancel immediately, but the creator is protected by a minimum payout floor, capped by the remaining balance.

## 8. Group Subscription Distribution

### 8.1 Channel Constraints

The current group subscription path enforces:

- exactly 5 creators per group channel, and
- percentage weights whose sum is exactly 100.

Let the creators be indexed by $i \in \{1,2,3,4,5\}$ and their percentages be $p_i$. Then:

$$
\sum_{i=1}^{5} p_i = 100
$$

### 8.2 Split of a Collected Amount

If a collection produces $X$ whole tokens for distribution, the ideal continuous share of creator $i$ is:

$$
X_i^* = X \cdot \frac{p_i}{100}
$$

The implementation uses integer division for the first four recipients and assigns the remainder to the final recipient to guarantee conservation:

$$
X_i =
\left\lfloor X \cdot \frac{p_i}{100} \right\rfloor
\quad\text{for } i \in \{1,2,3,4\}
$$

$$
X_5 = X - \sum_{i=1}^{4} X_i
$$

Therefore:

$$
\sum_{i=1}^{5} X_i = X
$$

### 8.3 Group Flow Rate Interpretation

The configured stream rate is a channel-level total:

$$
\hat r_{\text{group}} = \hat r
$$

The ideal internal rate attributable to creator $i$ is:

$$
\hat r_i^* = \hat r \cdot \frac{p_i}{100}
$$

and the corresponding ideal accrual over active billed time $\Delta t$ is:

$$
\hat A_i^* = \hat r_i^* \cdot \Delta t
$$

In practice, the contract performs the split at payout time on the whole-token amount $X$, not continuously per creator at nano precision.

### 8.4 Split of Early-Cancel Penalty

If early cancellation produces a whole-token penalty $\Pi$, the contract uses the same conservative split function as ordinary collections:

$$
\Pi_i = \left\lfloor \Pi \cdot \frac{p_i}{100} \right\rfloor
\quad\text{for } i \in \{1,2,3,4\}
$$

$$
\Pi_5 = \Pi - \sum_{i=1}^{4} \Pi_i
$$

Therefore:

$$
\sum_{i=1}^{5} \Pi_i = \Pi
$$

This preserves exact conservation across group creators even when the penalty does not divide evenly by the percentage schedule.

## 9. Security Considerations

### 9.1 No-Overdraw Collection

The contract never transfers more whole tokens than are actually present in the prepaid balance. Even if computed charge exceeds the remaining deposit, payout is capped by available balance.

### 9.2 Precision Conservation

Using $P = 10^9$ prevents small flow rates from vanishing under integer truncation. The remainder field ensures that sub-token fractions accumulate over time instead of being discarded on every collection.

### 9.3 Exact Depletion Boundary

Because active status is checked using:

$$
\hat B > \hat A_{\text{potential}}
$$

the stream becomes inactive exactly when pending charge matches remaining balance. Reviewers should treat this as an intentional strict-boundary rule.

### 9.4 Trial and Minimum-Duration Interaction

The free trial is longer than the minimum penalty window. Therefore, the protocol has three churn regimes: cancellation inside the first 24 hours triggers a penalty floor, cancellation after 24 hours but before 7 days returns the remaining deposit in full, and cancellation after the trial first settles accrued usage. This interaction is economically important and should be evaluated explicitly during review.

### 9.5 Group Split Determinism

The group payout algorithm is deterministic and conservative:

- percentage weights must sum to 100,
- integer truncation affects only intermediate recipients,
- the final recipient receives the rounding remainder, and
- total creator payout always equals the distributable amount.

## 10. Example Calculations

### Example 1: Single-Creator Stream After the Cliff

Assume:

- deposit $B_0 = 300$ tokens,
- rate $r = 3$ tokens/s,
- trial $L = 604{,}800$ s,
- collection at $t = t_0 + L + 9$ s.

Then:

$$
\Delta t_{\text{paid}} = 9
$$

$$
A = 3 \cdot 9 = 27 \text{ tokens}
$$

$$
R_{\text{remaining}} = 300 - 27 = 273 \text{ tokens}
$$

This matches the expected post-trial behavior for a direct stream.

### Example 2: Tiny Rate with Precision Carry

Assume a target rate of 10 tokens per week. In internal units:

$$
\hat r = \left\lfloor \frac{10 \cdot 10^9}{604{,}800} \right\rfloor = 16{,}534
$$

After one paid week:

$$
\hat A = 16{,}534 \cdot 604{,}800 = 9{,}999{,}763{,}200
$$

Whole-token payout:

$$
X = \left\lfloor \frac{9{,}999{,}763{,}200}{10^9} \right\rfloor = 9
$$

Remainder carried forward:

$$
\rho = 9{,}999{,}763{,}200 - 9 \cdot 10^9 = 999{,}763{,}200
$$

So the creator receives 9 tokens immediately, while the remaining fractional value is preserved for later collection instead of being lost.

### Example 3: Cancellation During Trial After the Penalty Window

Assume:

- deposit $B_0 = 100$ tokens,
- rate $r = 1$ token/s,
- cancel at $t_c = t_0 + 86{,}410$ s.

Because:

$$
D_{\min} < t_c - t_0 < L
$$

the subscription is still inside the 7-day trial, so:

$$
\hat A_{\text{cancel}} = 0
$$

It is also outside the early-cancel penalty window, so:

$$
\hat \Pi(t_c) = 0
$$

and:

$$
R = 100 \text{ tokens}
$$

The subscriber receives all 100 tokens back. By contrast, if the same subscription were cancelled inside the first 24 hours, the trial would still imply zero accrued usage but the early-cancel penalty would consume up to $r D_{\min}$ tokens.

### Example 4: Group Distribution with Rounding

Assume a group collection produces:

$$
X = 101 \text{ tokens}
$$

with percentages:

$$
(40, 25, 15, 10, 10)
$$

The first four payouts are:

$$
X_1 = \lfloor 101 \cdot 0.40 \rfloor = 40
$$

$$
X_2 = \lfloor 101 \cdot 0.25 \rfloor = 25
$$

$$
X_3 = \lfloor 101 \cdot 0.15 \rfloor = 15
$$

$$
X_4 = \lfloor 101 \cdot 0.10 \rfloor = 10
$$

The final creator receives the remainder:

$$
X_5 = 101 - (40 + 25 + 15 + 10) = 11
$$

So the distributed vector is:

$$
(40, 25, 15, 10, 11)
$$

and total payout remains exactly 101 tokens.

## 11. Conclusion

SubStream's payment model is a time-indexed prepaid stream with three defining properties:

- a rate-driven accrual function,
- a cliff that delays the start of billing, and
- a finite deposited balance that caps realizable payout.

Mathematically, the protocol is straightforward in the base case:

$$
\text{accrued} = \text{rate} \times \text{paid time}
$$

but the on-chain implementation adds important reviewer-facing details:

- nano-token precision via $P = 10^9$,
- carried remainder for sub-token continuity,
- an early-cancel minimum-entitlement penalty window,
- capped payout under depletion,
- deterministic whole-token split rules for group channels, and
- a piecewise long-duration discount schedule in the charge helper.

Together, these rules define the exact economic behavior of streaming subscriptions in the current SubStream contract design.

