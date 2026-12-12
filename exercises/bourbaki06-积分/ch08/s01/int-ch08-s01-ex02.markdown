## 题面

设 G 为局部紧群，$\Gamma$ 为对 G 添加一个无穷远点 $\omega$ 后得到的紧空间。把 G 的合成律扩充到 $\Gamma$ ，办法是规定 $x\omega = \omega x = \omega$ （对每个 $x \in \Gamma$ ）。对每个测度 $\mu$ （$\Gamma$ 上的），一方面对应 G 上的一个有界测度 $\mu_{1}$ ，另一方面对应一个复数 $\mu(\{\omega\})$ 。证明：若用 $*(\text{resp.}\widehat{*})$ 表示由 G（相应地 $\Gamma$ ）中的乘法所定义的卷积，则 $(\mu\widehat{*}\nu)_{1} = \mu_{1}*\nu_{1}$ ，并且

$$
(\mu \widehat {*} \nu) (\omega) = \mu (\omega) \nu_ {1} (G) + \nu (\omega) \mu_ {1} (G) + \mu (\omega) \nu (\omega)
$$

对任意两个测度 $\mu$ 与 $\nu$ （$\Gamma$ 上的）成立。

## 解答

扩充乘法 $m$ 在 $G\times G$ 上连续，在其外恒等于 $\omega$，故为 Borel 映射。$\Gamma$ 上的测度皆有限。将测度写为 $\mu=\mu_1+\mu(\{\omega\})\delta_\omega$ 和 $\nu=\nu_1+\nu(\{\omega\})\delta_\omega$，其中有限测度 $\mu_1,\nu_1$ 以零延至补集。乘积测度在 $G\times G$ 上推前为 $\mu_1*\nu_1$，像包含于 $G$。另外三个乘积项各被推前为位于 $\omega$ 的点质量，系数分别为 $\mu(\{\omega\})\nu_1(G)$、$\mu_1(G)\nu(\{\omega\})$ 和 $\mu(\{\omega\})\nu(\{\omega\})$。这些有限测度在紧化上仍为 Radon 测度，直接相加即得两式。

---
