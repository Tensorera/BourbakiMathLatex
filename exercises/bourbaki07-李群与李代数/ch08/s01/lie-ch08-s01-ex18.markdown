## 题面

**第 18 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

记 $\mathfrak{s}$ 为李代数 $\mathfrak{sl}(2,k)$。

假设 $k = \mathbf{R}, \mathbf{C}$，或者 k 是一个关于离散赋值完备且剩余域特征为 $p \neq 0$ 的域（例如 $p$-进域 $\mathbf{Q}_p$ 的有限扩域）。

**a)** 设 $\mathfrak{n}$ 是一个幂零李代数，N 是通过赋予 $\mathfrak{n}$ Hausdorff 作用律得到的李群（第 III 章，§9，第 5 节），且 $\rho : \mathfrak{n} \to \mathfrak{gl}(\mathrm{E})$ 是 $\mathfrak{n}$ 在有限维向量空间 E 上的线性表示。假设 $\rho(x)$ 对所有 $x \in \mathfrak{n}$ 都是幂零的，并置 $\pi(x) = \exp(\rho(x))$。证明 $\pi$ 是唯一的李群同态 $\varphi : \mathrm{N} \to \mathbf{GL}(\mathrm{E})$，使得 $\mathrm{L}(\varphi) = \rho$。

（当 k = R 或 C 时，利用 N 连通这一事实。当 k 是超度量的时，证明 $\varphi(x)$（$x \in N$）的特征值等于 1；为此，先证明：如果 $k'$ 是 k 的有限扩域，且 $(\lambda_{1}, \ldots, \lambda_{n}, \ldots)$ 是 $k'$ 中元素的序列，满足对所有 n 有 $\lambda_{n} = \lambda_{n+1}^{p}$，且 $\lambda_{1} = 1$，则对所有 n 有 $\lambda_{n} = 1$。）

**b)** 设 $\rho : \mathfrak{s} \to \mathfrak{gl}(\mathrm{E})$ 是 $\mathfrak{s}$ 的有限维线性表示，并设 $\pi$ 是从 $\mathbf{SL}(2, k)$ 到 $\mathbf{GL}(\mathrm{E})$ 的与 $\rho$ 相容的同态（第 4 节）。证明 $\pi$ 是唯一的李群同态 $\varphi : \mathbf{SL}(2, k) \to \mathbf{GL}(\mathrm{E})$，使得 $\mathrm{L}(\varphi) = \rho$。（利用 $a$ ) 证明 $\pi$ 与 $\rho$ 在 $\exp(n)$ 上一致，其中 $n$ 是 $\mathfrak{s}$ 中的幂零元，并注意到 $\mathbf{SL}(2, k)$ 由 $\exp(n)$ 生成。）

## 解答

**a)** Engel 定理将 $\rho(\mathfrak n)$ 同时化为严格上三角；对这些矩阵，指数与 BCH 恒等式为有限多项式。因此 $\pi(x)=\exp(\rho(x))$ 是李群同态，微分为 $\rho$。任一同微分的解析同态在单位邻域与 $\pi$ 一致，可用局部指数函子或一参数解析方程。$k=\mathbf R,\mathbf C$ 时底空间连通，单位邻域生成全群，即得唯一。

超度量情形先证题提示的根系事实。在有限扩域中，若 $\zeta$ 为本原 $p^m$ 次单位根，则其剩余为 $1$。诸本原根 $\zeta^a$（$p\nmid a$）的 $v(\zeta^a-1)$ 均等于 $v(\zeta-1)$，因为几何和的剩余为 $a\ne0$。由分圆多项式在 $1$ 的值 $p$，得
$$
v(\zeta-1)=\frac{v(p)}{p^{m-1}(p-1)}.
$$
值群离散，故同一有限扩域内此类单位根的阶有界。相容序列若从 $1$ 出发而出现非平凡值，往后的阶每次乘 $p$，矛盾。

现固定 $x$，取 $m$ 使 $p^m x$ 在局部一致邻域内，故 $\varphi(p^m x)=\exp(p^m\rho(x))$ 为幺幂矩阵。同一直线上的 BCH 是加法，所有 $\varphi(p^{m-j}x)$ 两两交换，且相邻是 $p$ 次幂关系。这族矩阵可同时三角化于一个有限扩域：它们生成的交换矩阵代数有限维，取有限生成矩阵后在代数闭包找共同旗，所用有限多坐标落在某有限扩域。各对角序列由 $1$ 开始并满足上述根关系，故所有这些矩阵幺幂。特别 $\varphi(x)$ 幺幂，可取有限多项式对数。由幂等关系，
$$
p^m\log\varphi(x)=\log\varphi(p^mx)=p^m\rho(x).
$$
特征零允许消去 $p^m$，得 $\varphi(x)=\pi(x)$。

**b)** 对每个根幂零元 $n$，有限维 $\mathfrak s$ 表示使 $\rho(n)$ 幂零（分解为 $V(m)$ 即可）。限制到 $\exp(kn)$，由 a) 两个李群同态必相同。尤其在上下两族初等幺幂矩阵上相同，它们生成 $\mathbf{SL}_2(k)$，故全局一样。

---
