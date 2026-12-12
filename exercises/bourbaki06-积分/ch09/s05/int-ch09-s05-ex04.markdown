## 题面

设 $\mathbf{T}$ 是一个完全正则空间，$t$ 是 $\mathbf{T}$ 的一个点，$\mathfrak{U}$ 是 $\mathbf{T}$ 的一族 Borel 子集，它生成 $t$ 的邻域滤子。设 $\mathbf{I}$ 是带有一个滤子 $\mathfrak{F}$ 的集合，$(\mu_i)_{i \in \mathbb{I}}$ 是 $\mathbf{T}$ 上一族总质量为 1 的有界正测度。为使 $\lim_{i, \mathfrak{F}} \mu_i = \varepsilon_t$，必要且充分的是 $\lim_{i, \mathfrak{F}} \mu_i(\mathrm{U}) = 1$（对每个 $\mathrm{U} \in \mathfrak{U}$）。

## 解答

必要性：每个 $U\in\mathfrak U$ 都是 $t$ 的邻域，故含一个开邻域 $V$。由开集的 Portmanteau 下界，$\liminf_{i,\mathfrak F}\mu_i(U)\ge\liminf_{i,\mathfrak F}\mu_i(V)\ge\delta_t(V)=1$，且各测度均为概率。

充分性：由有限并的次可加性，有限多个 $U$ 的交集的质量也沿滤子趋于 1。每个 $t$ 的邻域都包含某一此类有限交。给定 $f\in\mathcal C^b(T)$ 及 $\varepsilon>0$，取 $t$ 邻域 $V$ 使 $|f(s)-f(t)|<\varepsilon$ 在 $V$ 成立。其 $\mu_i$ 质量趋于 1，故
\[
|\mu_i(f)-f(t)|\le\varepsilon+2\|f\|_\infty\mu_i(T\setminus V)
\]
沿滤子的上极限至多 $\varepsilon$。让 $\varepsilon\to0$ 即得紧收敛。

---
