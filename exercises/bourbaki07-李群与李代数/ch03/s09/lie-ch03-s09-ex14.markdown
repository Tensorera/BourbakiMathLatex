## 题面

**第 14 题**

**(a)** 令 $\mathbf{G} = \mathbf{GL}(n, \mathbf{C})$. 证明 $\exp_{\mathbf{G}}$ 是满射. (使用《谱理论》第 I 章 § 4 第 8 号的全纯函数演算.)

**(b)** 令 $\mathbf{G}' = \mathbf{SL}(2, \mathbf{C})$. 证明若 $\sigma \in \mathbf{C}^*$, 则元素 $\left( \begin{array}{cc} -1 & \sigma \\ 0 & -1 \end{array} \right)$

$G'$ 不属于 $\exp_{G'}$ 的像.

## 解答

**(a)** 任意可逆复矩阵可作 Jordan 分解。对一个块 $\lambda I+N$，其中 $\lambda\ne0$ 且 $N$ 幂零，选一个 $\log\lambda$，令
$$
X=(\log\lambda)I+\sum_{j\ge1}(-1)^{j-1}(N/\lambda)^j/j.
$$
这和为有限和，由幂零级数的指数与对数互逆，$e^X=\lambda I+N$。对各块取直和再共轭回去，即得每个可逆复矩阵的对数。

**(b)** 若 $e^X=-I+\sigma E_{12}$ 且 $X$ 迹零，则 $X$ 与自己的指数交换，故与 $E_{12}$ 交换。直接求其中心化子，$X=aI+bE_{12}$。迹零给 $a=0$，此时其指数为 $I+bE_{12}$，对角线为 $1$，不可能是所给矩阵。

---
