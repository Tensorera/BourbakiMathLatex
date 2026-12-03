## 题面

我们假设第 3 小节的诸条件成立。设 u 是 E 的一个埃尔米特自同态，$\prod_{i=1}^{n}(X-\lambda_{i})$ 是它的特征多项式的线性因式分解；我们假设 $\lambda_{i}\geqslant\lambda_{i+1}$（$1\leqslant i\leqslant n-1$）。

a) 证明 K 中的特征值 $\lambda_{i}$ 中最大者（相应地，最小者）等于 $\Phi(u(x), x)$ 的值中最大者（相应地，最小者），这里 $x$ 遍历由这样的 $x \in E$ 所成的集合：$\Phi(x, x) = 1$。（直接论证，或者化归到 A = K(i) 的情形后应用习题 16 c)（ $\S$ 3 习题 4）。）

b) 设 $\Psi_{\mathrm{v}}$ 是埃尔米特型 $\Psi$（与 $u$ 相伴的）在 E 的一个向量子空间 V 上的限制，$u_{\mathrm{v}}$ 是与 $\Psi_{\mathrm{v}}$ 相伴的 V 的埃尔米特自同态。证明 $\lambda_{k}$ 是诸 $u_{\mathrm{v}}$（当 V 遍历 E 的维数为 $n - k + 1$ 的向量子空间所成之集时）的最大特征值中最小的一个（利用命题 5）。

## 解答

**a)** 取标准正交特征基，$u(e_j)=\lambda_j e_j$。任一单位向量 $x=\sum_j\xi_j e_j$ 给出
$$
\Phi(u(x),x)=\sum_j|\xi_j|^2\lambda_j,\qquad \sum_j|\xi_j|^2=1.
$$
这在 $\lambda_n,\lambda_1$ 之间，且两端在相应基向量上达到。

**b)** $u_V$ 即 $u$ 到 $V$ 上的正交压缩，其最大特征值由 a) 是 $V$ 上的最大单位二次值。任取 $\dim V=n-k+1$，它必与前 $k$ 个特征向量的线性包非平凡相交。在交中取单位向量，其二次值至少为 $\lambda_k$，所以各最大值均至少为 $\lambda_k$。另一方面取 $V=\langle e_k,\ldots,e_n\rangle$，最大值正好为 $\lambda_k$。这给出所求最小值，并且达到。

---
