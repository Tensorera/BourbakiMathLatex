## 题面

\* 设 $\Gamma$ 是商空间 $\mathbf{T}$（$\mathbf{R}$ 的商空间）的同胚群，它由恒等映射与 $\mathbf{T}$ 上由同胚 $x \to 1/2 + x$（$\mathbf{R}$ 到自身的同胚）诱导的同胚所组成。设 $\mathbf{S}$ 是等价关系“存在 $\sigma \in \Gamma$ 使 $y = \sigma(x)$”（$\mathbf{T}$ 上的）；$\mathbf{S}$ 既是开的又是闭的（习题 3）。试证 $\mathbf{T}$ 关于 $\mathbf{S}$ 没有连续截面，尽管 $\mathbf{T}$ 与 $\mathbf{T}/\mathbf{S}$ 都是紧的、连通的且局部连通的。设 $\mathbf{A}$ 是 $\mathbf{T}$ 中的一个集，即区间 $[0,1/2]$（$\mathbf{R}$ 中的）在其中的典范像。试证 $\mathbf{A}$ 在 $\mathbf{T}$ 中是局部闭的，但商空间 $\mathbf{A}/\mathbf{S}_{\mathbf{A}}$ 不与 $\mathbf{A}$ 在 $\mathbf{T}/\mathbf{S}$ 中的典范像同胚。*

## 解答

识别 $T=\mathbb R/\mathbb Z$。商 $q:T\to T/S$ 是把相差 $[1/2]$ 的点识别，自然有 $T/S\simeq\mathbb R/(\tfrac12\mathbb Z)$；两空间都同胚于单位圆，故紧、连通且局部连通。若存在连续截面 $s$，则 $t\mapsto s(q(t))-t$ 是从连通空间 $T$ 到离散二点集 $\{[0],[1/2]\}$ 的连续映射，故常值。此时 $s(q(t))$ 随 $t$ 作固定平移，不能在两个不同的同纤维点取同值，矛盾。

按现有端点，$A$ 是紧闭的半圆弧，尤其局部闭。$q$ 限制到 $A$ 只识别两端点且满到 $T/S$，故诱导连续双射 $A/S_A\to T/S$。源紧、目标 Hausdorff，此双射是同胚。因此印本最后的不等结论在闭区间 $[0,1/2]$ 下不成立。若改用半开区间 $[0,1/2)$，弧仍局部闭，但限制是双射且无识别，故 $A/S_A$ 同胚于该非紧半开区间，而典范像仍是整个紧圆周，二者不同胚。

---
