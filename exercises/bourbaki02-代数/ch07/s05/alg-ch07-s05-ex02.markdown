## 题面

本节中的所有域，除非另有明确说明，均为交换域。

a) 证明域 K 上的每个方阵都相似于其转置（化归到 Jordan 矩阵的情形）。

b) 证明在有理整数环 $\mathbf{Z}$ 上，矩阵 $\begin{pmatrix} 8 & 2 \\ 0 & 1 \end{pmatrix}$ 不相似于其转置。

c) 设 $u$ 是域 $\mathbf{K}$ 上有限维向量空间的一个自同态。则每个特征值 $\lambda$ （属于 $u$ ）也是转置自同态 $^t u$ （属于 $E^*$ ）的特征值。此外，若 $\lambda$ 与 $\mu$ 是 $u$ 的两个不同的特征值，$x$ 是 $u$ 的对应于 $\lambda$ 的特征向量，且 $y^*$ 是 $^t u$ 的对应于 $\mu$ 的特征向量，则 $\langle x, y^* \rangle = 0$ 。

## 解答

a) 对矩阵 $A$，$XI-A$ 及其转置的各阶子式集合相同（相应子式的行列式不变），故其 Smith 不变因子相同。$XI-A$ 的余核就是 $K^n$ 上令 $X$ 作用为 $A$ 所得的 $K[X]$-模。因此 $A$ 与 $A^t$ 定义同构的模，即相似。这个论证也涵盖特征多项式不分裂的情形。

b) 令 $S=\left(\begin{smallmatrix}a&b\\c&d\end{smallmatrix}\right)$。方程 $SA=A^tS$ 给出 $b=c$ 及 $2a=7b$，故 $a=7k,b=c=2k$，$\det S=k(7d-4k)$。若该行列式是 $\pm1$，则 $k=\pm1$，但 $7d-4k$ 模 $7$ 等于 $3$ 或 $4$，不可能是 $\pm1$。

c) 转置有相同的特征多项式，故特征值相同。此外 $(\lambda-\mu)\langle x,y^*\rangle=\langle ux,y^*\rangle-\langle x,u^t y^*\rangle=0$，故二者配对为零。

---
