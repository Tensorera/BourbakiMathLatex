## 题面

**第 3 题**

设 G 是一个紧李群，$\mathfrak{g}$ 是其李代数，$\mathfrak{s}$ 是 $\mathfrak{g}$ 的向量子空间，满足对于 $x, y, z$（它们属于 $\mathfrak{s}$），有 $[x, [y, z]] \in \mathfrak{s}$。令 $\mathcal{L}$ 为 $\mathfrak{g}$ 中包含于 $\mathfrak{s}$ 的交换子代数集合。证明 G 中 $\mathfrak{s}$ 的稳定化子的单位元连通分支在 $\mathcal{L}$ 的极大元素集合上传递地作用（论证如定理 1 的证明）。

## 解答

记 \(H=\{g:\operatorname{Ad}(g)\mathfrak s=\mathfrak s\}\)。它闭，且 \([\mathfrak s,\mathfrak s]\subset L(H)\)：题设和 Jacobi 说明这些括号的伴随作用保持 \(\mathfrak s\)。取一个 \(G\)-不变正定内积。若 \(\mathfrak a\subset\mathfrak s\) 是极大交换子代数，可选 \(x\in\mathfrak a\) 使 \(Z_{\mathfrak g}(x)=Z_{\mathfrak g}(\mathfrak a)\)：\(\operatorname{ad}(\mathfrak a)\) 是交换的斜伴随算子族，在复化上同时对角化，只须避开有限个非零权的核。于是 \(\mathfrak s\) 中中心化 \(x\) 的部分恰为 \(\mathfrak a\)。对另一极大交换子代数 \(\mathfrak b\) 同样选 \(y\)。

在紧 \(H_0\) 上取 \((\operatorname{Ad}(h)x|y)\) 的极大处，置 \(x'=\operatorname{Ad}(h)x\)。对任意 \(z\in L(H)\) 求导得 \(0=([z,x']|y)=(z|[x',y])\)。而 \([x',y]\in[\mathfrak s,\mathfrak s]\subset L(H)\)，故为零。由 \(x'\) 的选取，\(y\in\operatorname{Ad}(h)\mathfrak a\)；这一交换子代数遂包含于 \(\mathfrak s\) 中中心化 \(y\) 的部分 \(\mathfrak b\)。极大性给相等。

---
