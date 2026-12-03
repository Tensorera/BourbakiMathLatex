## 题面

¶ 设 A 是一个拟单 K-代数（VIII, 第 120 页，注 2）。

a) 证明 (A, A)-双模 $_{s}A_{d}$ 是单的；推出 A 的中心 Z 是一个体，同构于该双模的交换子。

b) 设 B 是一个 K-代数。证明 $A \otimes B$ 的每个双边理想都具有形式 $A \otimes_{Z} b$，其中 b 是 B 的一个双边理想（化归到情形 Z = K，并利用 VIII, 第 63 页的推论 2）。

c) 推出若 A 与 B 是拟单 K-代数且其中之一的中心为 K，则代数 $\mathrm{A} \otimes \mathrm{B}$ 是拟单的。

$d$ ) 设 B 是一个 K-代数，A 是 B 的一个中心 Z 包含 K 的拟单子代数。证明 A 与它在 B 中的交换子 $\mathrm{A}'$ 在 Z 上线性分离（利用 $b$）。

e) 设 A 是一个拟单 K-代数，Z 是它的中心。设 $\varphi : \mathrm{A} \otimes \mathrm{A}^{\circ} \to \operatorname{End}_{\mathrm{Z}}(\mathrm{A})$ 是把 $a \otimes b$ 映为自同态 $x \mapsto axb$ 的同态。证明 $\varphi$ 是单射且它的像 H 是一个拟单代数（利用 $c$ 与 $d$）。此外证明 H 在 $\operatorname{End}_{\mathrm{Z}}(\mathrm{A})$ 中稠密（VIII, 第 129 页，习题 3）；我们有 $\mathrm{H} = \operatorname{End}_{\mathrm{Z}}(\mathrm{A})$ 当且仅当 A 在 Z 上是有限维的（参见 VIII, 第 128 页，习题 2）。

f) 设 A 是一个以 K 为中心的半单代数。由 e) 推出，K-代数 $A \otimes A^{o}$ 是半单的当且仅当 A 在 K 上秩有限（参见 VIII, 第 238 页，定理 2）。

## 解答

**(a)** $A$ 作为 $(A,A)$ 双模的子模恰是双边理想。拟单性说明它是单双模。双模自同态由在 $1$ 的值 $z$ 决定，且两侧线性等价于 $az=za$ 对所有 $a$ 成立。反之中心元给出这样的自同态。因此交换子同构于 $Z$，由 Schur 引理 $Z$ 是交换域。

**(b)** 先设 $Z=K$。任一双边理想 $I$ 首先是 $A\otimes_K B$ 的一个 $(A,A)$ 子双模，$A$ 从两侧作用于第一因子。作为该双模，$A$ 单，且交换子为 $K$。由同型模的子模描述（A.VIII.63 推论 2），$I=A\otimes_K U$，其中 $U$ 为唯一的 $K$ 线性子空间，具体为 $\{b:1\otimes b\in I\}$。$I$ 对 $1\otimes B$ 左右乘法稳定，故 $U$ 为 $B$ 的双边理想；反之每个这样的 $U$ 都给出双边理想。

一般情形用同构
$$
A\otimes_K B\simeq A\otimes_Z(Z\otimes_K B).
$$
在 $Z$ 上应用刚证明的中心情形，所得理想是 $A\otimes_Z\mathfrak b$，其中 $\mathfrak b$ 是 $Z\otimes_K B$ 的双边理想。一般不能直接说 $\mathfrak b\subset B$，因为 $B$ 未必有 $Z$ 代数结构。即使取 $A=B=Z=\mathbb C$、$K=\mathbb R$，张量积也有非平凡理想，而 $B$ 没有。

**(c)** 若其中一个中心为 $K$，以它为第一因子使用 (b) 的中心情形。另一因子只有零和全环两个双边理想，所以张量积也是拟单的。

**(d)** 记 $A'$ 为 $A$ 在 $B$ 中的交换子。它包含 $Z$，并且 $Z$ 在其中中心。乘法映射 $A\otimes_Z A'\to B$ 是环同态。其核依 (b) 是 $A\otimes_Z\mathfrak b$，并且在 $1\otimes_Z A'$ 上为单射，故 $\mathfrak b=0$。这正是所需的 $Z$ 上线性分离。

**(e)** 此处所需张量积是 $A\otimes_Z A^\circ$。若把它理解为 $K$ 上的张量积且 $Z\ne K$，则任意 $z\in Z\setminus K$ 给出非零核元素 $z\otimes1-1\otimes z$。在 $Z$ 上，由 (c) 其定义域拟单，且 $\varphi$ 保单位，所以 $\varphi$ 单射，像 $H$ 拟单。$A$ 是单 $H$ 模，因为 $H$ 子模正是 $A$ 的双边理想。由 (a)，交换子为 $Z$，故 Jacobson 稠密性定理给出 $H$ 在 $\operatorname{End}_Z(A)$ 中稠密。若 $\dim_Z A$ 有限，在整组基上用稠密性即得相等。若维数无限，$\operatorname{End}_Z(A)$ 有非零真双边理想，即有限秩算子，故它不是拟单的，不可能等于 $H$。

**(f)** 半单环 $A$ 的中心为域 $K$，故 $A$ 只有一个单因子，为单阿廷环。由 (e)，$A\otimes_K A^\circ$ 与 $H$ 同构。若 $A$ 有限维，则 $H=\operatorname{End}_K(A)$ 半单。反之，若 $H$ 半单，由拟单性它是单阿廷环，且其单模 $A$ 在其交换子 $K$ 上维数有限（单阿廷矩阵环的简单模是有限维列空间）。所以 $A$ 在 $K$ 上有限维。

---
