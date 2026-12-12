## 题面

设 $\mathbf{G}$ 为局部紧群，$\mathbf{H}$ 为 $\mathbf{G}$ 的闭子群，$U$ 为 $\mathbf{H}$ 在一个局部凸空间 $\mathbf{E}$ 中的连续线性表示。设 $\mathbf{K}$ 为 $\mathbf{G}$ 的一个紧子集。设 $\mathcal{H}^U(\mathbf{K})$ 为 $\mathbf{G}$ 上取值于 $\mathbf{E}$ 、支集包含在 $\mathrm{KH}$ 中且满足 $f(xh) = U(h)^{-1}f(x)$ （ $x \in \mathbf{G}, h \in \mathbf{H}$ ）的连续函数所成的空间。设 $\mathcal{H}^U$ 为诸 $\mathcal{H}^U(\mathbf{K})$ 的并，赋以在 $\mathbf{K}$ 中一致收敛的诸拓扑（每个空间 $\mathcal{H}^U(\mathbf{K})$ 上的）的归纳极限拓扑。对 $f \in \mathcal{H}^U$ 与 $s \in \mathbf{G}$ ，用下式定义 $V(s)f \in \mathcal{H}^U$ ：

$$
(V (s) f) (t) = f \left(s ^ {- 1} t\right).
$$

证明 $V$ 是 $\mathbf{G}$ 在 $\mathcal{K}^U$ 中的一个连续线性表示。

## 解答

若 $f\in\mathcal H^U(K)$，则 $V(s)f$ 满足同一协变条件且支集包含于 $sKH$。恒等式 $V(s)V(t)=V(st)$ 直接由左平移得到。

固定含单位元的紧集 $L$。对 $s\in L$，$V(s)$ 把 $\mathcal H^U(K)$ 映至 $\mathcal H^U(LK)$。若 $u=s^{-1}z\in KH$，其中 $z\in LK$，则存在 $k\in K$ 及 $h\in H$ 使 $u=kh$，且 $h$ 落在紧集 $H\cap K^{-1}L^{-1}LK$；否则 $f(u)=0$。由 $U$ 的连续性，$U(h)^{-1}$ 在这个紧参数集上等度连续。因此 $\sup_{s\in L,z\in LK}p((V(s)f)(z))$ 可由某个连续半范数 $q$ 的 $\sup_{k\in K}q(f(k))$ 控制。对归纳极限的任一连续半范数 $P$，这表明 $f\mapsto\sup_{s\in L}P(V(s)f)$ 在每步连续，因而在归纳极限连续。又对固定 $f$，$s\mapsto f(s^{-1}\cdot)$ 在 $LK$ 上一致连续地依赖靠近单位元的 $s$，由紧性及 $f$ 的连续性可知。取 $L$ 为紧邻域，局部等度连续性和轨道连续性合起来得到联合连续性。

---
