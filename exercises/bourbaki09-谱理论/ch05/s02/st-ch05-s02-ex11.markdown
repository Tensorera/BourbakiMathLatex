## 题面

在本节习题中，除非另有说明，G 表示赋有左哈尔测度的局部紧拓扑群，该测度记为 $\mu$。

令 E 为希尔伯特空间。

**a)** 令 $\varrho$ 为群 $\mathbf{R}$ 在 E 中的酉表示。令 D 为 E 的稠密子空间，在 $\varrho$ 下稳定，并且对每个 $x\in\mathrm{D}$，映射 $\psi_{x}:t\mapsto\varrho(t)x$ 在 R 上可微。令 u 为定义域为 D 且满足 $u(x) = i^{-1}\psi_x'(0)$（对所有 $x \in D$）的部分算子。则 u 本质自伴，且 $\overline{u}$ 是 $\varrho$ 的无穷小生成元。

**b)** 令 u 为 E 上的自伴部分算子，D 为 $\text{dom}(u)$ 的稠密子空间。假设对每个 $t \in R$，有 $\exp(itu)(D) \subset D$。则空间 D 在 $E_{u}$ 中稠密。

**c)** 令 u 为 E 上的自伴部分算子。令 F 为希尔伯特空间，v 为 F 上的自伴部分算子。部分算子 $u \otimes 1_{F} + 1_{E} \otimes E$ 在 $E \otimes F$ 上定义了 $E \widehat{\otimes}_{2} F$ 上的一个本质自伴部分算子。

## 解答

**(a)** 设 $A$ 是由 Stone 定理得到的自伴生成元，即 $\varrho(t)=e^{itA}$。可微性恰给 $D\subset\operatorname{dom}A$ 与 $u=A|_D$。要证 $D$ 是核心，只需证 $(A+i)D$ 稠密，因为 $A+i$ 是图范数空间到 $E$ 的满等距映射。若 $z$ 正交于 $(A+i)D$，则对 $x\in D$，由不变性有 $\langle z,(A+i)\varrho(t)x\rangle=0$。令 $F(t)=\langle z,\varrho(t)x\rangle$，求导得 $F'(t)=i\langle z,A\varrho(t)x\rangle=F(t)$。在整个实轴上有界的此类函数必恒零。取 $t=0$ 且用 $D$ 稠密，得 $z=0$。故 $D$ 为核心，$\overline u=A$。

**(b)** 对 $\varrho(t)=e^{itu}$ 应用 (a)。$D$ 稠密于 $\operatorname{dom}u$ 的原空间拓扑，而 $\operatorname{dom}u$ 稠密于 $E$，所以 $D$ 稠密于 $E$；题设正保证其轨道可微且稳定。因此 $D$ 在 $u$ 的图范数空间 $E_u$ 中稠密。

**(c)** 第二项应为 $1_E\otimes v$，其自然稠密初始定义域为 $\operatorname{dom}u\otimes_{\rm alg}\operatorname{dom}v$。在 $E\widehat\otimes_2 F$ 上，$t\mapsto e^{itu}\otimes e^{itv}$ 是强连续酉表示（先在简单张量上验证连续性，再用酉范数推广）。上述初始定义域稳定，对其中的简单张量求导，所得生成元是 $u\otimes1_F+1_E\otimes v$。故 (a) 证明它本质自伴。

---
