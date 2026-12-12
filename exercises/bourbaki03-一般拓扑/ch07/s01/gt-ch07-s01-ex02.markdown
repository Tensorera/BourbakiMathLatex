## 题面

设 G 是 $R^{n}$ 的一个离散子群。若 G 是两个子群 H 与 K 的直和，则由 H 与 K 生成的向量子空间的交仅由 o 组成，因而 G 的秩等于 H 与 K 的秩之和（注意，对 $R^{n}$ 的每个离散子群 G，由 G 生成的 $R^{n}$ 的向量子空间典范地同构于 $G \otimes_{Z} R$ ）。

## 解答

以第 1 题的自由格基表示 $G$，可见自然映射
\[
G\otimes_{\mathbf Z}\mathbf R\longrightarrow\operatorname{span}_{\mathbf R}G,\qquad g\otimes t\longmapsto tg
\]
为同构，同样适用于离散子群 $H,K$。又因张量与直和交换，$G=H\oplus K$ 给出左边为两相应张量空间的直和。通过上述相容的自然同构，得到 $\operatorname{span}H$ 与 $\operatorname{span}K$ 的交为零，且秩相加。

---
