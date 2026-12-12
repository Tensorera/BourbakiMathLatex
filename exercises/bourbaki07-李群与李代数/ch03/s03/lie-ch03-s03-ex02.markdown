## 题面

**第 2 题**

假设 $\mathbf{K}$ 是局部紧的。令 $\mathbf{G}$ 是维数为 $n$ 的李群。

**(a)** 设 $\phi$ 是 G 的具有有限核的 étale 端同态。令 $\mu$ 是 G 的左 Haar 测度。则 $\phi$ 是适当的，且

$$
\phi (\mu) = \alpha \cdot \mu | \phi (G) \quad \text { where } \quad \alpha = \frac {\operatorname{Card} (\operatorname{Ker} \phi)}{\operatorname{mod} \det L (\phi)}.
$$

(使用命题 55。)

**(b)** 假设 G 是紧的. 设 $\phi$ 是 G 的 étale 自同态. 则 $\operatorname{Ker} \phi$ 是有限的, $\phi(G)$ 在 G 中的指数有限, 并且

$$
\frac {\operatorname{Card} (\operatorname{Ker} \phi)}{\operatorname{Card} (\mathrm{G} / \phi (\mathrm{G}))} = \operatorname{mod} \det \mathrm{L} (\phi).
$$

(利用 (a) 变换 $\mu (\mathbf{G})$ .)

**(c)** 假设 G 是紧的且交换的. 设 $r \in \mathbf{Z}$, 使得 r, 1 在 K 中均不为 0, 并设 $r, 1 \neq 0$$\phi$ 是 G 上的自同态 $x \mapsto x^r$. 则

$$
\frac {\operatorname{Card} (\operatorname{Ker} \phi)}{\operatorname{Card} (\mathrm{G} / \phi (\mathrm{G}))} = (\mathrm{mod} r. 1) ^ {n}.
$$

(注意由 §2 命题 7 的推论, $\mathrm{L}(\phi)$ 是比为 r 的伸缩变换.)$r$

## 解答

**(a)** $\phi$ 在单位附近为解析同构到开邻域，故 $H=\phi(G)$ 是开子群，因而也闭。商掉有限核之后，诱导映射 $G/\ker\phi\to H$ 是双射局部同胚，故是同胚；原映射到 $H$ 是具有 $|\ker\phi|$ 层的覆盖。有限层覆盖在此为适当映射：对任一紧集用有限个局部平凡域内的较小紧邻域覆盖，在每张有限层上取其紧提升。结合 $H$ 闭，$\phi$ 作为到 $G$ 的映射也适当。

在一个单层局部同构域中，用左不变的体积密度表示 Haar 测度。以左平移识别切空间，$\phi$ 的导数始终与 $L(\phi)$ 相同，所以局部换元给出像域测度为原域测度的 $\operatorname{mod}\det L(\phi)$ 倍。等价地，向前推送一层的测度密度为其倒数。每点有 $|\ker\phi|$ 层，把它们加起来，得到所给 $\alpha$（也正是本节命题 55 的局部测度公式）。

**(b)** étale 性使核离散，而核在紧群中闭，故有限。开子群 $H$ 的陪集覆盖紧群，故其指数有限，且 $\mu(H)=\mu(G)/[G:H]$。在 (a) 的等式两端对全空间取质量，用 $\phi_*\mu(G)=\mu(G)$，约去正的有限质量即得所列比值。

**(c)** 题设条件是 $r\cdot1\ne0$。交换性使 $x\mapsto x^r$ 为同态，其切映射是标量 $r\cdot1$ 的倍乘，因此可逆，故为 étale。其行列式的模为 $(\operatorname{mod}(r\cdot1))^n$，代入 (b) 即得结果。

---
