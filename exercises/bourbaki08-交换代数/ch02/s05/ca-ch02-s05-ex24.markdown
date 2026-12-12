## 题面

**第 24 题**

设 $\mathbf{A}$ 是一个使 $\operatorname{Spec}(\mathbf{A})$ 连通的环。

**(a)** 若 M 是一个秩为 n 的投射 A-模，则 M 的每个不化为 0 的直因子 N 都有一个 $\leqslant n$ 的秩。

**(b)** 设 $u$ 是有限秩投射 A-模 $M$ 到有限秩投射 A-模 $M'$ 的一个同态，使得 $u(M)$ 是 $M'$ 的一个直因子。证明 $\operatorname{Ker}(u)$ 这时是 $M$ 的直因子（参看习题 23），并且

$$
\operatorname{rg} (\operatorname{Ker} (u)) + \operatorname{rg} (\operatorname{Im} (u)) = \operatorname{rg} (\mathbf {M}).
$$

此外，转置 ${}^t u$ 满足：${}^t u(\mathbf{M}^*)$ 是 $\mathbf{M}^*$ 的直因子，且 $\operatorname{rg}({}^t u(\mathbf{M}^*)) = \operatorname{rg}(u(\mathbf{M}))$ （参看 § 3 习题 14 (a)）。

## 解答

**(a)** $N$ 是有限投射模的直因子，仍有限投射，其秩函数局部常值。谱连通使它常值，而且因 $N\ne0$，该值正（若秩处处零，局部化判准给 $N=0$）。逐处比较它与 $M$ 的秩得不超过 $n$。

**(b)** $\operatorname{im}u$ 是 $M'$ 的有限投射直因子，因而 $M\to\operatorname{im}u$ 分裂。用 $M=\ker u\oplus L$ 及 $L\simeq\operatorname{im}u$，逐处比较秩得等式。转置的定义域应为 $M'^*$，不是题面的 $M^*$。在这两个直和分解的对偶下，转置只有对应 $L^*$ 的同构块与零块，故其像是 $M^*$ 的直因子，秩为 $\operatorname{im}u$ 的秩。

---
