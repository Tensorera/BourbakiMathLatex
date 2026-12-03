## 题面

设 A 是一个配备了反自同构 J 的环，E 是一个左 A-模，G 是一个 (A, A)-双模，$\Phi$ 是 $\mathrm{E} \times \mathrm{E}$ 到 G 中的一个（关于 J 的右）半双线性映射。证明恒等式（其中 $\mathrm{Q}(x) = \Phi(x, x)$ ）：

$$
\begin{array}{r l} & {2 \Phi (x, y) (\mu^ {\mathrm{J}} \lambda^ {\mathrm{J}} - \lambda^ {\mathrm{J}} \mu^ {\mathrm{J}}) = \mathrm{Q} (x - \mu \lambda y) - \mathrm{Q} (x + \mu \lambda y) + \mu \mathrm{Q} (x + \lambda y)} \\ & {- \mu \mathrm{Q} (x - \lambda y) + \mathrm{Q} (x + \mu y) \lambda^ {\mathrm{J}} - \mathrm{Q} (x - \mu y) \lambda^ {\mathrm{J}} + \mu \mathrm{Q} (x - y) \lambda^ {\mathrm{J}} - \mu \mathrm{Q} (x + y) \lambda^ {\mathrm{J}}.} \end{array}
$$

## 解答

记 $U=\Phi(x,y)$、$V=\Phi(y,x)$，$D(a)=Q(x+ay)-Q(x-ay)$。由右半双线性，
$$
D(a)=2(Ua^J+aV).
$$
题式右边等于 $-D(\mu\lambda)+\mu D(\lambda)+D(\mu)\lambda^J-\mu D(1)\lambda^J$。代入后，所有含 $V$ 的项互相抵消，含 $\mu U\lambda^J$ 的两项也抵消，余下
$$
2U\bigl(\mu^J\lambda^J-(\mu\lambda)^J\bigr)
=2\Phi(x,y)(\mu^J\lambda^J-\lambda^J\mu^J),
$$
恰为左边。

---
