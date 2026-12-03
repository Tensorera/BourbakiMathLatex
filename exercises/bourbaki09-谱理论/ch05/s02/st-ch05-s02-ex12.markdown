## 题面

在本节习题中，除非另有说明，G 表示赋有左哈尔测度的局部紧拓扑群，该测度记为 $\mu$。

令 G 为实李群，令 $\varrho$ 为 G 在希尔伯特空间 E 中的酉表示。若元素 $x \in \mathrm{E}$ 为 $\mathrm{C}^{\infty}$ 类，亦即从 G 到 E 的映射 $g \mapsto \varrho(g)x$ 为 $\mathrm{C}^{\infty}$ 类，则称其为类向量。a) 令 $\pi$ 为 G 在 F 中的酉表示，且 $u: \mathrm{E} \to \mathrm{F}$ 为 G-态射。对于每个 $x \in \mathrm{E}$ 的 $\mathrm{C}^{\infty}$ 类向量，向量 $u(x)$ 在 F 中也是 $\mathrm{C}^{\infty}$ 类的。

记 $\mathrm{C}^{\infty}(\varrho)$ 为 E 中 $C^{\infty}$ 类向量的空间。由问题 a)，每个从 $\varrho$ 到 $\pi$ 的 G-态射通过取子空间定义了从 $\mathrm{C}^{\infty}(\varrho)$ 到 $\mathrm{C}^{\infty}(\pi)$ 的线性映射。

**b)** 空间 $\mathrm{C}^{\infty}(\varrho)$ 在 E 中稠密。

## 解答

**(a)** 若 $x$ 为光滑向量，则 $\pi(g)u(x)=u(\varrho(g)x)$。有界线性映射与向量值光滑函数复合仍光滑，故 $u(x)$ 为光滑向量。

**(b)** 对 $\phi\in C_c^\infty(G)$ 和 $x\in E$，令 $y=\int_G\phi(h)\varrho(h)x\,d\mu(h)$。由左 Haar 换元，
$$
\varrho(g)y=\int_G\phi(g^{-1}h)\varrho(h)x\,d\mu(h).
$$
对 $g$ 在任一相对紧的坐标邻域内变化，右边的核及其每阶 $g$ 导数有共同紧支撑和一致上界，故可在积分下逐阶求导。因此 $y$ 光滑。取单位元附近支撑逐渐缩小、积分为一的非负光滑核，由强连续性，这些 $y$ 收敛到任意给定的 $x$，故光滑向量稠密。

---
