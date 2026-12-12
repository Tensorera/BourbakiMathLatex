## 题面

**第 16 题**

设 g 为一个李代数，D 为 g 的导子李代数。D 的恒等映射定义了 D 与 g 的半直积 h，称为 g 的全纯代数。将 g 视为 h 的一个理想，将 D 视为 h 的一个子代数。

**(a)** 证明 $\mathfrak{g}^*$ 在 $\mathfrak{g}$ 中的中心化子 $\mathfrak{h}$ 是集合 $\operatorname{ad}_{\mathfrak{g}}x - x(x\in \mathfrak{g})$。

**(b)** 对于 $x + d$ 的每个元素 $\mathfrak{h}$（$x \in \mathfrak{g}, d \in \mathfrak{D}$），记

$$
\theta (x + d) = \mathrm{ad} _ {\mathfrak {g}} x - x + d.
$$

证明 $\theta$ 是 $\mathfrak{h}$ 的二阶自同构，并将 $\mathfrak{g}$ 映到 $\mathfrak{g}^*$，因而可以将 $\mathfrak{h}$ 看作 $\mathfrak{g}^*$ 的全纯代数。

**(c)** 对于每个理想 $\mathfrak{k} \neq \{0\}$，若其为 $\mathfrak{h}$ 的理想，则 $\mathfrak{k} \cap (\mathfrak{g} + \mathfrak{g}^*) \neq \{0\}$。（若 $\mathfrak{k} \cap \mathfrak{g} = \{0\}$，则 $\mathfrak{k} \subset \mathfrak{g}^*$。）

**(d)** 若 g 是交换的，则 h 的每个非零理想 $t \neq \{0\}$ 都包含 g。若 K 是一个域且 $\dim_{K} g < +\infty$，推出当 $t \neq g$ 时，h 不可能是 t 的全纯代数（使用 (b)）。

## 解答

**(a)** 原文 $\mathfrak g^*$ 指 $\mathfrak g$ 在 $\mathfrak h$ 中的中心化子。由 $[x+d,y]=[x,y]+d(y)$，元素 $x+d$ 属于此中心化子当且仅当 $d=-\operatorname{ad}x$，等价于它形如 $\operatorname{ad}u-u$。

**(b)** 写 $j(x)=\operatorname{ad}x-x$。直接计算得
$$
[j(x),j(y)]=\operatorname{ad}[x,y]-[x,y]=j([x,y]),\qquad
[d,j(x)]=j(d(x)).
$$
因此在 $\mathfrak g$ 上取 $j$、在 $\mathfrak D$ 上取恒等的 $\theta$ 保持所有括号，而 $\theta(j(x))=x$ 表明 $\theta^2=1$。它将 $\mathfrak h=\mathfrak g\rtimes\mathfrak D$ 搬运为 $\mathfrak g^*$ 的全纯代数。在特征 $2$ 且 $\mathfrak g$ 交换时，$\theta$ 本身是恒等，故一般结论是平方为恒等。

**(c)** 若 $\mathfrak k\cap\mathfrak g=0$，则 $[\mathfrak k,\mathfrak g]\subseteq\mathfrak k\cap\mathfrak g=0$，所以 $\mathfrak k\subseteq\mathfrak g^*$。若交非零，结论直接成立。

**(d)** 若 $\mathfrak g$ 交换，则 $\mathfrak g^*=\mathfrak g$，所以每个非零理想 $\mathfrak t$ 与 $\mathfrak g$ 相交非零。此交在 $\operatorname{End}_K(\mathfrak g)=\mathfrak D$ 下不变。在域上，对交中的固定非零向量，可用线性自映射将它送到任意向量；因此 $\mathfrak g\subseteq\mathfrak t$。一般环上第一句需要假设，例如 $K=\mathbb Z,\ \mathfrak g=\mathbb Z$ 交换时，$2\mathfrak g$ 是全纯代数中的非零真理想。

现在设 $K$ 是域，且 $\mathfrak g$ 有限维。若 $\mathfrak h$ 是其理想 $\mathfrak t$ 的全纯代数，按（a）、（b），$\mathfrak t$ 的中心化子 $\mathfrak t^*$ 同构于 $\mathfrak t$。当 $\mathfrak h\ne0$ 时必有 $\mathfrak t\ne0$，此时 $\mathfrak t^*$ 和 $\mathfrak t$ 均包含 $\mathfrak g$，所以 $\mathfrak t^*\subseteq Z_{\mathfrak h}(\mathfrak g)=\mathfrak g$，进而 $\mathfrak t^*=\mathfrak g$。比较维数得到 $\mathfrak t=\mathfrak g$。零代数的情形同样只有 $\mathfrak t=\mathfrak g$。

---
