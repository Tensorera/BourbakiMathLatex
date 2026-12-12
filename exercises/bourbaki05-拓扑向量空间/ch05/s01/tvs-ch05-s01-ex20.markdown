## 题面

设 $\mathbf{E}$ 是实有限维向量空间，$\phi$ 是从 $\mathbf{E}$ 到其对偶 $\mathbf{E}^*$ 上的双射线性映射。设 $\mathbf{A}$ 是 $\mathbf{E}$ 中的对称紧凸集，以 0 为内点；假设对每个 $x$（在 $\mathbf{A}$ 的边界上），方程为 $\langle y - x, \phi(x) \rangle = 0$ 的超平面是 $\mathbf{A}$ 的支撑超平面。

**a)** 设 $f(x) = |\langle x, \phi(x) \rangle|$，并设 $a$ 是 $A$ 的一个边界点，$f(x)$ 在该点处达到其极小。证明：对每个点 $b$（满足 $\langle b, \phi(a) \rangle = 0$），我们也有 $\langle a, \phi(b) \rangle = 0$。（注意 $\langle x, \phi(x) \rangle \neq 0$（对 $x \neq 0$），故可设 $f(x) = \langle x, \phi(x) \rangle \geqslant 0$；利用如下事实：$A$ 在点 $a$ 处的每个支撑超平面也是由 $f(x) \leqslant f(a)$ 所定义的集的支撑超平面。）

**b)** 证明 $(x, y) \mapsto \langle x, \phi(y) \rangle$ 是对称双线性型，且 A 与由所有点 $x$（满足 $f(x) \leqslant \gamma$，其中 $\gamma$ 为适当常数）所组成的集恒同。（对 E 的维数用归纳法论证；用 $a$ ) 的记号，考虑方程为 $\langle x, \phi(a) \rangle = 0$ 的超平面。）

## 解答

写 $B(x,y)=\langle x,\phi(y)\rangle$。对每个非零 $x$，缩放到边界，其支撑超平面不能含内部点 $0$，故 $B(x,x)\ne0$。在实维数至少 $2$ 时由单位方向球的连通性、维数 $1$ 时由偶性，知符号一致；可整体变号使 $f(x)=B(x,x)>0$（$x\ne0$）。

**a)** 由 $a$ 的极小性和沿射线的二次齐次性，椭球 $\{f\le f(a)\}$ 含于 $A$，并在 $a$ 接触。因此 $B(b,a)=0$ 所给的切方向也切于此椭球。在 $a+tb$ 对 $f$ 求导，得 $B(a,b)+B(b,a)=0$，故 $B(a,b)=0$。

**b)** 对 $H=\{x:B(x,a)=0\}$，$A\cap H$ 仍满足假设：相对边界点是原边界点，限制后的支撑泛函非零（在该点取正值）。$B|_{H\times H}$ 的对角正，故对应映射可逆。由维数归纳，它对称；a) 中的交叉项都为零，所以 $B$ 在全空间对称。

现在用 $B$ 作为 Euclid 内积。记单位方向 $u$ 上边界的半径为 $r(u)>0$。若 $u,v$ 夹角 $\theta<\pi/2$，利用两个边界点的支撑不等式得 $r(v)\cos\theta\le r(u)$、$r(u)\cos\theta\le r(v)$。所以 $|\log r(u)-\log r(v)|\le-\log\cos\theta=O(\theta^2)$。在连接两方向的圆弧等分成 $m$ 段并求和，令 $m\to\infty$ 得半径相同；维数 $1$ 由对称性亦成立。故 $A$ 是某个 $\{f\le\gamma\}$。

---
