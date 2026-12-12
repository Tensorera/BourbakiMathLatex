## 题面

**第 7 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 $k$ 是有序域。设 $(\mathfrak{g},\mathfrak{h})$ 是秩为 $l$ 的分裂半单李代数；置 $\dim \mathfrak{g} = l + 2m$。

**a)** 证明 $\varPhi$（g 的 Killing 型）是一个秩为 2m 的中性型与一个秩为 l 的正非退化型的直和；特别地，其指标为 m。

**b)** 设 $\varphi$ 是 $\mathfrak{g}$ 的一个对合自同构，其在 $\mathfrak{h}$ 上的限制为 -Id。证明下列型

$$
(x, y) \mapsto - \Phi (x, \varphi (y)), \quad x, y \in \mathfrak {g},
$$

是对称的、非退化的且正的。

$c)$ 令 $k' = k(\sqrt{\alpha})$，其中 $\alpha$ 是一个 $< 0$ 的元素，属于 $k$。记 $c$ 为 $k$ 上 $k'$ 的非平凡自同构。令 $\mathfrak{g}_c$ 为 $k$-子空间 $\mathfrak{g}_{(k')} = k' \otimes_k \mathfrak{g}$ 中由满足下式的元素 $y$ 构成：

$$
(1 \otimes \varphi). y = (c \otimes 1). y.
$$

证明 $g_{c}$ 是 $\mathfrak{g}_{(k^{\prime})}$ 的 k-李子代数，且 $g_{c}$ 到 $\mathfrak{g}_{(k^{\prime})}$ 的嵌入延拓为从 $k^{\prime}\otimes_{k}g_{c}$ 到 $\mathfrak{g}_{(k^{\prime})}$ 的同构。代数 $g_{c}$ 是半单的，而 $\sqrt{\alpha}h$ 是它的一个嘉当子代数。

$d$ ) 证明 $\mathfrak{g}_c$ 的 Killing 型是负定的。推出 $\mathfrak{g}_c$ 不是可分裂的（除非 $\mathfrak{g} = 0$）。

**e)** 当 $k = \mathbf{R}$ 时，证明 $\operatorname{Int}(\mathfrak{g}_c)$ 是紧的。

## 解答

**a)** Cartan 块为 $\sum_\beta\beta(h)^2$，根张成对偶，故在有序域上正定。每对根的二维 Gram 块仅有非零的相互配对，对角为零，故为双曲平面。相互正交分解给所列秩和指标。

**b)** $\varphi^2=1$ 且 $\varphi$ 保持 $\Phi$，所以 $-\Phi(x,\varphi y)$ 对称且非退化。正定性需要补条件：对满足 $[X_\alpha,X_{-\alpha}]=-H_\alpha$ 的根向量写 $\varphi(X_\alpha)=c_\alpha X_{-\alpha}$，则各根线在新型下正交，对角值为 $c_\alpha\Phi(H_\alpha,H_\alpha)/2$，故它正定恰当所有 $c_\alpha>0$。Chevalley 系给出满足条件的典则对合（所有 $c_\alpha=1$）。原题任意对合的说法错误，例如 $\mathfrak{sl}_2(\mathbf R)$ 中由交换两个坐标的矩阵共轭，送 $H$ 到 $-H$，却送 $E$ 到 $-F$，新型在 $E$ 处为负。

**c)** 对任意此类对合，将 $\mathfrak g=\mathfrak g^+\oplus\mathfrak g^-$ 按特征值分解，$r=\sqrt{\alpha}$。定义的固定集正是 $\mathfrak g^+\oplus r\mathfrak g^-$，等价于半线性的李自同构 $c\varphi$ 的固定集，故为 $k$-李代数。此向量分解立得扩域同构。半单性由 Killing 型非退化下降；$r\mathfrak h$ 扩域后成为 Cartan，故本身也是 Cartan（零权正规化子条件在扩标量后等价）。

**d)** 当采用 b) 的正定条件时，$\Phi$ 在 $\mathfrak g^+$ 上负定，在 $\mathfrak g^-$ 上正定，且二者互相正交。$r\mathfrak g^-$ 上的限制乘 $\alpha<0$，于是该 $k$-型的 Killing 型负定。由 a) 非零代数不能分裂。若无正定条件，d) 也会失败：上面 $\mathfrak{sl}_2(\mathbf R)$ 的坏对合配 $\alpha=-1$ 得实基 $E-F,iH,i(E+F)$，Killing 型具有两个正方向与一个负方向，甚至仍为分裂型。

**e)** 在修正后的条件下，$\operatorname{Aut}(\mathfrak g_c)$ 是保持李括号的闭子群，且包含于负 Killing 型的紧正交群。实半单李代数的全部导子为内导子，因此 $\operatorname{Int}(\mathfrak g_c)$ 等于该自同构李群的单位分支（由局部指数生成），是闭的紧子群。

---
