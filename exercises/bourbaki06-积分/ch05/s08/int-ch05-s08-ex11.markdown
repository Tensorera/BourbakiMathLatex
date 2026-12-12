## 题面

设 $p$ 为有限实数 $\geqslant 1$，$T$ 与 $X$ 为两个局部紧空间，$\lambda$ 为 $T$ 上的正测度，$\mu$ 为 $X$ 上的正测度，$f$ 为函数 $\geqslant 0$（定义在 $T \times X$ 上），它与 $f^p$ 都关于测度 $\lambda \otimes \mu$ 可积。证明不等式

$$
\left(\int^ {*} \left(\int f d \mu\right) ^ {p} d \lambda\right) ^ {1 / p} \leqslant \int^ {*} \left(\int f ^ {p} d \lambda\right) ^ {1 / p} d \mu .
$$

（对每个 $t \in \mathbf{T}$，对写成下述形式的函数 $x \mapsto f(t, x)$ 应用 Hölder 不等式

$$
f (t, x) = g (t, x) \left(\int f ^ {p} (t, x) d \lambda (t)\right) ^ {1 / p q},
$$

其中 $q$ 是与 $p$ 共轭的指数。）证明：除非 $f$ 等价于形如 $g \otimes h$ 的函数，否则等式不可能成立。

## 解答

当 $p>1$ 时，令 $a(x)=(\int_T f(t,x)^p\,d\lambda(t))^{1/p}$，并令 $A=\int_X a\,d\mu$。这些非负积分可以按本节 Tonelli 公式计算。不妨在 $a=0$ 时以 0 处理整个截面，因为它只在乘积零集上改变函数。若 $0<A<\infty$，置概率测度 $dP=A^{-1}a\,d\mu$。对每个有限的截面积分，由 Jensen
\[
\left(A^{-1}\int_X f(t,x)\,d\mu(x)\right)^p
\le\int_X\left(\frac{f(t,x)}{a(x)}\right)^p\,dP(x).
\]
对 $t$ 积分，右侧是 1，给出所求。$A=0$ 时由 Tonelli 得 $f=0$ 几乎处处，$A=\infty$ 时不等式直接成立。$p=1$ 时正是 Tonelli 的两重积分等式。所有出现的截面积分可按上积分理解，差别只在相应局部零集。

当 $p>1$ 且两边有限，若 $A>0$ 且有等号，严格 Jensen 给出 $f(t,x)/a(x)$ 对几乎每个 $t$ 为 $P$-几乎处处常数，故
$f(t,x)=\left(A^{-1}\int_X f(t,s)\,d\mu(s)\right)a(x)$ 几乎处处。反过来，张量函数直接给等号。$A=0$ 亦为零张量。题面末句未排除 $p=1$，这时任取两个二点计数空间和对角线指示函数，等式成立，矩阵秩为 2。

若两侧都允许取无穷，题面末句还需排除此情形。对 $p>1$，取 $T=\mathbb N_{\ge1}$，第 $n$ 点质量 $w_n=2^{-2np/(p-1)}$，令 $X$ 为由互不相交的大小 $M_n=2^n$ 的有限块 $C_n$ 组成的计数空间。在 $\{n\}\times C_n$ 上置 $f=w_n^{-1/p}/M_n$，其余置零。第 $n$ 块的 $L^1$ 积分是 $w_n^{1-1/p}=2^{-2n}$，$L^p$ 的 $p$ 次方积分是 $M_n^{1-p}$，所以满足题设。可是每行对左侧的 $p$ 次方贡献等于 1，每块对右侧也贡献 1，两边都是无穷，且各非零截面有不交的支集，显然无法分解为张量。

---
