## 题面

**第 6 题**

设 A 为具有对偶化模的局部 Noether 环，M 为有限生成 A-模，n 为整数。

**a)** 为使 A-模 $H_{\mathrm{A}}^{n}(\mathrm{M})$ 的长度有限，必须且只需对 A 的每个异于 $m_{A}$ 的素理想 p，有 $\mathrm{H}_{\mathrm{A}_{\mathfrak{p}}}^{n-\dim(\mathrm{A}/\mathfrak{p})}(\mathrm{M}_{\mathfrak{p}})=0$（利用 Grothendieck 对偶）。

**b)** 为使 $\mathrm{H}_{\mathrm{A}}^{i}(\mathrm{M})$ 对每个 $i \leqslant n$ 长度有限，必须且只需有 $\operatorname{prof}(\mathrm{M}_{\mathfrak{p}}) + \dim(\mathrm{A}/\mathfrak{p}) > n$ 对每个异于 $m_{A}$ 的素理想 p 成立

## 解答

记 $d=\dim A$，$\Omega$ 为对偶化模，$D$ 为 Matlis 对偶。

**a)** 局部对偶给
$$
D(H_A^n(M))\simeq \operatorname{Ext}_A^{d-n}(M,\Omega)\otimes_A\widehat A .
$$
局部上同调是 Artin 模，Matlis 对偶保持有限长度并反映它。因完备化忠实平坦，右端有限长度等价于有限模 $E=\operatorname{Ext}_A^{d-n}(M,\Omega)$ 有限长度（例如若某 $\mathfrak m^r$ 杀掉完备后的模，也必杀掉 $E$）。后者等价于 $E_{\mathfrak p}=0$ 对每个 $\mathfrak p\ne\mathfrak m$。Ext 与局部化相容，而 $\Omega_{\mathfrak p}$ 是 $A_{\mathfrak p}$ 的对偶化模。再用局部对偶以及 Cohen–Macaulay 局部环的维数公式 $\dim A=\dim A_{\mathfrak p}+\dim(A/\mathfrak p)$，得到
$$
E_{\mathfrak p}=0
\quad\Longleftrightarrow\quad
H^{n-\dim(A/\mathfrak p)}_{A_{\mathfrak p}}(M_{\mathfrak p})=0,
$$
所需即此。次数为负的局部上同调取零。

**b)** 有限非零局部模的局部上同调，首次非零次数等于其深度（本节深度判据）。当 $i$ 遍历 $i\le n$，a) 等价于每个 $\mathfrak p\ne\mathfrak m$ 处该首次非零次数严格大于 $n-\dim(A/\mathfrak p)$。支撑外取深度 $+\infty$，同一不等式仍适用。

---
