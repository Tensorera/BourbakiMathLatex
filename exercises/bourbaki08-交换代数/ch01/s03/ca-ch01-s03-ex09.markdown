## 题面

**第 9 题**

设 A 是交换环，B 是 A-代数， $(\mathbf{C}_{\lambda})_{\lambda \in L}$ 是 A-代数族，且 $B_{\lambda} = C_{\lambda} \otimes_{A} B$ 是 $C_{\lambda}$ 与 B 的张量积代数（对所有 $\lambda \in L$ ）。设 E 是左 B-模。置 $E_{\lambda} = B_{\lambda} \otimes_{B} E = C_{\lambda} \otimes_{A} E$ ；这是一个 $(\mathbf{B}_{\lambda}, \mathbf{C}_{\lambda})$ -双模。类似地，若 F 是右 B-模，置

$$
\mathbf {F} _ {\lambda} = \mathbf {F} \otimes_ {\mathbf {B}} \mathbf {B} _ {\lambda} = \mathbf {F} \otimes_ {\mathbf {A}} \mathbf {C} _ {\lambda},
$$

它是一个 $(\mathbf{C}_{\lambda},\mathbf{B}_{\lambda})$ -双模。

**(a)** 证明 $(\mathbf{C}_{\lambda},\mathbf{C}_{\lambda})$ -双模 $\mathbf{F}_{\lambda}\otimes_{\mathbf{B}_{\lambda}}\mathbf{E}_{\lambda}$ 同构于 $(\mathbf{F}\otimes_{\mathbf{B}}\mathbf{E})\otimes_{\mathbf{A}}\mathbf{C}_{\lambda}$ 。

**(b)** 证明：若 E 是平坦（相应地忠实平坦）B-模，则每个 $E_{\lambda}$ 都是平坦（相应地忠实平坦）$B_{\lambda}$ -模。若进一步假设 $\bigoplus C_{\lambda}$ 是忠实平坦 A-模，则逆命题成立。

**(c)** 证明：若 $L$ 有限，每个 $E_{\lambda}$ 都是有限生成投射 $B_{\lambda}$ -模，且 $\bigoplus_{\lambda \in L} C_{\lambda}$ 是忠实平坦 A-模，则 $E$ 是有限生成投射 B-模（利用第 6 目的命题 12）。

## 解答

**(a)** 省略 $\lambda$，写 $C=C_\lambda$。同构由
$$
(f\otimes c)\otimes(d\otimes e)\longmapsto(f\otimes_B e)\otimes_A cd
$$
给出，逆在纯张量上是 $(f\otimes_B e)\otimes_A c\mapsto (f\otimes 1)\otimes(c\otimes e)$。$B$ 与 $C$ 在 $B_\lambda$ 中的作用彼此交换，故这些公式尊重平衡关系，且与 $C$ 的左右乘法相容。

**(b)** 对任一右 $B_\lambda$ 模 $N$，$N\otimes_{B_\lambda}E_\lambda\simeq N\otimes_B E$，由限制纯量及张量结合律。因此 $E$ 平坦时 $E_\lambda$ 平坦，若 $E$ 忠实平坦则右式为零只可能 $N=0$。反过来，$\bigoplus C_\lambda$ 忠实平坦使每个 $C_\lambda$ 平坦。对右 $B$ 模单射 $F'\to F$，先与各 $C_\lambda$ 张量仍为单射，再与各平坦 $E_\lambda$ 张量仍为单射，由 (a) 即是 $F'\otimes_BE\to F\otimes_BE$ 经各 $C_\lambda$ 测试的单射。对 $\bigoplus C_\lambda$ 取张量可反映单射，故 $E$ 平坦。若每个 $E_\lambda$ 忠实平坦且 $F\otimes_BE=0$，则 (a) 给 $F\otimes_A C_\lambda=0$ 对所有 $\lambda$ 成立，因而 $F=0$。

**(c)** 令 $D=\prod_{\lambda\in L}B_\lambda$。$L$ 有限，故作为右 $B$ 模，$D$ 的张量函子等同于先限制到 $A$ 再与 $\bigoplus C_\lambda$ 张量，对此处左 $B$ 模是忠实正合的。$D\otimes_BE$ 逐分量为 $E_\lambda$，故在 $D$ 上有限生成投射，特别有限表示。按第 6 目命题 11 的忠实平坦下降，$E$ 有限表示。再由 (b) 的平坦下降及 §2 第 15 题，它是有限生成投射模。

---
