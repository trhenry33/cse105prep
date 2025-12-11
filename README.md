# 🎓 Undecidability Proofs: Problems, Solutions, and the Master Template

This document covers common undecidability problems in Theoretical Computer Science, solved using the technique of **reduction**, and provides a formal structure for writing these proofs.

## $\text{I. Undecidable Languages Reference}$

We will use the following known undecidable languages for our proofs:
* $A_{TM} = \{< M, w > | M \text{ is a TM and } M \text{ accepts } w\}$
* $HALT_{TM} = \{< M, w > | M \text{ is a TM and } M \text{ halts on } w\}$
* $E_{TM} = \{< M > | M \text{ is a TM and } L(M) = \emptyset\}$

---

## $\text{II. Problems and Solutions}$

### $\text{Problem 1: Undecidability of } E_{TM}$

**Given:** $E_{TM} = \{< M > | M \text{ is a TM and } L(M) = \emptyset\}$

**Prove that $E_{TM}$ is undecidable.**

**Solution Strategy:** Reduction from $A_{TM}$.

| Step | Proof Outline |
| :--- | :--- |
| **Assume:** | We have a TM $R$ that decides $E_{TM}$. |
| **Build:** (TM $M_{A_{TM}}$) | On input $< M, w >$: 1. Build $N$: "On input $x$: Simulate $M$ on $w$. If $M$ accepts $w$, accept $x$. If $M$ rejects $w$, reject $x$." 2. Run $R$ on $< N >$. If $R$ rejects, accept; If $R$ accepts, reject. |
| **Correctness:** | $\bullet < M, w > \in A_{TM} \iff L(N) = \Sigma^* \iff L(N) \neq \emptyset \iff < N > \notin E_{TM}$ |
| | $\bullet < M, w > \notin A_{TM} \iff L(N) = \emptyset \iff < N > \in E_{TM}$ |
| **Conclusion:** | If $E_{TM}$ were decidable, $A_{TM}$ would be decidable, which is a contradiction. $\therefore E_{TM}$ is undecidable. |

---

### $\text{Problem 2: Undecidability of } EQ_{TM}$

**Given:** $EQ_{TM} = \{< M_1, M_2 > | M_1 \text{ and } M_2 \text{ are TMs and } L(M_1) = L(M_2)\}$

**Prove that $EQ_{TM}$ is undecidable. (Hint: use $E_{TM}$)**

**Solution Strategy:** Reduction from $E_{TM}$.

| Step | Proof Outline |
| :--- | :--- |
| **Assume:** | We have a TM $R$ that decides $EQ_{TM}$. |
| **Build:** (TM $M_{E_{TM}}$) | On input $< M >$: 1. Build $Z$: a TM that accepts **no strings** ($L(Z) = \emptyset$). 2. Run $R$ on $< M, Z >$. If $R$ accepts, accept; If $R$ rejects, reject. |
| **Correctness:** | $\bullet < M > \in E_{TM} \iff L(M) = \emptyset \iff L(M) = L(Z) \iff < M, Z > \in EQ_{TM}$ |
| **Conclusion:** | If $EQ_{TM}$ were decidable, $E_{TM}$ would be decidable, which is a contradiction. $\therefore EQ_{TM}$ is undecidable. |

---

### $\text{Problem 3: Undecidability of } REGULAR_{TM}$

**Given:** $REGULAR_{TM} = \{< M > | M \text{ is a TM and } L(M) \text{ is a regular language}\}$

**Prove that $REGULAR_{TM}$ is undecidable.**

**Solution Strategy:** Reduction from $A_{TM}$.

| Step | Proof Outline |
| :--- | :--- |
| **Assume:** | We have a TM $R$ that decides $REGULAR_{TM}$. |
| **Build:** (TM $M_{A_{TM}}$) | On input $< M, w >$: 1. Build $N$: "On input $x$: If $x \in \{0^n1^n \mid n \geq 0\}$, simulate $M$ on $w$. If $M$ accepts $w$, accept $x$; else reject $x$. If $x \notin \{0^n1^n\}$, reject $x$." 2. Run $R$ on $< N >$. If $R$ accepts, reject; If $R$ rejects, accept. |
| **Correctness:** | $\bullet M$ accepts $w \iff L(N) = \{0^n1^n\}$, which is **not regular**. $\iff R$ rejects $\iff M_{A_{TM}}$ accepts. |
| | $\bullet M$ does not accept $w \iff L(N) = \emptyset$, which **is regular**. $\iff R$ accepts $\iff M_{A_{TM}}$ rejects. |
| **Conclusion:** | If $REGULAR_{TM}$ were decidable, $A_{TM}$ would be decidable, which is a contradiction. $\therefore REGULAR_{TM}$ is undecidable. |

