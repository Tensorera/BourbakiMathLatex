## 题面

设 A 是一个域，E、F 是 A 上的两个向量空间。设 g 是 E 到 F 中的一个映射，使得存在 E × E 到 F 中的三个映射 a, b, c，满足恒等式

$$
g (\lambda x + \mu y) = \lambda^ {2} a (x, y) + \lambda \mu b (x, y) + \mu^ {2} c (x, y)\tag{4}
$$

对 E 中一切 x, y 与 A 中 λ, μ 成立。

a) 证明有 $a(x, y) = g(x)$、$c(x, y) = g(y)$、$b(y, x) = b(x, y)$ 及 $b(\lambda x, y) = \lambda b(x, y)$；此外，若令

$$
d (x, y, z) = b (x + y, z) - b (x, z) - b (y, z)
$$

证明有 $d(x,y,z)=d(y,z,x)=d(z,x,y)$，并由此推出 $d(\lambda x,\mu y,\nu z)=\lambda\mu\nu d(x,y,z)$。

b) 由 a) 推出：若 $\mathbf{A} \neq \mathbf{F}_2$，则必有 $d(x, y, z) = 0$，从而 $g$ 是二次映射（习题 7）。反之，若 $\mathbf{A} = \mathbf{F}_2$ 且 dim $\mathrm{E} \geqslant 3$，证明存在 E 到 A 中的映射 $g$，满足 (4) 且使 $d(x, y, z)$ 不恒为零。

## 解答

**a)** 分别取 $(\lambda,\mu)=(1,0),(0,1)$ 得 $a(x,y)=g(x),c(x,y)=g(y)$，还得 $g(\lambda x)=\lambda^2g(x)$。取 $(1,1)$ 得 $b(x,y)=g(x+y)-g(x)-g(y)$，故对称。将 $g(\lambda x+y)$ 分别按 $(x,y;\lambda,1)$ 和 $(\lambda x,y;1,1)$ 展开，得到 $b(\lambda x,y)=\lambda b(x,y)$。从 $b$ 的表达式可算得
$$
d(x,y,z)=g(x+y+z)-g(x+y)-g(y+z)-g(z+x)+g(x)+g(y)+g(z).
$$
这对三变量对称；由 $b$ 的齐次性，$d$ 对第三个变量一次齐次，再用对称性得对每一变量一次齐次，故有题中的三标量式。

**b)** 由上述表示与 $g$ 的二次齐次性，同时将三变量乘 $\lambda$，使 $d$ 乘 $\lambda^2$；而 a) 表明乘 $\lambda^3$。若域中有 $\lambda\ne0,1$，则 $\lambda^3-\lambda^2\ne0$，故 $d=0$。于是 $b$ 对第一变量可加，从对称性得双线性，所以 $g$ 是二次映射。

若 $A=\mathbb F_2$，先选 $E$ 的基中三个元素与相应坐标 $t_1,t_2,t_3$，令 $g(x)=t_1(x)t_2(x)t_3(x)$。因为标量只能取 $0,1$，设 $a,c$ 为 $g$ 的相应值、$b$ 为其极化，则检查四个标量对即得 (4)。然而在这三个不同基元上，$d$ 只有 $g(x+y+z)=1$ 一项非零，故 $d$ 不恒为零。

---
