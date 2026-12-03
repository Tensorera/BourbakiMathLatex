## 题面

设 A 是一个体，E 是 A 上的一个左向量空间，$\Phi$ 是 E 上的一个半双线性型（关于 A 的某个反自同构 J）。假设 $\Phi$ 的秩（有限或无限）$\geqslant 2$，且关系 $\Phi(x, y) = 0$ 与 $\Phi(y, x) = 0$ 等价。

a) 证明：存在 A 中的 $\lambda\neq0$ 使 $\Phi(y,x)=\lambda(\Phi(x,y))^{\mathfrak{J}}$（利用 § 1 习题 8）。

b) 证明：存在 $\alpha\in A$，使半双线性型 $\Phi\alpha$（关于反自同构 $\xi\to\alpha^{-1}\xi^{J}\alpha$）是埃尔米特型或交错型。

（首先注意有 $\xi^{J^2} = \lambda^{-1}\xi\lambda^{-J}$ 且 $\lambda\lambda^J = \lambda^J\lambda = 1$。然后区分两种情形：是 $\xi + \xi^J\lambda^{-1} = 0$ 对一切 $\xi \in A$ 成立，还是不然；在第二种情形，证明每个 $\neq 0$ 的形如 $\alpha = \xi + \xi^J\lambda^{-1}$ 的元素都满足要求。）

## 解答

**a)** 题设的零关系使左右根空间相同。除去这个根空间后，型非退化且维数至少 $2$。令 $\Psi(x,y)=\Phi(y,x)^{J^{-1}}$，它是关于 $J^{-1}$ 的右半双线性型。因 $\Phi,\Psi$ 有相同的正交关系，对两个型用 §1 习题 8 b) 的恒等映射情形，得 $\Psi=\Phi c$，其中 $c\ne0$。取 $J$ 给出 $\Phi(y,x)=\lambda\Phi(x,y)^J$，$\lambda=c^J$；该式也在原空间成立。

**b)** 由于非零型在第一槽可用任意左标量，它的取值遍及 $A$。交替换位两次得 $z=\lambda z^{J^2}\lambda^J$ 对所有 $z\in A$ 成立。故 $\lambda\lambda^J=\lambda^J\lambda=1$，且 $z^{J^2}=\lambda^{-1}z\lambda^{-J}$。

若可选 $\alpha=\xi+\xi^J\lambda^{-1}\ne0$，上述等式给出 $\alpha^J=\xi^J+\xi\lambda=\alpha\lambda$。令 $J'(z)=\alpha^{-1}z^J\alpha$，则对 $z=\Phi(x,y)$，
$$
(z\alpha)^{J'}=\alpha^{-1}\alpha^Jz^J\alpha
=\lambda z^J\alpha=\Phi(y,x)\alpha.
$$
交换两次并用 $\Phi\alpha$ 的取值遍及 $A$，可知 $J'$ 是对合。故 $\Phi\alpha$ 为 Hermite 型。

若 $\xi+\xi^J\lambda^{-1}=0$ 对所有 $\xi$ 成立，取 $\xi=1$ 得 $\lambda=-1$，继而 $J=1$、$A$ 交换。于是 $\Phi$ 反对称。特征不为 $2$ 时对角值均零，故交错；特征 $2$ 时它对称，即为 $J=1$ 的 Hermite 型。

---
