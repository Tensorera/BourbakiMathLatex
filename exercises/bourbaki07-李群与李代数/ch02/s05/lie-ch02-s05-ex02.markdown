## 题面

**第 2 题**

在下列习题中，假设 §5 的假设和记号成立。F 表示自由群 $\mathrm{F}(\mathbf{X})$，g 表示从 F 到 Magnus 群 $\Gamma(\mathbf{X})$ 的唯一同态，满足 $g(x)=1+x$ 对所有 $x\in X$ 成立（参见~定理 1）。

设 G 是一个群，K[G] 是它在 K 上的代数，I 是其增广理想（§4，习题 6）。令 $\varepsilon$ 表示从 K[G] 到 K 上的典范同态；于是 $\operatorname{Ker}(\varepsilon) = I$。

**(a)** 设 M 是左 K[G]-模，Z(G, M) 是从 G 到 M 的交叉同态群（代数，第一章，§6，习题 7）。若 $f \in \operatorname{Hom}_{\mathbb{K}[\mathbb{G}]}(\mathrm{I}, \mathrm{M})$，令 $f_1$ 为映射 $g \mapsto f(g - 1)$（从 $\mathbf{G}$ 到 $\mathbf{M}$）。证明 $f_1$ 是交叉同态（利用恒等式

$$
g g ^ {\prime} - 1 = g (g ^ {\prime} - 1) + g - 1
$$

证明 $f_{1}(gg') = g \cdot f_{1}(g') + f_{1}(g)$，并证明 $f \mapsto f_{1}$ 是从 $\operatorname{Hom}_{\mathbb{K}[G]}(\mathbf{I}, \mathbf{M})$ 到 $\mathbf{Z}(\mathbf{G}, \mathbf{M})$ 的同构。

**(b)** 取 G 为自由群 $\mathrm{F} = \mathrm{F}(\mathrm{X})$。证明对每个映射 $\theta: \mathrm{X} \to \mathrm{M}$，存在唯一的元素 $f_{\theta}$，属于 $\mathrm{Z}(\mathrm{M}, \mathrm{F})$ 且延拓 $\theta$。（利用将 $\mathrm{Z}(\mathrm{F}, \mathrm{M})$ 解释为 F 与 M 的半直积，参见~代数第一章上述位置。）利用 (a) 推出，族 $(x - 1)_{x \in \mathbb{X}}$ 是 I 作为左 K[F]-模的一组基。

**(c)** 由 (b)，每个元素 $u \in \mathbf{K}[\mathbf{F}]$ 都能唯一写成如下形式：

$$
u = \varepsilon (u) + \sum_ {x \in \mathbf {X}} \mathrm{D} _ {x} (u) (x - 1),
$$

其中 $\mathrm{D}_{x}(u)\in\mathrm{K}[\mathrm{F}]$，且除有限多个外，$\mathrm{D}_{x}(u)$ 均为零。映射 $u\mapsto\mathrm{D}_{x}(u)$ 称为关于 x 的偏导数。它由下列性质刻画：

**(i)** $D_{x}$ 是从 K[F] 到 K[F] 的 K-线性映射。

**(ii)** $\mathrm{D}_{x}(uv)=u.\mathrm{D}_{x}(v)+\varepsilon(v).\mathrm{D}_{x}(u)$，其中 u、v 属于 K[F]。

**(iii)** $\mathrm{D}_{x}(x)=1$，且 $\mathrm{D}_{x}(y)=0$ 当 $y\in X-\{x\}$ 时。

若 $n\geqslant 1$，则

$$
\begin{array}{c} \mathrm{D} _ {x} (x ^ {n}) = 1 + x + \dots + x ^ {n - 1} \\ \mathrm{D} _ {x} (x ^ {- n}) = - x ^ {- n} - x ^ {- n + 1} - \dots - x ^ {- 1}. \end{array}
$$

**(d)** 令 $\varepsilon_{\mathrm{A}}$ 为从 A(X) 到 K 的典范同态。证明 A(X) 的每个元素 $u$ 都能唯一写成如下形式：

$$
u = \varepsilon_ {\mathrm{A}} (u) + \sum_ {x \in \mathbf {X}} d _ {x} (u). x,
$$

其中 $d_{x}(u) \in \mathrm{A}(\mathrm{X})$，且除有限多个外，$d_{x}(u)$ 均为零。证明 $d_{x}: u \to d_{x}(u)$ 是 $\mathrm{A}(\mathrm{X})$ 的自同态，可以通过连续性延拓到 $\hat{\mathrm{A}}(\mathrm{X})$，并具有类似于上面 (i)、(ii)、(iii) 的性质。证明 $d_{x} \circ \tilde{g} = \tilde{g} \circ D_{x}$，其中 $\tilde{g}$ 是延拓 g 的从 K[F] 到 $\hat{\mathrm{A}}(\mathrm{X})$ 的同态（参见~习题 1）。†

## 解答

---
