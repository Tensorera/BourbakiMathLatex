## 题面

**第 5 题**

设 E 是由迹为零的 2 行 2 列厄米复矩阵组成的实向量空间. 对所有 $s \in \mathbf{SU}(2, \mathbf{C})$, 定义 E 的自同构 $\rho(s)$, 使 $\rho(s)(m) = sms^*$ . 将元素

$$
\left( \begin{array}{c c} x & y + i z \\ y - i z & - x \end{array} \right)
$$

与  中的元素 $(x,y,z)$ 对应. 仿照练习 3 的方法, 证明 $R^{3}$$\rho$ 是从实李群 $\mathbf{SU}(2,\mathbf{C})$ 到实李群 $\mathbf{SO}(3,\mathbf{R})$ 的满射态射, 核为 $\{I,-I\}$, 并且 $\mathbf{SO}(3,\mathbf{R})$ 同构于 $\mathbf{SU}(2,\mathbf{C})/\{I,-I\}$

## 解答

若 $s\in\mathrm{SU}(2)$，共轭 $m\mapsto sms^{-1}$ 保持厄米性与迹，也保持行列式；而在给定坐标中 $-\det m=x^2+y^2+z^2$。这给出到 $\mathrm O(3,\mathbb R)$ 的解析群态射。$\mathrm{SU}(2)$ 由矩阵 $\begin{pmatrix}a&-\bar b\\ b&\bar a\end{pmatrix}$、$|a|^2+|b|^2=1$ 参数化，故连通，像的行列式恒为 $+1$。若 $s$ 在核中，它与每个无迹厄米矩阵交换，因这些矩阵连同 $I$ 的复线性张成是全矩阵代数，$s$ 必为标量，故为 $\pm I$。

两李群都是实三维的，离散核使切映射单射，因此为同构，像是 $\mathrm{SO}(3,\mathbb R)$ 的开子群。该群连通，例如每个旋转都可沿其旋转轴将角度连续缩到零，故像是全群。取商后为双射局部解析同构，得到所述同构。

---
