## 题面

**第 7 题**

设 $k$ 是域，$P$ 是其素子域，$K$ 是 $k$ 的一个扩张。则下列条件等价：

**a)** k 到 K-模 M 中的每个导子都唯一地扩张为 K 到 M 中的导子。

**b)** 我们有 $\Omega_{\mathbf{P}}(\mathbf{K}) = \Omega_{\mathbf{P}}(k)\otimes_k\mathbf{K}$。

**c)** 域 K 在 k 上可分，且 $\Omega_{k}(\mathbf{K}) = 0$。

若 $k$ 的特征为 0，则这些条件还等价于条件：

**d)** 域 K 是 k 的代数扩张。

若 $k$ 的特征 $p\ne0$，则它们还等价于条件：

**e)** $\mathbf{K} = k\otimes_{k^p}\mathbf{K}^p.$

**f)** k 的每个 p-基也是 K 的 p-基。

## 解答

**a)–b)** 每个导子都杀死素域 $P$，所以导子延拓问题对所有 $K$-模是自然映射 $\Omega_P(k)\otimes_k K\to\Omega_P(K)$ 的对偶问题。由微分的泛性质（或 Yoneda 引理），所有限制映射为双射，当且仅当这个自然映射为同构。

**b)–c)** 总有余切正合列
$$
\Omega_P(k)\otimes_k K\longrightarrow\Omega_P(K)\longrightarrow\Omega_k(K)\longrightarrow0.
$$
特征零时两个绝对微分空间皆有由超越基给出的基，且 $k$ 的超越基可延充为 $K$ 的超越基，所以首箭头单射。特征 $p$ 时，取 $k$ 的 $p$-基 $S$，则 $(ds)_{s\in S}$ 是 $\Omega_P(k)$ 的基。其在 $\Omega_P(K)$ 中线性无关等价于 $S$ 在 $K$ 中仍 $p$-独立，亦即 $K^p$ 与 $k$ 在 $k^p$ 上线性无交。这正是 $K/k$ 可分。因而 c) 即首箭头为同构。

**d)** 特征零时 $\Omega_k(K)$ 由超越基的微分自由生成，故为零当且仅当 $K/k$ 代数。

**e)–f)** 特征 $p$ 时，给定 $k$ 的 $p$-基 $S$，b) 正好表明 $(ds)_{s\in S}$ 是 $\Omega_P(K)$ 的基，亦即 $S$ 是 $K$ 的 $p$-基。$k$ 的 $p$-基单项式在 $k^p$ 上构成 $k$ 的基，故自然乘法映射 $k\otimes_{k^p} K^p\to K$ 为同构，当且仅当同一组单项式也在 $K^p$ 上构成 $K$ 的基。这样便得到 e) 及 f)，并且判据不依赖所选 $p$-基。

---
