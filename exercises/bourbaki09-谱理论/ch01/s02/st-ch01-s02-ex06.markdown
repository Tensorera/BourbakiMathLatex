## 题面

设 $k \geqslant 1$ 为整数。对每个整数 $N \geqslant 1$，用 $S_k(N)$ 表示不包含 $A \subset \{1, \ldots, N\}$ 个成等差数列的元素的集合 $k$ 的最大基数；也就是说，对任意 $n_0 \geqslant 0$、$h \geqslant 1$、$\ell \geqslant 1$，若 $\{n_0 + h, n_0 + 2h, \ldots, n_0 + \ell h\} \subset A$，则 $\ell < k$。

**a)** 证明极限

$$
s _ {k} = \lim _ {\mathrm{N} \to + \infty} \frac {\mathrm{S} _ {k} (\mathrm{N})}{\mathrm{N}}
$$

存在。

**b)** 证明 $s_{1}=s_{2}=0$。可以证明（“Szemerédi 定理”，参见 E. SZEMERÉDI, On sets of integers containing no k elements in arithmetic progression, Acta Arithmetica XXVII, 1975, 199--245）：对所有 $s_{k}=0$ 有 $k\geqslant1$；至于 k=3 的情形，参见 II，第 270 页，习题 23。

## 解答

a) 将避免 $k$ 项等差数列的集合分到 $[1,M]$ 与 $[M+1,M+N]$。平移第二段后，两部分各自仍避免此数列，故 $S_k(M+N)\le S_k(M)+S_k(N)$。Fekete 引理即得比值极限。b) 避免一项只能为空，避免两项时至多一个点，因为任何两个不同整数都构成两项等差数列。所以 $S_1(N)=0$、$S_2(N)=1$，极限均零。

---
