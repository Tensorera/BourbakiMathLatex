## 题面

设 $\mathbf{T}$ 是一个集合。记 $\mathcal{B}_{+}(\mathbf{T})$ 为 $\mathbf{T}$ 上有界正实函数的集合，记 $p_0$ 为从 $\mathcal{B}_{+}(\mathbf{T})$ 到  的区间 $[0, +\infty]$ 的映射，它满足第 1号定义 1 的条件 a) 至 d)。对于每个函数 $\overline{\mathbf{R}}$$a)$$d)$$f \in \mathcal{F}_{+}(\mathbf{T})$，记 $p(f)$ 为数集 $p_0(f_0)$ 的上确界，其中 $f_0$ 遍历所有满足 $\leqslant f$ 的有界函数。证明 p 是 $p$$\mathbf{T}$ 上的负荷。将 $\mathcal{B}_{+}(\mathbf{T})$ 换成 $\mathbf{T}$ 上（有限）正实函数的集合后，问题同样成立。

## 解答

令 $f\wedge n$ 表示逐点截在 $n$。有
$$
p(f)=\sup_{n\ge1}p_0(f\wedge n).
$$
对有界函数域，这是因为每个有界下界被某个截断支配；对全体有限函数域，每个有限下界 $h$ 可由 $h\wedge n\uparrow h$ 及 $p_0$ 的递增连续性处理，故同式成立。

单调性直接由定义给出。正数倍缩放一切允许的下界给出正齐次性，零倍情形由 $p_0(0)=0$。由 $(f+g)\wedge n\le(f\wedge n)+(g\wedge n)$ 求负荷及上确界，得到次可加性。若 $f_k\uparrow f$，对固定 $n$，有 $f_k\wedge n\uparrow f\wedge n$，故
$$
p(f)=\sup_n\sup_k p_0(f_k\wedge n)=\sup_k\sup_n p_0(f_k\wedge n)=\sup_k p(f_k).
$$
所以两种定义域下所得 $p$ 都是负荷。

---
