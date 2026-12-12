## 题面

设 X, Y 是两个局部紧空间，$\mu$ 是 X 上的一个有界测度，$\nu$ 是 Y 上的一个有界测度，于是 $\mu \otimes \nu$ 是 $X \times Y$ 上的一个有界测度。试证：对每个函数 $f \in \mathcal{C}^{0}(X \times Y; \mathbf{C})$，函数 $x \mapsto \int f(x, y) d\nu(y)$ 属于 $\mathcal{C}^{0}(X; \mathbf{C})$，并且

$$
\int f (x, y) d \mu (x) d \nu (y) = \int d \mu (x) \int f (x, y) d \nu (y).
$$

## 解答

先设 $f\in C_c(X\times Y)$。其支集的两投影为紧集 $K,L$。对固定 $x_0$，在一个紧邻域与 $L$ 的乘积上用连续性和 $L$ 紧，得 $f(x,\cdot)|_L$ 关于 $x$ 在 $x_0$ 处以上确界范数连续。故 $x\mapsto\int f(x,y)\,d\nu(y)$ 连续，且在 $X\setminus K$ 为零，属于 $C_c(X)$。此时积分恒等式由积测度的紧支集测试公式（第 III 章 §4）成立。

任意 $C^0(X\times Y)$ 函数可由 $C_c$ 函数一致逼近。积分算子从乘积函数到 $X$ 上函数的上确界算子范数至多 $\|\nu\|$，所以切片积分函数是上述 $C_c(X)$ 函数的一致极限，属于 $C^0(X)$。因 $\mu,\nu,\mu\otimes\nu$ 有界，两个积分式都在一致极限下连续，故所求等式保持。

---
