## 题面

设 M 是一个 A-模。我们称 M 的内射维数（记为 $\mathrm{di}_{\mathbf{A}}(\mathbf{M})$ ）为 M 的内射分解的长度在 $\overline{\mathbf{Z}}$ 中的下确界。

如果 n 是一个整数 $\geqslant$ 0，证明以下条件是等价的：

$\alpha)\mathrm{di}_{\mathbf{A}}(\mathbf{M})\leqslant n;$

β) $\operatorname{Ext}_{\mathbf{A}}^{r}(\mathbf{N},\mathbf{M}) = 0$ 对每个 A-模 N 及每个整数 $r > n$ ；

$\gamma)\ \mathrm{Ext}_{\mathbf{A}}^{n+1}(\mathbf{N},\mathbf{M}) = 0$ 对于每个 A-模 $\mathbf{N}$ ；

δ) $\operatorname{Ext}_{\mathbf{A}}^{n+1}(\mathbf{N},\mathbf{M})=0$ 对于每个循环 A-模 N；

ε) 对于每个正合列 0 → M → I⁰ → $\cdots$ → Iⁿ⁻¹ → N → 0，其中诸 Iᵏ 都是内射的，N 是内射的。

## 解答

由内射分解计算 Ext，$\alpha\Rightarrow\beta\Rightarrow\gamma\Rightarrow\delta$。对 $\varepsilon$ 中任意一列，沿短正合列作维数平移，得到
$$
\operatorname{Ext}_A^{n+1}(X,M)\simeq\operatorname{Ext}_A^1(X,N).
$$
当 $n=0$ 时取 $N=M$。若 $\delta$ 成立，令 $X=A/L$，其中 $L$ 是任意左理想。右端为零，意味着 $L\to N$ 的每个映射延拓到 $A$。Baer 判据给出 $N$ 内射，即 $\varepsilon$。如果 $\varepsilon$ 成立，从任一内射分解截下前 $n$ 步即得 $\alpha$。

---
