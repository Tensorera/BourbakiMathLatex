## 题面

**第 3 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 $\mathfrak{g}$ 是实李代数，$\mathfrak{r}$ 是 $\mathfrak{g}$ 的根基，$\mathfrak{h}$ 与 $\mathfrak{h}'$ 是 $\mathfrak{g}$ 的嘉当子代数，$\varphi$ 是从 $\mathfrak{g}$ 到 $\mathfrak{g} / \mathfrak{r}$ 的典则同态。下列条件等价：

**(i)** $\mathfrak{h}$ 与 $\mathfrak{h}'$ 在 $\operatorname{Int}(\mathfrak{g})$ 下共轭；

**(ii)** $\varphi(\mathfrak{h})$ 与 $\varphi(\mathfrak{h}')$ 在 $\operatorname{Int}(\mathfrak{g}/\mathfrak{r})$ 下共轭。（模仿命题 5 的证明。）

## 解答

实内自同构群由各 $\exp(\operatorname{ad}x)$ 生成。商映射与指数相容，而且每个商元素可提升。因此 $\operatorname{Int}(\mathfrak g)\to\operatorname{Int}(\mathfrak g/\mathfrak r)$ 满射，且显然有 (i)⇒(ii)。若有（ii），提升商中的共轭，便可先使两 Cartan 子代数的商像相同。于是
$$
L=\mathfrak h+\mathfrak r=\mathfrak h'+\mathfrak r
$$
是可解子代数，因为其商是幂零的 Cartan 子代数。两者都是 $L$ 的 Cartan 子代数，由可解情形的共轭定理，存在 $x\in\mathcal C^\infty L$ 使 $\exp(\operatorname{ad}_Lx)\mathfrak h=\mathfrak h'$。它是 $\exp(\operatorname{ad}_{\mathfrak g}x)$ 的限制，故给出 $\mathfrak g$ 中的内共轭。

---