---

### $\text{Problem 4: Undecidability of } FIVE_{TM}$

**Given:** $FIVE_{TM} = \{< M > | M \text{ is a TM and } |L(M)| = 5\}$

**Prove that $FIVE_{TM}$ is undecidable.**

**Solution Strategy:** Reduction from $A_{TM}$.

| Step | Proof Outline |
| :--- | :--- |
| **Assume:** | We have a TM $R$ that decides $FIVE_{TM}$. |
| **Build:** (TM $M_{A_{TM}}$) | On input $< M, w >$: 1. Build $N$: "On input $x$: i. If $x$ is one of five fixed strings ($s_1, ..., s_5$), immediately **accept**. ii. Otherwise, simulate $M$ on $w$. If $M$ accepts $w$, accept; else reject." 2. Run $R$ on $< N >$. If $R$ accepts, reject; If $R$ rejects, accept. |
| **Correctness:** | $\bullet w \notin L(M) \iff N$ accepts *exactly* $\{s_1, ..., s_5\}$. $\iff |L(N)| = 5 \iff < N > \in FIVE_{TM}$. |
| | $\bullet w \in L(M) \iff N$ accepts $\{s_1, ..., s_5\}$ **plus all other strings**. $\iff |L(N)| > 5 \iff < N > \notin FIVE_{TM}$. |
| **Conclusion:** | If $FIVE_{TM}$ were decidable, $A_{TM}$ would be decidable, which is a contradiction. $\therefore FIVE_{TM}$ is undecidable. |

---

### $\text{Problem 5: Undecidability of } 010_{TM}$

**Given:** $010_{TM} = \{< M > | M \text{ is a TM and } 010 \in L(M)\}$

**Prove that $010_{TM}$ is undecidable.**

**Solution Strategy:** Reduction from $A_{TM}$.

| Step | Proof Outline |
| :--- | :--- |
| **Assume:** | We have a TM $R$ that decides $010_{TM}$. |
| **Build:** (TM $M_{A_{TM}}$) | On input $< M, w >$: 1. Build $N$: "On input $x$: i. If $x = 010$: simulate $M$ on $w$. If $M$ accepts $w$, accept; else reject. ii. If $x \neq 010$: reject." 2. Run $R$ on $< N >$. If $R$ accepts, accept; If $R$ rejects, reject. |
| **Correctness:** | $\bullet < M, w > \in A_{TM} \iff M$ accepts $w \iff 010 \in L(N) \iff < N > \in 010_{TM}$. |
| | $\bullet < M, w > \notin A_{TM} \iff M$ does not accept $w \iff 010 \notin L(N) \iff < N > \notin 010_{TM}$. |
| **Conclusion:** | If $010_{TM}$ were decidable, $A_{TM}$ would be decidable, which is a contradiction. $\therefore 010_{TM}$ is undecidable. |

---

### $\text{Problem 6: Undecidability of } DISJOINT_{TM}$

**Given:** $DISJOINT_{TM} = \{< M_1, M_2 > | M_1 \text{ and } M_2 \text{ are TMs and } L(M_1) \cap L(M_2) = \emptyset\}$

**Prove that $DISJOINT_{TM}$ is undecidable.**

**Solution Strategy:** Reduction from $E_{TM}$.

| Step | Proof Outline |
| :--- | :--- |
| **Assume:** | We have TM $R$ that decides $DISJOINT_{TM}$. |
| **Build:** (TM $M_{E_{TM}}$) | On input $< M >$: 1. Build $Z$: a TM that **accepts all strings** ($L(Z) = \Sigma^*$). 2. Run $R$ on $< M, Z >$. If $R$ accepts, accept; If $R$ rejects, reject. |
| **Correctness:** | $\bullet < M > \in E_{TM} \iff L(M) = \emptyset \iff L(M) \cap L(Z) = \emptyset \iff < M, Z > \in DISJOINT_{TM}$. |
| | $\bullet < M > \notin E_{TM} \iff L(M) \neq \emptyset \iff L(M) \cap L(Z) \neq \emptyset \iff < M, Z > \notin DISJOINT_{TM}$. |
| **Conclusion:** | If $DISJOINT_{TM}$ were decidable, $E_{TM}$ would be decidable, which is a contradiction. $\therefore DISJOINT_{TM}$ is undecidable. |

