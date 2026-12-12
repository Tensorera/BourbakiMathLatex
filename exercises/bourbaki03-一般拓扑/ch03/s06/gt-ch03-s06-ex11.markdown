## 题面

¶ a) 有单位元的拓扑环称为 Gelfand 环，如果 A* 在 A 中是开的，并且 A 的拓扑在 A* 上诱导的拓扑与 A* 的乘法群结构相容。每个豪斯多夫拓扑除环都是 Gelfand 环[参看习题 20 e)]。

b) 试证：若 A 是 Gelfand 环，则每个赋有乘积拓扑的矩阵环 $\mathbf{M}_{n}(\mathbf{A})$ （乘积拓扑取在 $A^{n^{2}}$ 上）也是 Gelfand 环。（对 n 用归纳法证明。）

## 解答

**(a)** 对豪斯多夫拓扑除环，\(A^\ast=A\setminus\{0\}\) 是开集，而乘法和取逆在其上连续，这是拓扑除环的定义，故它是 Gelfand 环。

**(b)** 归纳于 \(n\)，\(n=1\) 已知。把矩阵写为
\[
 X=\begin{pmatrix}a&b\\c&D\end{pmatrix}.
\]
在恒等矩阵的一个邻域中，\(a\) 可逆并且 \(a\mapsto a^{-1}\) 连续。Schur 补 \(S=D-ca^{-1}b\) 连续，且在恒等矩阵处为 \(I_{n-1}\)。再缩小邻域，按归纳假设 \(S\) 可逆且 \(S^{-1}\) 连续。分解
\[
 X=\begin{pmatrix}1&0\\ca^{-1}&I\end{pmatrix}
   \begin{pmatrix}a&0\\0&S\end{pmatrix}
   \begin{pmatrix}1&a^{-1}b\\0&I\end{pmatrix}
\]
给出逆矩阵并表明其在该邻域连续。乘以固定可逆矩阵可把这一结论平移到任一可逆矩阵，故单位群开且取逆连续。

---
