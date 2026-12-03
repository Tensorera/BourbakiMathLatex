## 题面

给出一个体 D 上的可逆矩阵 A 的例子，它的转置不可逆；再给出 D 上的一个可逆矩阵 B 的例子，它的转置可逆但满足 $\det^{t}B \neq \det B$（考虑四元数体上的 2 阶方阵）。

## 解答

在 Hamilton 四元数体中取
$$
A=\begin{pmatrix}1&i\\j&k\end{pmatrix},
\qquad
B=\begin{pmatrix}1&i\\j&1+k\end{pmatrix}.
$$
以左上角 $1$ 消元，$A$ 的 Schur 补是 $k-ji=2k$，可逆；$A^t$ 的对应补是 $k-ij=0$，故不可逆。$B$ 与 $B^t$ 的相应补为 $1+2k$ 与 $1$，都可逆。因此 Dieudonné 行列式分别为它们在 $\mathbb H^\times_{\mathrm{ab}}$ 的类。四元数模长是乘法同态，故从阿贝尔化上下降；两补的模长为 $\sqrt5,1$，所以类不同。

---
