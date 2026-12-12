## 题面

**第 4 题**

**(a)** 证明环 ，其$\mathbf{A} = \mathbf{Q}[\mathbf{X},\mathbf{Y}] / p$$p$中 p 是$\mathbf{X}^2 +\mathbf{Y}^2 -1$$\mathbf{Q}[\mathbf{X},\mathbf{Y}]$ $x$$\mathbf{X}$$\mathbf{A}$$x$$\mathbf{A}$$\mathbf{A}x$$\mathbf{A}$ 中由  生成的主理想，是一个非因子分解的 Krull 整环（若 x 是  在  中的像，证明 x 是  的极端元，但  不是  的极大理想）。

**(b)** 证明环 $\mathbf{A} \otimes_{\mathbf{Q}} \mathbf{Q}(i)$ 是因子分解整环（证明该环同构于 $\mathbf{Q}(i) [X, Y]$ 除以主理想（ $XY - 1$ ）所得的商；与习题 3 (b) 比较）。

## 解答

记 $A=\mathbf Q[x,y]$，其中 $x^2+y^2=1$。$1-X^2$ 在 $\mathbf Q(X)$ 中有奇数阶零点，故非平方，确定的圆锥曲线坐标环是整环。定义方程的两个偏导数不会同时在曲线上为零，故 $A$ 是一维正则整环，从而是 Dedekind 环和 Krull 环。

**(a)** 扩域到 $k=\mathbf Q(i)$，置 $t=x+iy$，则 $t^{-1}=x-iy$，且 $A\otimes_{\mathbf Q}k=k[t,t^{-1}]$。其中 $x=(t+t^{-1})/2$ 有两个简单素因子 $t-i,t+i$。若 $x$ 在 $A$ 中有非平凡分解，两个因子在扩域后仍非单位（由忠实平坦性），所以其中一个在 Laurent 环中形如 $c t^m(t\pm i)$。共轭作用满足 $\sigma(i)=-i$、$\sigma(t)=t^{-1}$，把 $t\pm i$ 各变为非零常数乘 $t^{-1}(t\pm i)$。这个因子若为共轭所固定，就须有 $m=-m-1$，不可能。因此 $x$ 不可约。可是 $A/(x)=\mathbf Q[Y]/(Y^2-1)$ 有零因子，故 $x$ 不是素元，$A$ 不是唯一分解整环。

**(b)** 上面的 Laurent 环是单变量多项式环的局部化，故是唯一分解整环。习题 3 的分次下降判据在此没有给定的正分次，因为定义式有非零常数项。

---
