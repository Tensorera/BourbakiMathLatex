## 题面

设 $(\mathbf{A}_i)_{1 \leqslant i \leqslant p}$ 是向量空间 $E$ 中凸子集的有限族；设 $\mathbf{W}_i$ 是由 $\mathbf{A}_i$ 生成的仿射线性流形经平移而得的子空间（$1 \leqslant i \leqslant p$）。若 $\mathbf{W} = \sum_{i=1}^{p} \mathbf{W}_i$，证明：凸集 $\sum_{i=1}^{p} \lambda_i \mathbf{A}_i$（其中诸 $\lambda_i$ 是非零数）所生成的仿射线性流形可由 $\mathbf{W}$ 经平移而得。

## 解答

取 $a_i\in A_i$，置 $a=\sum_i\lambda_i a_i$。平移后的和集为 $\sum_i\lambda_i(A_i-a_i)$，包含 $0$，且显然含于 $W$。固定其余各项为零，可见它包含每个 $\lambda_i(A_i-a_i)$，这些集合线性张成 $W_i$，因为 $\lambda_i\ne0$。因此其线性张成恰为 $W$，原来的仿射包为 $a+W$。

---
