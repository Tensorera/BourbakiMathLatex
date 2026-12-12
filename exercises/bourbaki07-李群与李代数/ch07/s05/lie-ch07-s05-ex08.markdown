## 题面

**第 8 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 g 是 $\mathfrak{gl}(V)$ 的李子代数，h 是 g 的嘉当子代数。

**a)** 证明 $e(\mathfrak{g}) = e(\mathfrak{h}) + \mathcal{D}\mathfrak{g} = e(\mathfrak{h}) + \mathfrak{g}$ 。

（注意 $e(\mathfrak{h}) + \mathcal{D}\mathfrak{g}$ 可分解（定理 1 的推论 1），包含 $\mathfrak{g} = \mathfrak{h} + \mathcal{D}\mathfrak{g}$ ，且含于 $e(\mathfrak{g})$ ；故它就是 $e(\mathfrak{g})$ 。）

**b)** 我们有 $e(\mathfrak{h}) \cap \mathfrak{g} = \mathfrak{h}$ （注意 $e(\mathfrak{h}) \cap \mathfrak{g}$ 幂零）。

**c)** 设 $x$ 是 $e(\mathfrak{h})$ 在 $e(\mathfrak{g})$ 中的正规化子的元素。证明 $x \in e(\mathfrak{h})$ 。（写 $x = y + z$ ，其中 $y \in e(\mathfrak{h}), z \in \mathfrak{g}$ ，参见 a)；注意 $[z, \mathfrak{h}] \subset e(\mathfrak{h}) \cap \mathfrak{g} = \mathfrak{h}$ ，故 $z \in \mathfrak{h}$ 。）

$d$ ) 证明 $e(\mathfrak{h})$ 是 $e(\mathfrak{g})$ 的嘉当子代数。

## 解答

**(a)** $\mathfrak h$ 在交换商 $\mathfrak g/\mathcal D\mathfrak g$ 中的像是 Cartan 子代数，所以是全体，故 $\mathfrak g=\mathfrak h+\mathcal D\mathfrak g$。由于 $\mathcal D\mathfrak g$ 是 $e(\mathfrak g)$ 的理想（本节命题 4），而 $e(\mathfrak h)\subseteq e(\mathfrak g)$，二者之和为子代数。两个子代数 $e(\mathfrak h),\mathcal D\mathfrak g$ 都可分解（后者由定理 1 推论 2），所以它们生成的这个和也可分解。它含 $\mathfrak g$，并包含于 $e(\mathfrak g)$，从极小性得到 $e(\mathfrak g)=e(\mathfrak h)+\mathcal D\mathfrak g=e(\mathfrak h)+\mathfrak g$。

**(b)** $e(\mathfrak h)$ 幂零（命题 4 推论 1），故其与 $\mathfrak g$ 的交也幂零。此交包含 $\mathfrak h$，而 $\mathfrak h$ 在其中仍自正规化。幂零代数的唯一 Cartan 子代数是自身，所以交等于 $\mathfrak h$。

**(c)** 由（a）把正规化子元素 $x$ 写成 $y+z$，其中 $y\in e(\mathfrak h),z\in\mathfrak g$。于是 $z$ 也正规化 $e(\mathfrak h)$，并有 $[z,\mathfrak h]\subseteq e(\mathfrak h)\cap\mathfrak g=\mathfrak h$。由 $\mathfrak h$ 在 $\mathfrak g$ 中自正规化得 $z\in\mathfrak h$，故 $x\in e(\mathfrak h)$。

**(d)** $e(\mathfrak h)$ 幂零且由（c）等于其正规化子，所以是 Cartan 子代数。

---
