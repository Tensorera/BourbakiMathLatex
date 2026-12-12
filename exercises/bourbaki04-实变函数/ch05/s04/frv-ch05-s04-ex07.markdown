## 题面

设 $(u_{n})$ 是一个项 $>0$ 的收敛级数。

a) 证明

$$
\lim _ {n \rightarrow \infty} \frac {u _ {1} + 2 u _ {2} + \cdots + n u _ {n}}{n} = 0.
$$

b) 证明

$$
\sum_ {n = 1} ^ {\infty} \frac {u _ {1} + 2 u _ {2} + \cdots + n u _ {n}}{n (n + 1)} = \sum_ {n = 1} ^ {\infty} u _ {n}
$$

$$
\left(\text { write } \frac {1}{n (n + 1)} = \frac {1}{n} - \frac {1}{n + 1}\right).
$$

c) 由 a) 与 b) 推出

$$
\lim _ {n \to \infty} n (u _ {1} u _ {2} \dots u _ {n}) ^ {1 / n} = 0
$$

以及

$$
\sum_ {n = 1} ^ {\infty} \frac {(n ! u _ {1} u _ {2} \dots u _ {n}) ^ {1 / n}}{n + 1} <   \sum_ {n = 1} ^ {\infty} u _ {n}
$$

（应用 III, p.~93 的不等式 (8)）。

## 解答

令 $S_n=\sum_{k=1}^n k u_k$。

**a)** 固定 $N$，$S_n/n\le S_N/n+\sum_{k>N}u_k$。取上极限再让 $N\to\infty$，得 $S_n/n\to0$。

**b)** 各项非负，可交换求和。恒等式 $\sum_{n\ge k}1/[n(n+1)]=1/k$ 给
$$
\sum_{n\ge1}\frac{S_n}{n(n+1)}
=\sum_{k\ge1}ku_k\sum_{n\ge k}\frac1{n(n+1)}
=\sum_{k\ge1}u_k.
$$

**c)** 对 $u_1,2u_2,\dots,nu_n$ 使用算术、几何平均不等式：
$$
(n!\,u_1\cdots u_n)^{1/n}\le S_n/n .
$$
又 $n/(n!)^{1/n}\to e$，故第一极限为零。将上述不等式除以 $n+1$ 再求和。至少对一个 $n\ge2$ 有严格不等式，否则 $ku_k$ 在所有 $k$ 上相等，与级数收敛及 $u_k>0$ 矛盾。结合 b) 即得严格界。

---
