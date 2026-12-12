## 题面

设 $G, G'$ 为两个局部紧群，$V$（分别为 $V'$）为 $G$（分别为 $G'$）的单位元的一个开邻域，$\varphi$ 为 $G'$ 到 $G$ 的局部同构，定义在 $V'$ 上，且 $\varphi(V') = V$。证明 $\Delta_G \circ \varphi$ 是 $\Delta_{G'}$ 在 $V'$ 上的限制。

## 解答

取 $G'$ 的左 Haar 测度 $\mu'$。由本节第 7 小节命题 9 的推论，$V'$ 上限制经 $\varphi$ 搬运恰为 $G$ 的某左 Haar 测度 $\mu$ 在 $V$ 上的限制。

固定 $s'\in V'$，选单位元的紧邻域 $C'\subset V'$ 充分小，使 $C's'\subset V'$。对 $C=\varphi(C')$、$s=\varphi(s')$，局部同构给 $\varphi(C's')=Cs$。因此
\[
\Delta_{G'}(s')=\frac{\mu'(C's')}{\mu'(C')}
=\frac{\mu(Cs)}{\mu(C)}
=\Delta_G(s).
\]
这里分母严格正，因为 $C'$ 与 $C$ 均为单位元的邻域。任意 $s'\in V'$ 均适用。

---
