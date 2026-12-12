## 题面

设 E 与 F 是两个实 Hilbert 空间。

**a)** 证明存在一个连续线性映射 $\varphi$（$\mathbf{E} \otimes_2 \mathbf{F}$ 到 $\mathcal{L}(\mathbf{E}; \mathbf{F})$ 中的），它由下列条件刻画：$\varphi(x \otimes y)(x') = (x|x') \cdot y$（对 $x, x'$（$\mathbf{E}$ 中的）与 $y$（$\mathbf{F}$ 中的））。证明 $\varphi$ 的范数为 1，且 $\varphi(\mathbf{E} \otimes \mathbf{F})$ 是 $\mathbf{E}$ 到 $\mathbf{F}$ 中的有限秩连续线性映射所成的集合。

**b)** 证明 $\varphi$ 是 $E \otimes_2 F$ 到 E 到 F 中的 Hilbert--Schmidt 线性映射所成的集合 HS (E, F) 上的一个双射（利用 Exer. 8 c) 与 Prop. 3）。给 HS (E, F) 赋以从 $E \otimes_2 F$ 的 Hilbert 空间结构借助双射 $\varphi$ 导出的结构；相应的范数记作 $\|u\|_2$。设 $u \in \mathrm{HS}(E, F)$；定义 E 上的正二次型 $Q_u$ 与 H 如下：$Q_u(x) = \|u(x)\|^2$ 与 $H(x) = \|x\|^2$。证明 $\|u\|_2^2 = \operatorname{Tr}(Q_u / H)$。

**c)** 设 $\mathbf{E}_1$ 与 $\mathbf{F}_1$ 是两个实 Hilbert 空间，$u: \mathbf{E}_1 \to \mathbf{E}$、$v: \mathbf{F} \to \mathbf{F}_1$ 是连续线性映射。设 $\varphi_1$ 是 $\mathbf{E}_1 \otimes_2 \mathbf{F}_1$ 到 $\mathrm{HS}(\mathbf{E}_1, \mathbf{F}_1)$ 上的按类似于 $\varphi$ 的方式定义的同构。证明 $v \circ \varphi(t) \circ u = \varphi_1((u^* \otimes v)(t))$ 对所有 $t \in \mathbf{E} \otimes_2 \mathbf{F}$ 成立。由此推出，对每个 Hilbert-Schmidt 映射 $w$（$\mathbf{E}$ 到 $\mathbf{F}$ 中的），线性映射 $v \circ w \circ u$（$\mathbf{E}_1$ 到 $\mathbf{F}_1$ 中的）是 Hilbert-Schmidt 的，且 $\|v \circ w \circ u\|_2 \leqslant \|v\| \cdot \|w\|_2 \cdot \|u\|$。

## 解答

**a)** 对简单张量按题给公式定义秩一算子，双线性给出代数张量积上的线性映射。对任意有限张量，用第一因子上的有限标准正交族写成 $t=\sum_i e_i\otimes y_i$，则
\[
\|\varphi(t)x'\|
=\left\|\sum_i(e_i|x')y_i\right\|
\le\|x'\|\Bigl(\sum_i\|y_i\|^2\Bigr)^{1/2}
=\|x'\|\|t\|.
\]
故可唯一延拓。若 $E,F$ 非零，在单位简单张量上取 $x'=e$（其第一因子），知范数为 1。若某个空间为零，映射范数是 0，题面范数为 1 的断言应加非零假设。代数张量的像显然有限秩；反之，取有限秩算子 $w$ 的像空间标准正交基 $(y_j)$，Riesz 定理给 $w(x)=\sum_j(w^*y_j|x)y_j$，所以它来自有限张量。

**b)** 取标准正交基 $(e_i),(f_j)$。由习题 8 c)，$t=\sum_{i,j}c_{ij}e_i\otimes f_j$ 且 $\|t\|^2=\sum_{i,j}|c_{ij}|^2$。由 **a)** 及连续性，$\varphi(t)$ 的矩阵系数正是 $c_{ij}$，所以单射；附录命题 3 给
\[
\operatorname{Tr}(Q_{\varphi(t)}/H)
=\sum_{i,j}|c_{ij}|^2=\|t\|^2.
\]
反过来，任一 Hilbert–Schmidt 算子的矩阵平方可和，故这些系数定义唯一 $t$，矩阵一致即算子一致。这给出双射及所求范数公式。

**c)** 对纯张量 $x\otimes y$ 及 $x'\in E_1$，
\[
v\varphi(x\otimes y)u(x')=(x|ux')\,v(y)=(u^*x|x')\,v(y)
=\varphi_1(u^*x\otimes vy)(x').
\]
两侧对张量都连续，因此等式延拓到完备化。由 **b)** 及习题 8 e)，若 $w=\varphi(t)$，则 $vwu$ 仍为 Hilbert–Schmidt，且
\[
\|vwu\|_2=\|(u^*\otimes_2v)t\|
\le\|u^*\|\,\|v\|\,\|t\|=\|u\|\,\|v\|\,\|w\|_2.
\]

---
