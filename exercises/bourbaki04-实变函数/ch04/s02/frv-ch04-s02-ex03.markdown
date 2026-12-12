## 题面

给定两个矩阵

$$
A = \left( \begin{array}{c c} 0 & 1 \\ 0 & 0 \end{array} \right), \qquad \qquad B = \left( \begin{array}{c c} 0 & 0 \\ 1 & 0 \end{array} \right)
$$

证明 $\exp(A+B)\neq\exp(A)\exp(B)$ 。

## 解答

有 $A^2=B^2=0$、$(A+B)^2=I$。因此
$$
\exp A\,\exp B=\begin{pmatrix}2&1\\1&1\end{pmatrix},\qquad
\exp(A+B)=\begin{pmatrix}\cosh1&\sinh1\\\sinh1&\cosh1\end{pmatrix}.
$$
右矩阵的两个对角元相等，左矩阵的两个对角元不同。

---
