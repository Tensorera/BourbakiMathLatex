## 题面

设 H 是一个 Hilbert 空间。称 G 在 H 中的连续表示 U 是酉的，如果自同态 $U(s)$ 对所有 $s \in G$ 都是酉的。对每个 $\mu \in \mathcal{M}(G)$ ，设 $\mu^{*}$ 为 $\check{\mu}$ 的共轭测度。证明：若 $\mu \in \mathcal{M}^{1}(G)$ ，则 $U(\mu^{*}) = U(\mu)^{*}$ 。

## 解答

取内积对第一个变量线性。由酉性，$\|U(s)\|=1$ 且 $U(s)^*=U(s^{-1})$，故积分定义有界算子且
$$
\langle U(\mu)x,y\rangle
=\int\langle U(s)x,y\rangle\,d\mu(s)
=\overline{\int\langle U(s^{-1})y,x\rangle\,d\bar\mu(s)}
=\langle x,U(\mu^*)y\rangle .
$$
这里反演推前与共轭交换，最后一式正是伴随定义。

---
