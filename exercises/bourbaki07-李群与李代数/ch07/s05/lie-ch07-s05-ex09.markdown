## 题面

**第 9 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 $\mathfrak{g}$ 是 $\mathfrak{gl}(\mathrm{V})$ 的李子代数。证明 §3 习题 16 的条件 (i)、(ii)、(iii) 等价于：

**(v)** $\mathfrak{g}$ 可分解，且与 $\mathfrak{g} / \mathfrak{n}_{\mathrm{V}}(\mathfrak{g})$ 有相同的秩。

（若 $\mathfrak{h}$ 是 $\mathfrak{g}$ 的嘉当子代数，则条件“$\mathfrak{g}$ 与 $\mathfrak{g}/\mathfrak{n}_{\mathrm{V}}(\mathfrak{g})$ 有相同的秩”等价于说 $\mathfrak{h} \cap \mathfrak{n}_{\mathrm{V}}(\mathfrak{g}) = 0$ ，即 $\mathfrak{h}$ 没有 $\neq 0$ 的幂零元素（参见 §2 习题 14）。推出 (i) 与 (v) 等价。）

## 解答

令 $\mathfrak h$ 为 $\mathfrak g$ 的 Cartan 子代数，$\mathfrak n=\mathfrak n_V(\mathfrak g)$。其在 $\mathfrak g/\mathfrak n$ 中的像是 Cartan 子代数。因此比较 Cartan 子代数的维数可知，两个秩相等当且仅当 $\mathfrak h\cap\mathfrak n=0$。又由 §2 第 14 题，这个交恰是 $\mathfrak h$ 中由幂零矩阵组成的部分。

若（i）成立，则 $\mathfrak h$ 可分解，由本节定理 2，$\mathfrak g$ 可分解。且 $\mathfrak h$ 无非零幂零矩阵，故秩相等，得到（v）。反过来，若（v）成立，$\mathfrak h$ 可分解（命题 3 推论 2），但其中无非零幂零矩阵，所以每个元素的幂零分量为零。于是各元素都是半单矩阵，其交换子作用在幂零代数 $\mathfrak h$ 上既半单又幂零，故为零，证明（i）。再用 §3 第 16 题的等价性。

---
