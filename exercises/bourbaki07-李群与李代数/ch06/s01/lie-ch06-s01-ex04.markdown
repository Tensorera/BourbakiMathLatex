## 题面

**第 4 题**

下文考虑的所有根系都相对于实向量空间。我们用 $(x|y)$ 表示在 Weyl 群下不变的标量积（参见第 3 号）。

令 $\Gamma$ 为有限秩自由 $\mathbf{Z}$-模，其秩为 $l$，$\Gamma^{*}$ 为其对偶 $\mathbf{Z}$-模，I 为有限指标集，$(x_{i}, x_{i}^{*})_{i \in \mathbf{I}}$ 为 $\Gamma \times \Gamma^{*}$ 中的元素族，且满足 $\langle x_{i}, x_{i}^{*} \rangle = 2$ 对所有 $i \in \mathbf{I}$ 成立，$s_{i} = s_{x_{i}, x_{i}^{*}}$。令 $\mathbf{V}$ 为实向量空间 $\Gamma \otimes_{\mathbf{Z}} \mathbf{R}$，其对偶 $\mathbf{V}^{*}$ 可与 $\Gamma^{*} \otimes_{\mathbf{Z}} \mathbf{R}$ 识别。我们也用 $s_{i}$ 表示反射 $s_{i} \otimes 1$ 在 $\mathbf{V}$ 中的作用。令 $\mathbf{R}$（分别为 $\mathbf{R}'$）为 $x_{i}$（分别为 $x_{i}^{*}$）的集合。令 $\mathbf{E}$（分别为 $\mathbf{E}'$）为 $\mathbf{V}$（分别为 $\mathbf{V}^{*}$）中由 $\mathbf{R}$（分别为 $\mathbf{R}'$）生成的子空间。假设 $s_{i}(\mathbf{R}) = \mathbf{R}$ 对所有 $i$ 成立。那么，$\mathbf{R}$ 是 $\mathbf{E}$ 中的根系。$\mathbf{E}'$ 可自然地识别为 $\mathbf{E}$ 的对偶，且 $x_{i}^{*}$ 可与 $x_{i}^{-}$ 识别，对所有 $i$ 均如此。若 $\mathbf{F}$（分别为 $\mathbf{F}'$）是 $\mathbf{V}$（分别为 $\mathbf{V}^{*}$）中在所有 $s_{i}$（分别为 $^t s_{i}$）下不变的点所成的子空间，则 $\Gamma \cap \mathbf{F}$（分别为 $\Gamma^{*} \cap \mathbf{F}'$）生成 $\mathbf{F}$（分别为 $\mathbf{F}'$）。若置 $\Gamma_{1} = (\Gamma \cap \mathbf{E}) \oplus (\Gamma \cap \mathbf{F})$（分别为 $\Gamma_{1}^{*} = (\Gamma^{*} \cap \mathbf{E}') \oplus (\Gamma^{*} \cap \mathbf{F}')$），则 $\Gamma / \Gamma_{1}$ 与 $\Gamma^{*} / \Gamma_{1}^{*}$ 是同构的有限群。

## 解答

设 \(W\) 为诸 \(s_i\) 生成的群。它在 \(E\) 上的像忠实地置换有限生成集 \(R\)，所以该像有限。平均 \(E\) 上的内积，得到不变正定型。每个 \(s_i|_E\) 都是以 \(x_i\) 为负特征向量的正交反射，因此 \(x_i^*|_E\) 是唯一的对应余根。整数配对来自 \(\Gamma,\Gamma^*\)，而反射保持 \(R\) 已假设，故 \(R\) 确为 \(E\) 中的根系。\(E'\to E^*\) 因余根生成 \(E^*\) 而满射。此外 \(F=\bigcap_i\ker x_i^*\)、\(F'=\operatorname{Ann}(E)\) 均由有理方程定义，因此各自与格的交张成相应空间。

题面其余断言在原假设下不成立。取 \(\Gamma=\mathbb Z e\oplus\mathbb Z f\)，取 \(x_1=e,x_2=-e\)，以及 \(x_1^*=2e^*,x_2^*=-2e^*+f^*\)。两配对均为 \(2\)，两反射都交换 \(R=\{e,-e\}\)，但 \(E'=\mathbb R e^*+\mathbb R f^*\)、\(E=\mathbb R e\)、\(F=0\)。故 \(E'\to E^*\) 有核，且所谓有限商 \(\Gamma/(\Gamma\cap E)\) 实为无限群。

若加上 \(E\oplus F=V\)（例如假设 \(W\) 在 \(V\) 上有限并平均内积），则 \(E'=\operatorname{Ann}(F)\) 且 \(F'=\operatorname{Ann}(E)\)，两有限商的断言可完整恢复。取沿 \(F\) 到 \(E\) 的有理投影 \(p_E\)，两个商之间有配对
\[
(\gamma,\lambda)\longmapsto\lambda(p_E\gamma)\pmod{\mathbb Z}\quad\text{入 }\mathbb Q/\mathbb Z.
\]
若 \(\gamma\in\Gamma\) 与全部 \(\Gamma^*\) 配对为零，则 \(p_E\gamma\in\Gamma\)，从而 \(p_F\gamma\in\Gamma\)，即其类为零。若 \(\lambda\in\Gamma^*\) 与全部 \(\Gamma\) 配对为零，则 \(\lambda\circ p_E,\lambda\circ p_F\) 分别为 \(E',F'\) 中整系数泛函，亦得类为零。因此两个有限群彼此对偶，有限阿贝尔群与其 \(\mathbb Q/\mathbb Z\) 对偶同构，证得补足假设后的结论。

---
