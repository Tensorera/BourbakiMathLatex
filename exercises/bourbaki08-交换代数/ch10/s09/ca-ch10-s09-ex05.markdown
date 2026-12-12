## 题面

**第 5 题**

设 A 为具有对偶化模 $\Omega$ 的 Noether 局部环。设 T 为内射维数有限的有限生成 A-模。

**a)** 证明 $\mathrm{Ext}_{\mathrm{A}}^{i}(\Omega, \mathrm{T})$ 为零对 $i > 0$ 成立（利用 § 3 习题 7）。

**b)** 证明典范同态 $\Omega\otimes_{\Lambda}\mathrm{Hom}_{\mathbb{A}}(\Omega,\mathrm{T})\to\mathrm{T}$ 是双射（应用 a) 与 § 8 习题 10）。

**c)** 试利用 § 8 习题 8, b) 证明等式 dp $_{A}$ Hom $_{A}$ (Ω,T)) = dim(A) - prof(T) 与 prof(Hom $_{A}$ (Ω,T)) = prof(T)。由此推出，若 prof(T) = dim(A)，则 A-模 T 是若干同构于 Ω 的模的直和。

$d)$ 设 $c = \dim(A) - \operatorname{prof}(T)$。证明存在整数 $n_0, \ldots, n_c$ 以及一个正合序列

$$
0 \rightarrow \Omega^ {n _ {c}} \rightarrow \dots \rightarrow \Omega^ {n _ {0}} \rightarrow \mathrm{T} \rightarrow 0
$$

（对 c 作归纳，借助 b) 构造一个满同态 $\Omega^{n_{0}} \to T$）。

## 解答

记 $d=\dim A$，设 $T\ne0$；对零模的正合列可直接取全零。

**a)** $\operatorname{depth}_A\Omega=d$。§3 习题 7 给 $\sup\{i:\operatorname{Ext}_A^i(\Omega,T)\ne0\}=d-d=0$。

**b)** 在 §8 习题 10 中同时取 $M=P=\Omega$；使用 $\operatorname{Hom}_A(\Omega,\Omega)=A$ 以及 a) 和 $\operatorname{Ext}_A^{>0}(\Omega,\Omega)=0$。该习题的规范同构正是
$\Omega\otimes_A\operatorname{Hom}_A(\Omega,T)\longrightarrow T$，$w\otimes h\mapsto h(w)$。

**c)** 写 $H=\operatorname{Hom}_A(\Omega,T)$。§8 习题 8(b) 的 Hom 参数按其修正式取值。因为 $\operatorname{Ext}^p_A(k,\Omega)$ 只在 $p=d$ 时非零且该项为 $k$，得到
$$
\operatorname{Tor}_n^A(k,H)\simeq \operatorname{Ext}_A^{d-n}(k,T).
$$
$H$ 是有限模，极小自由分解在模 $\mathfrak m$ 后微分为零。因此其投射维数是左边的最高非零次数，即 $d-\operatorname{depth}T$。Auslander–Buchsbaum 公式给 $\operatorname{depth}H=\operatorname{depth}T$。若 $\operatorname{depth}T=d$，则 $H$ 自由，b) 给 $T\simeq\Omega^{\operatorname{rank}H}$。

**d)** 若 $c=0$，已由 c) 得出。取 $H$ 的有限生成元，由 b) 得到一个满射 $\Omega^{n_0}\to T$。其核 $T_1$ 为有限模且内射维数有限（用 Ext 长列）。若 $c>0$，深度引理给 $\operatorname{depth}T_1=\operatorname{depth}T+1$，包括边界情形 $\operatorname{depth}T+1=d$（这时先由深度引理得下界，再用维数上界；核不可能为零）。把归纳得到的 $T_1$ 的 $\Omega$-分解接到该满射上，得到所求列。

---
