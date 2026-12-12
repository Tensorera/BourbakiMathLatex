## 题面

再次使用第 IV 章第 1 节习题 5 的记号。回忆 $\mu = \sum_{k=-\infty}^{\infty} \sum_{n=1}^{\infty} n^{-3} \varepsilon_{(1/n,k/n^2)}$，且 $\mu^{*}(D) = +\infty$。证明 $\mu^{\bullet}(D) = 0$；由此推出 $\mu$ 不是可控的，尽管它是具有两两不交紧支集的测度级数之和。证明存在将 X 划分为 Borel 子集  的划分 $(X_n)_{n \in \mathbb{N}}$，使得对于每个 $X$，$X_n$$\mu^{\bullet}(X_n)$ 都有限。$n \in \mathbb{N}$

## 解答

在第四章 §1 习题 5 的拓扑中 $D$ 闭且离散，所以对每个紧集 $K\subset X$，$K\cap D$ 是有限集。其各点质量皆为零，于是 $\mu_K^\bullet(K\cap D)=0$。对紧集取上确界，得 $\mu^\bullet(D)=0$。但已知 $\mu^*(D)=+\infty$。若 $\mu$ 可控，则 $D$ 也可控，依命题 14 应有 $\mu^*(D)=\mu^\bullet(D)$，矛盾。

每个原子测度的支集是一个孤立点，因而这些支集两两不交且紧。所需 Borel 分割取 $X_0=D$，其余各项是枚举 $X\setminus D$ 得到的单点集；$X_0$ 的本性测度为零，单点的为其有限点质量。

---
