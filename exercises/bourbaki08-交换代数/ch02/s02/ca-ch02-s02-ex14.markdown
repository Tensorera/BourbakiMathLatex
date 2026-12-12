## 题面

**第 14 题** ¶

(a) 设 A 是左 Noether 环（不必交换），a 是 A 的一个左理想。假设存在左理想 b ≠ 0 使 a ∩ b = 0。

证明每个元素 $a \in \mathfrak{a}$ 都是右零因子。（设 $b \neq 0$ 是 b 的一个元素，令 $a_{n} = Ab + Aba + \cdots + Aba^{n}$ ；考虑使 $a_{n} = a_{n+1}$ 的最小整数 n。

**(b)** 设 E 是域 K 上的无穷维向量空间，A 是环 $\operatorname{End}_{\mathbb{K}}(\operatorname{E})$ 。给出 A 的两个元素 u、v 的例子，使 u 与 v 都不是右零因子且 $Au \cap Av = 0$ 。

## 解答

**(a)** 这里“右零因子”指存在非零 $x$ 使 $xa=0$。反设右乘 $a$ 单射。取 $0\ne b\in\mathfrak b$，定义 $L_n=\sum_{i=0}^{n}Ab a^i$。左 Noether 性给出最小的 $n\ge0$ 使 $L_n=L_{n+1}$。因而可写 $ba^{n+1}=c_0b+c_1ba+\cdots+c_nba^n$。除 $c_0b$ 外所有项均在左理想 $\mathfrak a$，而 $c_0b$ 在 $\mathfrak b$，所以它为零。消去右边共同的 $a$，可得 $ba^n\in L_{n-1}$（$n=0$ 时得到 $b=0$）。这与 $n$ 的极小性矛盾，故右乘 $a$ 不可能单射。

**(b)** 分解 $E=E_1\oplus E_2$，其中两项都与 $E$ 同维。令 $u$ 在 $E_1$ 上为到 $E$ 的同构、在 $E_2$ 上为零；$v$ 则在 $E_2$ 上为到 $E$ 的同构、在 $E_1$ 上为零。$u,v$ 都满射，因此不是右零因子。若 $w\in Au\cap Av$，从 $w=\alpha u$ 知它在 $E_2$ 上为零，从 $w=\beta v$ 知它在 $E_1$ 上也为零。因此交为零。

---