---

### $\text{Problem 7: Undecidability of } ALL_{TM}$

**Given:** $ALL_{TM} = \{< M > | M \text{ is a TM and } L(M) = \Sigma^*\}$

**Prove that $ALL_{TM}$ is undecidable.**

**Solution Strategy:** Reduction from $A_{TM}$.

| Step | Proof Outline |
| :--- | :--- |
| **Assume:** | We have TM $R$ that decides $ALL_{TM}$. |
| **Build:** (TM $M_{A_{TM}}$) | On input $< M, w >$: 1. Build $N$: "On any input $x$: Simulate $M$ on $w$. If $M$ accepts $w$, accept $x$; If $M$ rejects $w$, reject $x$." 2. Run $R$ on $< N >$. If $R$ accepts, accept; If $R$ rejects, reject. |
| **Correctness:** | $\bullet M$ accepts $w \iff N$ accepts all strings $\iff L(N) = \Sigma^* \iff < N > \in ALL_{TM}$. |
| | $\bullet M$ rejects $w \iff N$ rejects all strings $\iff L(N) = \emptyset \iff < N > \notin ALL_{TM}$. |
| **Conclusion:** | If $ALL_{TM}$ were decidable, $A_{TM}$ would be decidable, which is a contradiction. $\therefore ALL_{TM}$ is undecidable. |

---

### $\text{Problem 8: Undecidability of } CONTAIN_{TM}$

**Given:** $CONTAIN_{TM} = \{< M_1, M_2 > | M_1 \text{ and } M_2 \text{ are TMs and } L(M_1) \subseteq L(M_2)\}$

**Prove that $CONTAIN_{TM}$ is undecidable.**

**Solution Strategy:** Reduction from $E_{TM}$.

| Step | Proof Outline |
| :--- | :--- |
| **Assume:** | We have TM $R$ that decides $CONTAIN_{TM}$. |
| **Build:** (TM $M_{E_{TM}}$) | On input $< M >$: 1. Let $M_1 = M$. 2. Build $M_2$: a TM that **always rejects** ($L(M_2) = \emptyset$). 3. Run $R$ on $< M_1, M_2 >$. If $R$ accepts, accept; If $R$ rejects, reject. |
| **Correctness:** | $\bullet < M > \in E_{TM} \iff L(M_1) = \emptyset$. Since $\emptyset \subseteq \emptyset = L(M_2)$, we have $L(M_1) \subseteq L(M_2) \iff < M_1, M_2 > \in CONTAIN_{TM}$. |
| | $\bullet < M > \notin E_{TM} \iff L(M_1) \neq \emptyset$. Since $L(M_2) = \emptyset$, $L(M_1)$ cannot be a subset of $L(M_2)$. $\iff < M_1, M_2 > \notin CONTAIN_{TM}$. |
| **Conclusion:** | If $CONTAIN_{TM}$ were decidable, $E_{TM}$ would be decidable, which is a contradiction. $\therefore CONTAIN_{TM}$ is undecidable. |

---

### $\text{Problem 9: Undecidability of } TOTAL_{TM}$

**Given:** $TOTAL_{TM} = \{< M > | M \text{ is a TM that halts on all inputs}\}$

**Prove that $TOTAL_{TM}$ is undecidable.**

**Solution Strategy:** Reduction from $HALT_{TM}$.

| Step | Proof Outline |
| :--- | :--- |
| **Assume:** | We have a TM $R$ that decides $TOTAL_{TM}$. |
| **Build:** (TM $M_{HALT_{TM}}$) | On input $< M, w >$: 1. Build $N$: "On input $x$: i. If $x \neq w$, immediately **halt** (and accept). ii. If $x = w$, simulate $M$ on $w$ and then **halt** (and accept)." 2. Run $R$ on $< N >$. If $R$ accepts, accept; If $R$ rejects, reject. |
| **Correctness:** | $\bullet M$ halts on $w \iff N$ halts on all inputs $\iff < N > \in TOTAL_{TM}$. |
| | $\bullet M$ does not halt on $w \iff N$ loops on $x=w \iff < N > \notin TOTAL_{TM}$. |
| **Conclusion:** | If $TOTAL_{TM}$ were decidable, $HALT_{TM}$ would be decidable, which is a contradiction. $\therefore TOTAL_{TM}$ is undecidable. |

