## 题面

**第 11 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

设 $\mathfrak{a} = \prod \mathfrak{a}_i$ 是半单李代数的有限积。$\mathfrak{q}$ 是 $\mathfrak{a}$ 的子代数，且它是抛物（分别为 Borel）子代数，当且仅当它形如 $\mathfrak{q} = \prod \mathfrak{q}_i$，其中对于所有 $i$，$\mathfrak{q}_i$ 是 $\mathfrak{a}_i$ 的抛物（分别为 Borel）子代数。

## 解答

先过到代数闭包。Borel 的各投影可解，分别包含于各因子的 Borel；这些 Borel 的积亦可解，极大性给原 Borel 等于该积。反之投影检验极大性，给积必为 Borel。若 $\mathfrak q$ 抛物，它包含这样一个积 Borel，进而包含各因子 Cartan 的直和。对它做根分解，所有根空间各落在单独一个因子，零权空间已完整包含。因此 $\mathfrak q$ 是各交 $\mathfrak q_i=\mathfrak q\cap\mathfrak a_i$ 的积，各交包含相应 Borel，故抛物。反向包含积 Borel 即可。最后取交与有限直和和扩标量相容，故上述描述在原域仍成立。

---
