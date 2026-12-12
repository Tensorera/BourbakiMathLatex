## 题面

**第 1 题**

设 G 是一个群，B 和 N 是 G 的两个子群，S 是 $W = N/(B \cap N)$ 的一个子集。对所有 $w \in W$，置 $C(w) = BwB$。假设第 1 项定义 1 的条件 (T1) 和 (T2) 得到满足，并且对任意 $s \in S$ 和 $w \in W$，两个关系 $C(s).C(w) = C(sw)$ 与 $C(s).C(sw) = C(w)$ 至少有一个成立，且 $B \cup C(s)$ 对所有 $s \in S$ 都是 G 的子群。证明条件 (T3) 得到满足。此外，若 B 在 $B \cup C(s)$ 中的指数为 $\geqslant 3$，则 (G, B, N, S) 是 Tits 系统。

## 解答

令 $H_s=B\cup C(s)$。因 $H_s$ 是子群且 $C(s)$ 在其中是 $B$ 之外的唯一双陪集，有 $C(s)^2\subset H_s$。若 $C(s)C(w)=C(sw)$，所求 (T3) 已成立。否则由题设 $C(s)C(sw)=C(w)$，故
$$
C(s)C(w)=C(s)^2C(sw)\subset H_sC(sw)=C(sw)\cup C(w).
$$
这仍是 (T3)。若 $[H_s:B]\ge3$，$H_s$ 在 $H_s/B$ 上的作用中，$B$ 对基点外的点传递，因为仅有两个双陪集。若某代表元 $n_s$ 正规化 $B$，则 $B$ 也固定 $n_sB$，与基点外至少有两个点矛盾。由 $n_s^2\in B$，若 $n_sBn_s\subset B$ 实际必相等并给正规化，故 (T4) 成立。

---
