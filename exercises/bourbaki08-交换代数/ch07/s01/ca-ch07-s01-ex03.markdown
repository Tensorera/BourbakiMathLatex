## 题面

**第 3 题**

设 A 是 Noether 整环，p 是高 1 的素理想。

证明 A: $p \neq A$ （在 A 的分式域中）。（若 $c \neq 0$ 是 p 的元素，注意 $p \in \text{Ass}(A/Ac)$ ，并据此推出 Ac: $p \neq Ac$ ，依据是第 IV 章，§2，习题 30。）对非 Noether 的整环该结果仍成立吗（考虑一个高 1 的非离散赋值环）？

## 解答

取 $0\ne c\in\mathfrak p$。由于 $\mathfrak p$ 高为一，它在 $(c)$ 上极小，于是在 Noether 情形属于 $\operatorname{Ass}_A(A/Ac)$。故有 $y\in A\setminus Ac$ 使 $\mathfrak p y\subset Ac$。于是 $y/c\in A:\mathfrak p$ 但 $y/c\notin A$。

不带 Noether 假设时不成立。取非离散秩一赋值环 $V$，极大理想 $\mathfrak m$ 高为一。其赋值群的正元素可任意接近零。若 $x\notin V$，则 $v(x)<0$，可选 $y\in\mathfrak m$ 使 $0<v(y)<-v(x)$，故 $xy\notin V$。因此 $V:\mathfrak m=V$。例如 $t$ 阶赋值在 $\bigcup_j k(t^{1/j!})$ 上的值群为 $\mathbb Q$，给出这样的环。

---
