## 题面

**第 13 题**

第 5 节的约定除非另有说明均有效。

设 $\mathfrak{g}$ 为李代数，$\mathfrak{D}$ 为 $\mathfrak{g}$ 的导子组成的李代数。$\mathfrak{g}$ 特征幂零的充分必要条件是 $\mathfrak{D}$ 幂零且 $\dim \mathfrak{g} > 1$。（为验证条件充分，把 $\mathfrak{g}$ 写成子空间 $\mathfrak{g}^{\lambda}$ 之和，办法是把练习 12 应用于 $\mathfrak{D}$ 的恒等映射。证明 $[\mathfrak{g}^{\lambda}, \mathfrak{g}^{\mu}] \subset \mathfrak{g}^{\lambda + \mu}$，且每个 $\mathfrak{g}^{\lambda}$ 都是 $\mathfrak{g}$ 的理想。由此推出 $\mathfrak{g}^{\lambda}$ 当 $\lambda \neq 0$ 时是交换的。再利用 $\mathfrak{D}$ 幂零这一事实，证明 $\mathfrak{g} = \mathfrak{g}^{0}$（若 $\dim \mathfrak{g} > 1$）；否则 $\mathfrak{g} = \mathfrak{g}^{0} \times \mathfrak{h}$，其中 $\mathfrak{h}$ 交换。先证明 $\dim \mathfrak{h} \leqslant 1$。若 $\dim \mathfrak{h} = 1$，注意将存在 $\mathfrak{g}$ 的导子 D，使得 D( $\mathfrak{g}^{0}$ ) = \{0\} 且 D( $\mathfrak{h}$ ) 包含在 $\mathfrak{g}^{0}$ 的中心中（ $\S 4$，练习 8 ( $a$ )）。）

## 解答

若 $\mathfrak g$ 特征幂零，则 $\mathfrak D$ 在 $\mathfrak g$ 上由幂零算子组成，故由 Engel 定理它幂零。一维交换代数有恒等导子，所以不具特征幂零性。零代数按定义特征幂零，故题面的维数条件在零维须单独处理。

设 $\dim\mathfrak g>1$ 且 $\mathfrak D$ 幂零。由于导子空间是有限线性方程组的解空间，扩域后等于标量扩张，幂零性可经扩域得出或下降。故可在代数闭包上证明。对 $\mathfrak D$ 在 $\mathfrak g$ 上的自然表示用第 12 题，得 $\mathfrak g=\bigoplus_\lambda\mathfrak g^\lambda$。每项在所有导子、特别是在内导子下稳定，故为理想。对任一 $D$，Leibniz 法则表明 $D-(\lambda+\mu)(D)I$ 在 $[\mathfrak g^\lambda,\mathfrak g^\mu]$ 上的迭代为分别作用 $D-\lambda(D)I,\ D-\mu(D)I$ 的二项展开，足够高次即为零。所以 $[\mathfrak g^\lambda,\mathfrak g^\mu]\subseteq\mathfrak g^{\lambda+\mu}$。不同理想分量互相交换，同一非零权分量的自括号同时落在 $\mathfrak g^\lambda$ 和 $\mathfrak g^{2\lambda}$，故为零。

于是 $\mathfrak g=\mathfrak g^0\times\mathfrak h$，其中 $\mathfrak h$ 交换。若 $\dim\mathfrak h\ge2$，把 $\mathfrak{gl}(\mathfrak h)$ 延零可嵌入 $\mathfrak D$，但 $\mathfrak{gl}(\mathfrak h)$ 有非幂零的伴随作用，矛盾。若 $\dim\mathfrak h=1$，则 $\mathfrak g^0\ne0$；其每个内导子按零权定义都幂零，故 $\mathfrak g^0$ 幂零、中心非零。令 $P$ 为投影到 $\mathfrak h$ 的导子，并取非零导子 $Q:\mathfrak h\to Z(\mathfrak g^0)$，在 $\mathfrak g^0$ 上延零。此时 $[P,Q]=-Q$，又与 $\mathfrak D$ 幂零矛盾。因此 $\mathfrak h=0$，所有导子在 $\mathfrak g$ 上均幂零。

---
