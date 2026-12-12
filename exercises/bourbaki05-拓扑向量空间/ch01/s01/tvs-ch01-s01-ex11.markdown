## 题面

在非离散拓扑除环 K 上的拓扑向量空间 E 中，存在 0 的闭邻域的一个基本系 B，满足条件 (EV $_{II}$) 与 (EV $_{III}$) 以及下面两个：

$(\mathrm{EV}_{\mathrm{Ia}})$ 对每个 $\mathbf{V} \in \mathfrak{B}$，存在 $\mathbf{W} \in \mathfrak{B}$ 以及 0 的一个邻域 $\mathbf{U}$（$\mathbf{K}$ 中的邻域），使得 $\mathrm{UW} \subset \mathrm{V}$。$(\mathrm{EV}_{\mathrm{Ib}})$ 对每个 $x \in \mathbf{E}$ 及每个 $\mathbf{V} \in \mathfrak{B}$，存在 $\lambda \neq 0$（$\mathbf{K}$ 中的元素），使得 $\lambda x \in \mathbf{V}$。反之，设 $\mathbf{E}$ 是 $\mathbf{K}$ 上的一个向量空间，并设 $\mathfrak{B}$ 是 $\mathbf{E}$ 上满足条件 $(\mathrm{EV}_{\mathrm{Ia}}), (\mathrm{EV}_{\mathrm{Ib}}), (\mathrm{EV}_{\mathrm{II}})$ 与 $(\mathrm{EV}_{\mathrm{III}})$ 的一个滤子基。证明 $\mathbf{E}$ 上存在（且仅存在一个）与 $\mathbf{E}$ 的向量空间结构相容的拓扑，使 $\mathfrak{B}$ 是它的 0 的基本邻域系。

## 解答

必要性取所有闭零邻域为基。原点联合连续给 (Ia)，固定 $x$ 的标量轨道连续给 (Ib)，其中用到 $K$ 非离散。反之，先证明基中每个集合含 $0$，对 (Ib) 取 $x=0$ 即得。取 $V$ 后依 (II) 对标量 $-1$ 缩小，再与 $V$ 相交，便有 $W$ 满足 $-W\subset V$。结合 (III) 可按平移构造唯一加法群拓扑。(II) 和 (Ia) 分别给固定标量的连续性与原点联合连续。给固定 $x$ 和 $V$，取 $U,W$ 如 (Ia)，再由 (Ib) 取 $\lambda_0\ne0$ 使 $\lambda_0x\in W$；于是对 $\lambda\in U\lambda_0$ 有 $\lambda x\in V$。三种连续性相加即得标量乘法在任意点连续。

---