---

### $\text{Problem 10: Undecidability of } UNREACHABLE_{TM}$

**Given:** $UNREACHABLE_{TM} = \{< M, q > | M \text{ is a TM and } q \text{ is an unreachable state of } M\}$

**Prove that $UNREACHABLE_{TM}$ is undecidable.**

**Solution Strategy:** Reduction from $A_{TM}$.

| Step | Proof Outline |
| :--- | :--- |
| **Assume:** | We have a TM $R$ that decides $UNREACHABLE_{TM}$. |
| **Build:** (TM $M_{A_{TM}}$) | On input $< M, w >$: 1. Build $N$ with a special state $q'$: "On input $x$: i. Simulate $M$ on $w$. ii. If $M$ accepts $w$, transitition into $q'$ and halt. iii. If $M$ rejects or loops, never enter $q'$." 2. Run $R$ on $< N, q' >$. If $R$ says $q'$ is unreachable, reject; If $R$ says $q'$ is reachable, accept. |
| **Correctness:** | $\bullet M$ accepts $w \iff q'$ is reachable (on any input $x$) $\iff < N, q' > \notin UNREACHABLE_{TM}$. |
| | $\bullet M$ does not accept $w \iff q'$ is unreachable (on any input $x$) $\iff < N, q' > \in UNREACHABLE_{TM}$. |
| **Conclusion:** | If $UNREACHABLE_{TM}$ were decidable, $A_{TM}$ would be decidable, which is a contradiction. $\therefore UNREACHABLE_{TM}$ is undecidable. |

---

## $\text{III. THE MASTER TEMPLATE: Proving a Language is Undecidable}$

This **5-Section Proof Structure** is required for formal proofs.

### $\text{PART 1 — Goal and Strategy (The What and How)}$

| Reduction from $A_{TM}$ | Diagonalization |
| :--- | :--- |
| **Goal:** We will prove that the language $L$ is undecidable. **Strategy:** We give a reduction from $A_{TM}$. | **Goal:** We will prove that the language $L$ is undecidable. **Strategy:** We use a diagonalization argument. |

### $\text{PART 2 — Setup (The Given and Assumption)}$

Assumes the existence of a decider for the target language $L$.

> Assume, for contradiction, that $L$ is decidable. Then there exists a Turing machine $D$ such that $D$ decides $L$. We will use $D$ to construct a decider for $A_{TM}$ (or $E_{TM}$/ $HALT_{TM}$), contradicting its known undecidability.

### $\text{PART 3 — Construction (The Recipe)}$

This defines the reduction function $f(\cdot)$ and the TM $R$ that uses the assumed decider $D$.



> **We construct a Turing machine $R$ that decides $A_{TM}$.**
>
> **On input $\langle M, w \rangle$, machine $R$:**
>
> 1. Computes the string $f(\langle M, w \rangle)$ by **building a new Turing Machine $M'$**. (Define $M'$ explicitly to incorporate the $M$ on $w$ simulation).
> 2. Runs the assumed decider $D$ on input $\langle M' \rangle$.
> 3. Interprets $D$'s answer: If $D$ accepts, $R$ rejects; if $D$ rejects, $R$ accepts (or vice-versa, to ensure correctness).

### $\text{PART 4 — Correctness (The Why It Works)}$

This proves the **if and only if** condition $x \in A_{TM} \iff f(x) \in L$.

| Direction | Description |
| :--- | :--- |
| **($\implies$ direction)** | Assume $\langle M, w \rangle \in A_{TM}$. Show that $M$ accepts $w$, which by the construction of $M'$, guarantees that $f(\langle M, w \rangle) \in L$. Thus $D$ accepts, and $R$ correctly follows its acceptance logic. |
| **($\impliedby$ direction)** | Assume $f(\langle M, w \rangle) \in L$. Show that this acceptance by $D$ implies, by the construction of $M'$, that $M$ must accept $w$. Thus $\langle M, w \rangle \in A_{TM}$, and $R$ correctly accepts. |

### $\text{PART 5 — Conclusion (Q.E.D.)}$

> This contradicts the known undecidability of $A_{TM}$. Therefore, no such decider $D$ can exist, and the language $L$ is undecidable. $\Box$
