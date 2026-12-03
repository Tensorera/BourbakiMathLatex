## 题面

设 A 是一个环。

(a) 将 $a \in A$ 对应于左位似 $x \mapsto ax$ 的映射是 A 到 A 的加法群的与诸右位似交换的自同态环上的一个同构。

(b) 设 M 为 A 的四个元素组成的序列 $(a, b, c, d)$ 的集合，这些序列可以表示成表格或矩阵 $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ 的形式。对 M 的每个元素 $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$ ，我们使映射 $(x, y) \mapsto (ax + by, cx + dy)$ 与之对应，它是 $\mathbf{A} \times \mathbf{A}$

到其自身的映射。证明由此得到 M 到与运算 $(x, y) \mapsto (xr, yr)$ （对所有 $r \in A$）交换的交换群 A × A 的自同态环 B 上的一个双射。此后将 M 与环 B 等同。计算两个矩阵的乘积。

(c) 证明子集 $\mathbf{T}$ ——由 $\mathbf{M}$ 中形如 $\begin{pmatrix} a & b \\ 0 & c \end{pmatrix}$ 的矩阵组成——是 $\mathbf{M}$ 的一个使子群 $\mathbf{A} \times 0$ 在 $\mathbf{A} \times \mathbf{A}$ 中保持稳定的子环。

映射 $\begin{pmatrix} a & b \\ 0 & c \end{pmatrix} \mapsto a$ 与 $\begin{pmatrix} a & b \\ 0 & c \end{pmatrix} \mapsto c$ 是 T 到 A 中的同态；设 $a$ 与 $b$ 为它们的核。证明 $a + b = T$ ，$ab = \{0\}$ ，且 $ba = b \cap a$ $\neq \{0\}$ （若 $A \neq \{0\}$ ；参见第 9 号，命题 6）。

(d) 若 $\mathbf{A} = \mathbf{Z} / 2\mathbf{Z}$ ，则 $\mathbf{T}$ 不是交换的，但 $\mathbf{T}$ 的可逆元素的乘法群是交换的。

## 解答

**(a)** 左乘 $a$ 是加法自同态且与每个右乘 $r$ 交换，由乘法结合律可见。反过来，若加法自同态 $f$ 与所有右乘交换，则 $f(x)=f(1\cdot x)=f(1)x$，故它恰为 $f(1)$ 的左乘。这个对应保持加法和单位元，而复合左乘 $a$ 与左乘 $b$ 得左乘 $ab$，所以是环同构。

**(b)** 右乘按坐标定义。若加法自同态 $f$ 与所有此类右乘交换，记 $f(1,0)=(a,c)$、$f(0,1)=(b,d)$，则
$$
f(x,y)= f(1,0)x+f(0,1)y=(ax+by,cx+dy).
$$
反向，每个这样的映射都保持加法，并由结合律与各右乘交换。故矩阵与自同态一一对应。由复合计算，若第二个矩阵各项记为 $a',b',c',d'$，则乘积为
$$
\begin{pmatrix}
aa'+bc' & ab'+bd'\\
ca'+dc' & cb'+dd'
\end{pmatrix}.
$$

**(c)** 保持 $A\times0$ 等价于矩阵的左下条目为 $0$。该条件在加、减、复合下稳定，并含单位矩阵，故得到子环 $T$。上三角矩阵的对应对角项在加法下逐项相加、在乘法下逐项相乘，所以两个投影是环同态。其核分别为
$$
\mathfrak a=\left\{\begin{pmatrix}0&b\\0&c\end{pmatrix}\right\},
\qquad
\mathfrak b=\left\{\begin{pmatrix}a&b\\0&0\end{pmatrix}\right\}.
$$
每个上三角矩阵显然是二者各一项之和，而任取 $\mathfrak a$ 中一项左乘 $\mathfrak b$ 中一项都为零。反序的乘积只有右上项可能非零，且每个 $\begin{pmatrix}0&b\\0&0\end{pmatrix}$ 都可写为 $\begin{pmatrix}1&0\\0&0\end{pmatrix}\begin{pmatrix}0&b\\0&0\end{pmatrix}$，两因子依次属于 $\mathfrak b,\mathfrak a$。故 $\mathfrak b\mathfrak a=\mathfrak a\cap\mathfrak b$，且 $A$ 非零时该交非零。

**(d)** 在 $\mathbf F_2$ 上，$E_{11}E_{12}=E_{12}$ 而 $E_{12}E_{11}=0$，所以 $T$ 不交换。可逆矩阵的两个对角项都必须可逆，故都为 $1$。矩阵 $I+bE_{12}$ 确实可逆，且其乘法对应 $\mathbf F_2$ 的加法，因为 $E_{12}^2=0$，所以可逆元群交换。

---
