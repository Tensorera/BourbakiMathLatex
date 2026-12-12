## 题面

**第 4 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

假设 k 的特征为零。设 $\mathfrak{g} = \mathfrak{sl}(3, k)$ ，并用 a 表示由特征值为 1、-1、0 的对角矩阵生成的 g 的子代数。证明 a 在 g 中是约化的，a 在 g 中的交换子 m 由迹为零的对角矩阵组成，且 m 在 g 中的交换子等于 m，从而异于 a（参见第 5 节的注）。

## 解答

令 $H=\operatorname{diag}(1,-1,0)$，则 $\mathfrak a=kH$。对标准矩阵单位，$[H,E_{ij}]=(H_{ii}-H_{jj})E_{ij}$。因此 $\operatorname{ad}H$ 可对角化，限制表示半单，$\mathfrak a$ 在 $\mathfrak g$ 中约化。因为三对角项互异，中心化 $H$ 的迹零矩阵恰是迹零对角矩阵，即 $\mathfrak m$。又 $\mathfrak m$ 包含 $H$，故其中心化子包含在 $\mathfrak m$ 中；$\mathfrak m$ 自身交换，得相等。它二维，故不同于一维的 $\mathfrak a$。

---
