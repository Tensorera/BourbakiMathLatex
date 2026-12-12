## 题面

设 $\mathbf{m}$ 是 $\mathrm{T}$ 上的向量测度，取值于 $\mathrm{F}$。试证：对每个数值函数 $f$（关于 $\mathbf{m}$ 本质可积的），在下列两种情形的每一种中都有 $\int f dm \in \mathrm{F}''$：$a)$ $\mathrm{F}$ 是可分辨的（TVS，IV，§2，习题 4）；$b)$ $\mathrm{F}$ 是 Fréchet 空间且 $\mathrm{T}$ 无穷远处可数。（在两种情形中，都把 $\mathrm{F}$ 嵌入 $\mathrm{F}''$ 并应用命题 3 的推论 1 的方法；在情形 $b$ ，用 TVS，IV，§3，第 3 号命题 3 的推论。）

## 解答

将 $F$ 嵌入强双对偶 $F''=(F'_b)'$。固定紧集 $K$，对有界且支集在 $K$ 的 $h\in\mathcal L(m)$，取 $\chi\in\mathcal K(T)$ 在 $K$ 上等于 $1$，且 $0\le\chi\le1$。标量总变差公式给出
$$
|\langle\textstyle\int h\,dm,z'\rangle|
\le \|h\|_\infty\int\chi\,d|z'\circ m|
=\|h\|_\infty\sup_{|g|\le\chi,\ g\in\mathcal K(T)}|\langle m(g),z'\rangle|.
$$
右边由 $F$ 的有界集决定，故 $\int h\,dm\in F''$。

**a)** 可分辨的条件使 $F'_b$ 是一列 Banach 空间的局部凸归纳极限（§1 附录引理）。对 $f$ 作紧集和幅度的双截断，得到 $h_{K,n}$；这些积分在 $F''$，并对每个 $z'$ 一致受 $\int |f|\,d|z'\circ m|$ 控制。其逐点极限是所求积分。限制到每个 Banach 阶段，一致有界原理给出极限泛函的连续性，故在归纳极限上也连续。

**b)** 以可数递增紧覆盖及同步幅度截断替代上述网。所得连续线性泛函列在 $F'_b$ 上逐点收敛。TVS IV §3 命题 2 的推论说明在可度量局部凸空间的强对偶上，这种序列的逐点极限仍连续，故积分属于 $F''$。

---
