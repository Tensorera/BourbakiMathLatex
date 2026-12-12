## 题面

设 X 为局部紧空间，H 为在 X 上连续（因而适当地）右作用的紧群。记 $\beta$ 为 H 上的归一化 Haar 测度，记 $\pi: X \to X/H$ 为典范映射。令 $\lambda$ 为 X/H 上的正测度，$\lambda^{\sharp}$ 为 X 上对应的测度。

**a)** 证明若 N 是 X/H 的 $\lambda$-可忽略子集，则 $\overline{\pi}^{1}(N)$ 是 $\lambda^{\sharp}$-可忽略的。（计算集合 $\overline{\pi}^{1}(U)$ 的测度，其中 U 是 X/H 中的开集。）

**b)** 设 $p$ 是一个有限数且 $\geqslant 1$，设 $f$ 是 $\mathcal{L}_{\mathrm{F}}^{p}(\mathrm{X},\lambda^{\sharp})$ 中的函数（F 为 Banach 空间，或 $\mathrm{F} = \overline{\mathbf{R}}$）。证明那些满足 $x \in \mathrm{X}$ 且映射 $\xi \mapsto f(x\xi)$ 关于 $\beta$ 在 $\mathrm{H}$ 上不可积的 x 所成的集合具有 $\overline{\pi}^{1}(\mathrm{N})$ 的形式，其中 $\mathrm{N}$ 是 $\lambda$-可忽略的。此外，若 $f^b$ 是 $\mathrm{X / H}$ 上的函数，在几乎处处（相对于 $\lambda$）定义，并满足 $f^b (\pi (x)) = \int_{\mathrm{H}} f(x\xi) d\beta (\xi)$，则 $f^b$ 属于 $\mathcal{L}_{\mathrm{F}}^{p}(\mathrm{X / H},\lambda)$，且 $\mathrm{N}_p(f^b)\leqslant \mathrm{N}_p(f)$。

**c)** 反之，若 $g \in \mathcal{L}_{\mathrm{F}}^{p}(\mathrm{X / H}, \lambda)$，则函数 $g \circ \pi$ 属于 $\mathcal{L}_{\mathrm{F}}^{p}(\mathrm{X}, \lambda^{\sharp})$。若 $p, q$ 是共轭指数，$\mathrm{F}'$ 是 $\mathrm{F}$ 的对偶，$f \in \mathcal{L}_{\mathrm{F}}^{p}(\mathrm{X}, \lambda^{\sharp})$ 且 $g \in \mathcal{L}_{\mathrm{F}'}^{q}(\mathrm{X / H}, \lambda)$，则

$$
\int_ {\mathrm{X}} \left\langle f (x), g (\pi (x)) \right\rangle d \lambda^ {\sharp} (x) = \int_ {\mathrm{X/H}} \left\langle f ^ {\flat} (z), g (z) \right\rangle d \lambda (z).
$$

## 解答

**(a)** 紧群作用的商映射 $\pi$ 真。对 $u\in C_c(X/H)$，$u\circ\pi$ 紧支，而其轨道平均等于 $u$（$\beta(H)=1$）。故 $\pi_*\lambda^\sharp=\lambda$。特别地对任意开 $U\subset X/H$，
\[
\lambda^\sharp(\pi^{-1}U)=\lambda(U).
\]
此式由对应 Radon 测度的相等，也可由开集的紧内逼近得到。若 $N$ 为 $\lambda$-零测，取含它且测度任意小的开集，取逆像即知 $\pi^{-1}N$ 是 $\lambda^\sharp$-零测。

**(b)** 用本节命题 5 的可积函数轨道公式。对 Banach 值 $f$，函数 $u=\|f\|^{p-1}f$（在零取零）为 $L^1$，因其范数是 $\|f\|^p$。径向变换 $v\mapsto\|v\|^{p-1}v$ 是连续双射且逆连续。对扩充实值函数用同样的带符号幂变换，保持两端的意义。故对 $\lambda$-几乎每条轨道，$u(x\xi)$ 可积，推出 $f(x\xi)$ 可测且 $\int_H\|f(x\xi)\|^p\,d\beta<\infty$，再由 $\beta$ 为概率得 $f(x\xi)$ 可积。某一轨道的可积性与代表无关（代表变更只使 $\xi$ 左移），所以实际坏点集是一个商空间零测集的逆像。

取截断 $f_m=f1_{\{\|f\|>1/m\}}$，它是 $L^1$，因在该集合上 $\|f\|\le m^{p-1}\|f\|^p$。由命题 5，每个 $f_m^b$ 可测。在上述好轨道上用控制收敛，$f_m^b\to f^b$，故 $f^b$ 可测。由 Jensen 及对 $\|f\|^p$ 的轨道公式，
\[
\int_{X/H}\|f^b\|^p\,d\lambda
\le\int_{X/H}(\|f\|^p)^b\,d\lambda
=\int_X\|f\|^p\,d\lambda^\sharp.
\]
因此有题给收缩估计。

**(c)** 由 (a) 的推前关系，拉回保可测性及 $L^p$ 范数（$p=\infty$ 时也保本质上界）；Banach 值可用简单函数逼近验证，零测异常集用 (a) 搬运。故 $g\circ\pi$ 有所求性质。令 $v(x)=\langle f(x),g(\pi(x))\rangle$，由 Hölder 可积。在一条好轨道上，$g(\pi(x\xi))=g(\pi(x))$ 不随 $\xi$ 变化，所以
\[
v^b(z)=\langle f^b(z),g(z)\rangle .
\]
对标量 $v$ 施用命题 5 的积分公式即得结果。对偶配对这一部分用 Banach 空间及其连续对偶。

---
