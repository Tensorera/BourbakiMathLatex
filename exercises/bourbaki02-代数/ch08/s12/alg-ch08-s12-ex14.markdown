## 题面

¶ 设 V 是一个体 D 上的向量空间。用 $\Omega$ 表示加群 V 的自同态环，并把 D 等同为 $\Omega$ 的一个子环。令 $A = \text{End}_{\text{D}}(\text{V})$。

a) 证明 A 与 D 在它们的公共中心 Z 上线性分离（参见习题 5, d)）。

b) $D \otimes_{Z} A$ 在 $\Omega$ 中的像等于 $\operatorname{End}_{\mathbb{Z}}(\mathrm{V})$ 当且仅当 D 在 Z 上秩有限。（为看出该条件是必要的，首先由习题 5, e) 推出 V = D 的情形，然后固定 V 的一个元素 $x \neq 0$，并考虑 $\operatorname{End}_{\mathbb{Z}}(\mathrm{V})$ 的子代数 B，它由满足 $u(\mathrm{D}x) \subset \mathrm{D}x$ 的 V 的 Z-自同态 u 组成。注意到等式 $\operatorname{End}_{\mathbb{Z}}(\mathrm{V}) = \mathrm{DA}$ 蕴含 $\mathrm{B} = \mathrm{D}(\mathrm{B} \cap \mathrm{A})$。）

## 解答

取 $V\ne0$，按左 $D$ 空间记号，让 $D$ 通过左标量乘法嵌入 $\Omega$，并令 $Z=Z(D)$。$A=\operatorname{End}_D(V)$ 就是 $D$ 在 $\Omega$ 中的交换子。

**(a)** $D$ 是拟单 $Z$ 代数且中心为 $Z$，所以第 5 题 (d) 给出乘法映射 $D\otimes_Z A\to\Omega$ 单射，这恰是线性分离。

**(b)** 先设 $\dim_ZD<\infty$，取一组 $Z$ 基 $d_1,\ldots,d_m$，并选 $V\simeq D^{(I)}$ 的左 $D$ 基。任一 $Z$ 线性映射 $F:V\to V$ 在每一源坐标 $D$ 上只涉及有限多个目标坐标，因为该源坐标在 $Z$ 上有限维。故 $F$ 由每列有限的矩阵 $(F_{ij})$ 描述，其中 $F_{ij}\in\operatorname{End}_Z(D)$。由第 5 题 (e)，可写
$$
F_{ij}(x)=\sum_{k=1}^m d_k x b_{ijk},\qquad b_{ijk}\in D.
$$
对每个 $k$，矩阵 $(x\mapsto xb_{ijk})$ 仍每列有限，给出某个 $D$ 线性映射 $a_k:V\to V$。于是 $F=\sum_k d_k a_k$，即为给定张量代数的像。

反之若像等于 $\operatorname{End}_Z(V)$，取一条 $D$ 直线 $U=Dx$ 以及 $D$ 线性投影 $\pi:V\to U$。任一 $Z$ 线性算子 $F_0$ 在 $U$ 上可沿 $\pi$ 扩张到 $V$，然后写作 $\sum_k d_k a_k$。压缩回 $U$，由于 $\pi$ 与各 $d_k$ 交换，得 $F_0=\sum_k d_k(\pi a_k|_U)$，其中 $\pi a_k|_U$ 为 $D$ 线性。于是 $D$ 上的每个 $Z$ 线性算子都是左右乘积的有限和。由第 5 题 (e)，这迫使 $D$ 在 $Z$ 上有限维。

---
