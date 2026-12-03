## 题面

在与习题7相同的假设下，设 $x \top y = xy + yx$ ；则律 $\top$ 是交换的且关于加法是双重分配的，但一般不是结合的。

(a) 对所有 $x \in \mathbb{E}$ ，证明 $\top^{m+n} x = \left( \begin{array}{c} m \\ \top \end{array} x \right) \top \left( \begin{array}{c} n \\ \top \end{array} x \right)$ 。

(b) 若记 $[x, y, z] = (x \top y) \top z - x \top (y \top z)$ （律 $\top$ 的结合性偏差），证明恒等式

$$
[ x, y, z ] + [ z, y, x ] = 0
$$

$$
[ x, y, z ] + [ y, z, x ] + [ z, x, y ] = 0
$$

$$
[ x \top y, u, z ] = [ u, [ (x \top y), z) ] ]
$$

（记号 $[x, y]$ 含义与习题7中相同）

$$
[ x \top y, u, z ] + [ y \top z, u, x ] + [ z \top x, u, y ] = 0.
$$

## 解答

交换性由 $xy+yx=yx+xy$ 得出。双分配性来自环乘法的双分配性及加法的交换性。

**(a)** 以 $p_r$ 表示 $x$ 在运算 $\top$ 下的第 $r$ 次幂，先按照 $p_1=x$、$p_{r+1}=p_r\top x$ 定义。由环乘法的结合律，以及加法中的整数倍与乘法相容，有
$$
p_r=2^{r-1}x^r\qquad(r\geq1)
$$
（归纳一步是 $p_r x+xp_r=2^rx^{r+1}$）。于是对 $m,n\geq1$，
$$
p_m\top p_n
=2^{m+n-2}(x^m x^n+x^n x^m)
=2^{m+n-1}x^{m+n}=p_{m+n}.
$$
这个公式还保证任何由 $m+n$ 个 $x$ 组成的全括号乘积都有同一个值，因为对最外层运算按两支的因子数递归应用公式即可。

**(b)** 直接展开三元结合子，有
$$
[x,y,z]=yxz+zxy-xzy-yzx=[y,[x,z]],
$$
右边的两个二元括号都是环的交换子。因此 $[x,y,z]+[z,y,x]=0$。三项循环和等于
$$
[y,[x,z]]+[z,[y,x]]+[x,[z,y]]=0,
$$
这是习题 7 的雅可比恒等式取相反数所得。第三个式子的内层括号应读作二元交换子 $[x\top y,z]$，代入上面的结合子公式即得 $[x\top y,u,z]=[u,[x\top y,z]]$。最后，展开交换子给出
$$
[x\top y,z]+[y\top z,x]+[z\top x,y]=0,
$$
因为正项和负项各包含 $x,y,z$ 的六个排列各一次。用 $[u,\cdot]$ 的加性，就得到所求的最后一个恒等式。

例如在 $M_2(\mathbf Z)$ 中，取 $x=y=E_{11}$，$z=E_{12}$，则 $[x,z]=E_{12}$ 且 $[y,[x,z]]=E_{12}\ne0$。所以 $\top$ 一般不结合。

---
