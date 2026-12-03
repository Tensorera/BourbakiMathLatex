## 题面

**(3)** 设 $X$ 是拓扑空间，且 $x$ 是 $X$ 的一个点。

设 G 是一个群，且 $\varphi\colon\pi_{1}(\mathrm{X},x)\to\mathrm{G}$ 是群同态。设 $(\mathrm{U}_{n})_{n\in\mathbf{N}}$ 是 X 的子空间的递减序列，其交集归结为点 $x$。对所有 $n$，令 $\mathrm{G}_{n}$ 为 G 中这样的元素所成的集合：它们是在 $\varphi$ 下某个包含于 $\mathrm{U}_{n}$ 中的圈的道路类的像。

**a)** 若 G 可数，则序列 $(\mathrm{G}_{n})$ 稳定。（归结为对所有 n 都有 $(\mathrm{G}_{n}:\mathrm{G}_{n+1})\geqslant n+1$ 的情形，并取 G 的一个枚举 $(\gamma_{n})_{n}$；递归构造元素 $\lambda_{n}\in G_{n}$，使得记 $w_{n}=\lambda_{1}\ldots\lambda_{n}$ 时，有 $\gamma_{i}\notin w_{n}G_{n+1}$，其中 $1\leqslant i\leqslant n$。然后证明交集 $\bigcap_{i}w_{i}G_{i+1}$ 非空。）

**b)** 假设 G 是阿贝尔群，且其单位元是 G 中唯一的无限可除元素。则 $\bigcap_{n} G_{n}$ 归结为单位元。（设 a 是交集中的一个元素；对每个 n，取 $\gamma_{n} \in \pi_{1}(U_{n}, x)$，使其在 $\varphi$ 下的像等于 a。递归构造道路类 $\lambda_{n} \in \pi_{1}(U_{n}, x)$，使得 $\lambda_{n} = \gamma_{n}\lambda_{n+1}^{d}$，其中 d 是一个固定的整数且 $\geqslant 2$。证明 $b = (d - 1)\varphi(\lambda_{1}) + a$ 是无限可除的。由此推出 a = 0。）

**c)** 更一般地，若 G 是阿贝尔群，且 G 的每个无限可除元素都是挠元素，则 $G_{n}$ 的交集由挠元素组成。

(3) 本练习及下一练习的结果取自 J. W. CANNON 与 G. R. CONNER 的文章《关于一维空间的基本群》，载于《拓扑学及其应用》153 (2006)，第 2648–2672 页。

## 解答

---
