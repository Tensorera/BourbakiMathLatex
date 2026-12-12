## 题面

**第 14 题**

第 6 节的约定除非另有说明均有效。

设 X 为 $\mathfrak{gl}(n, \mathbf{K})$ 中的幂零矩阵。证明在 $\mathfrak{gl}(n, \mathbf{K})$ 中存在另外两个矩阵 Y、H，使得 $[H, X] = X$、$[H, Y] = -Y$、$[X, Y] = H$。（对 n 作归纳，利用 X 的 Jordan 标准形；于是归结为 $X = E_{12} + E_{23} + \cdots + E_{n-1,n}$ 的情形；然后取 Y 为诸 $E_{k,k-1}$ 的线性组合，H 为诸 $E_{jj'}$ 的线性组合。）

## 解答

按 Jordan 块分别构造后取分块直和即可。若 $X$ 是大小 $m$ 的标准幂零块，令
$$
H=\operatorname{diag}\bigl((m+1-2i)/2\bigr)_{i=1}^m,\qquad
Y=\sum_{i=1}^{m-1}\frac{i(m-i)}2E_{i+1,i}.
$$
相邻的两个 $H$ 对角项之差为 $1$，立即给出 $[H,X]=X,\ [H,Y]=-Y$。若 $c_i=i(m-i)/2$，并补 $c_0=c_m=0$，则交换子 $[X,Y]$ 的第 $i$ 项为 $c_i-c_{i-1}=(m+1-2i)/2$，即 $H$。

---
