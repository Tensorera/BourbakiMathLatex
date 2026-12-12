## 题面

设 E 是 R 上的一个完备赋范空间，F 是一个拓扑空间，J 是 R 的一个不退化为一点的区间；设 $(t, \xi) \mapsto A(t, \xi)$ 是一个由 $J \times F$ 到 $\mathcal{L}(E)$ 中的映射，使得当 $\xi$ 趋于 $\xi_{0}$ 时，$A(t, \xi)$ 在 J 上一致趋于 $A(t, \xi_{0})$ 。若 $C(t, t_{0}, \xi)$ 是线性方程 $d\mathbf{x}/dt = A(t, \xi)$ . x 的预解，证明：对每个紧区间 $K \subset J$ ，$C(t, t_{0}, \xi)$ 一致趋于 $C(t, t_{0}, \xi_{0})$ 于 $K \times K$ 上（当 $\xi$ 趋于 $\xi_{0}$ 时）。

## 解答

在紧区间 $K$ 上，记长度为 $L$，且对靠近 $\xi_0$ 的 $\xi$ 取 $M$ 一致控制 $\|A(\cdot,\xi)\|$ 与 $\|A(\cdot,\xi_0)\|$。积分方程与 Grönwall 给 $\|C_\xi(t,s)\|\le e^{M|t-s|}$。相减，或对 $v\mapsto C_\xi(t,v)C_{\xi_0}(v,s)$ 分段积分，得到
$$
C_\xi(t,s)-C_{\xi_0}(t,s)
=\int_s^t C_\xi(t,v)(A(v,\xi)-A(v,\xi_0))C_{\xi_0}(v,s)\,dv .
$$
无论 $s,t$ 的先后，范数均至多 $L e^{ML}\sup_{v\in K}\|A(v,\xi)-A(v,\xi_0)\|$。右侧趋零，且与 $s,t$ 的选择无关。

---
