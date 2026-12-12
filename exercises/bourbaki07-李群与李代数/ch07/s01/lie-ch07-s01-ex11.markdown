## 题面

**第 11 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 $\mathfrak{h}$ 为幂零李代数，$V$ 为不缩为 0 的 $\mathfrak{h}$ -模，$\lambda$ 为 $\mathfrak{h}$ 上的函数且 $V = V^{\lambda}(\mathfrak{h})$ 。证明下列性质等价：

**(i)** $\lambda$ 是 $\mathfrak{h}$ 上的线性形式，在 $[\mathfrak{h},\mathfrak{h}]$ 上为零。

**(ii)** 存在 $\mathrm{V}$ 的一组基，使得由 $\mathfrak{h}$ 的元素所定义的自同态关于这组基都是三角形的。

（为证 (i) $\Longrightarrow$ (ii)，对 $\mathfrak{h}$ -模 $\mathcal{L}(\mathrm{W}_{\lambda},\mathrm{V})$ 应用 Engel 定理，其中 $\mathrm{W}$ 是 1 维 $\mathfrak{h}$ -模，由 $\lambda$ 所定义。）

当 k 的特征为 0 时，性质 (i) 与 (ii) 成立（命题 9）。

## 解答

**(i)⇒(ii)** 若 $\lambda$ 是消去导出代数的线性形式，则 $x\mapsto x_V-\lambda(x)I$ 是李表示，而且每个算子因 $V=V^\lambda$ 而幂零。Engel 定理给出共同的严格三角基，在此基中加回标量后仍三角。

**(ii)⇒(i)** 若有共同三角基，在每个固定对角位置，读出的数是 $x$ 的线性形式，并且对任何交换子为零，因为三角矩阵交换子的对角为零。因每个 $x$ 在 $V$ 上仅有本征值 $\lambda(x)$，这一线性形式恰是 $\lambda$。

在特征零，$\lambda(x)=\operatorname{Tr}(x_V)/\dim V$，自动线性并消去导出代数，故两条件成立。

---
