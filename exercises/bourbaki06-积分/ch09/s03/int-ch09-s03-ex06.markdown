## 题面

设 E 为一个集合，T 为 E 的子集所成的一个 σ-集环，m 为 (E, T) 上的一个抽象测度。假设 $m(E)$ 有限，并且对每个 $B \in T$（满足 $m(B) > 0$），存在集合 $A \in T$，使得 $A \subset B$ 且 $0 < m(A) < m(B)$。则对每个 $B \in T$ 与每个满足 $0 \leqslant t \leqslant m(B)$ 的数 t，存在集合 $A \in T$，使得 $m(A) = t$ 且 $A \subset B$。

## 解答

在任一个正测度的可测集 $C$ 中，可以找到测度严格正且至多为任意给定 $\eta>0$ 的子集。若当前集的测度超过 $\eta$，用题设分为两个正测度的部分，再保留测度较小的一份；每次至少减半，故有限步后满足要求。

固定 $B,t$。构造递增集 $A_0=\varnothing\subset A_1\subset\cdots\subset B$，且 $m(A_n)\le t$。在第 $n$ 步，令
$$
s_n=\sup\{m(C):C\subset B\setminus A_n,\ C\in\mathfrak T,\ m(C)\le t-m(A_n)\}.
$$
若 $s_n>0$，取这样的 $C_n$ 使 $m(C_n)\ge s_n/2$，令 $A_{n+1}=A_n\cup C_n$；若已到 $t$ 则保持不变。设 $A=\bigcup_n A_n$，由下连续性 $m(A)=\lim m(A_n)\le t$。若余量 $t-m(A)=d>0$，则 $B\setminus A$ 的测度至少为 $d$，由首段有 $C\subset B\setminus A$ 使 $0<m(C)\le d$。此集在每一步都是允许候选，故每次增加至少 $m(C)/2$，与总量不超过 $t$ 矛盾。因此 $m(A)=t$。

---
