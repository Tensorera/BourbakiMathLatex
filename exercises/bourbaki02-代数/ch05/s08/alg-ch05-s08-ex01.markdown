## 题面

设 $\mathbf{K}$ 是一个交换环， $f(\mathbf{X})$ 是 $\mathbf{K}[\mathbf{X}]$ 中的一个首一多项式， $\mathbf{A}$ 是 K-代数 $\mathbf{K}[\mathbf{X}] / (f)$ ，且 $x$ 是 $\mathbf{X}$ 在 $\mathbf{A}$ 中的剩余类。对于每个 $a \in \mathbf{K}$ 我们有 $f(a) = \mathrm{N}_{\mathrm{A} / \mathrm{K}}(a - x)$ .

## 解答

若 $f$ 的次数为 $d\ge1$，则 $A$ 在 $K$ 上自由，基为 $1,x,\ldots,x^{d-1}$。乘 $x$ 的矩阵是由 $f$ 的系数给出的伴随矩阵，其特征多项式是 $f$，可直接对 $TI-M_x$ 展开验证。乘 $a-x$ 的矩阵为 $aI-M_x$，故其行列式即 $f(a)$。若 $f=1$，所涉自由模秩为零，两边都是 $1$。

---
