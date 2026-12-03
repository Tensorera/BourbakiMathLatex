## 题面

设 X = ]0, 1[，μ 是 X 上的勒贝格测度。用下式定义一个函数序列 $(f_{n})_{n \geqslant 1}$（X → R）：

$$
f _ {2 n} (x) = \left\{ \begin{array}{l l} \sqrt {2} \sin (2 n \pi x) & \text { if } 0 <   x <   1 / 2 \\ - 2 ^ {n} & \text { if } 1 - 2 ^ {- 2 n} <   x <   1 - 2 ^ {- 2 n - 1} \\ 0 & \text { otherwise }, \end{array} \right.
$$

以及

$$
f _ {2 n - 1} (x) = \left\{ \begin{array}{l l} \sqrt {2} \sin (2 n \pi x) & \text { if } 0 <   x <   1 / 2 \\ 2 ^ {n} & \text { if } 1 - 2 ^ {- 2 n} <   x <   1 - 2 ^ {- 2 n - 1} \\ 0 & \text { otherwise }, \end{array} \right.
$$

对所有 $n \geqslant 1$ 和每个 $x \in X$ 成立。

**a)** 族 $(f_n)_{n\geqslant 1}$ 在 $\mathcal{L}^2 (\mathrm{X},\mu)$ 中是规范正交的。

**b)** 对每个 $(x,y)\in \mathrm{X}\times \mathrm{X}$，我们令

$$
\mathrm{N} (x, y) = \sum_ {n = 1} ^ {+ \infty} 2 ^ {- n} (f _ {2 n - 1} (x) f _ {2 n - 1} (y) - f _ {2 n} (x) f _ {2 n} (y)).
$$

证明 $|\mathrm{N}(x,y)| \leqslant 2^{3/2}$ 对所有 $(x,y) \in \mathrm{X} \times \mathrm{X}$ 成立。由此推出 $\mathrm{N}_y \in \mathcal{L}^\infty(\mathrm{X})$ 对所有 $y \in \mathrm{X}$ 成立，且

$$
\int_ {X} ^ {*} \| N _ {y} \| _ {\infty} ^ {2} d y <   + \infty .
$$

**c)** 证明通过令

$$
u _ {\mathrm{N}} (f) (y) = \int_ {\mathrm{X}} \mathrm{N} (x, y) f (x) d \mu
$$

对 $f \in \mathcal{L}^{1}(X, \mu)$ 和 $y \in X$ ，通过过渡到商空间，可以定义一个从 $\mathrm{L}^{1}(X, \mu)$ 到 $\mathrm{L}^{2}(X, \mu)$ 的连续线性映射。

**d)** 线性映射 $u_{N}$ 不是紧的。（考虑序列 $g_{n}=2^{n}(f_{2n-1}-f_{2n})$ ；证明 $g_{n}$ 可积，且序列 $(u_{\mathrm{N}}(g_{n}))$（在 $\mathrm{L}^{2}(\mathrm{X},\mu)$ 中）没有收敛子列。）

## 解答

记 $a_n(x)=\sqrt2\sin(2n\pi x)\mathbf1_{(0,1/2)}(x)$，$J_n=(1-2^{-2n},1-2^{-2n-1})$，$b_n=2^n\mathbf1_{J_n}$。则 $f_{2n-1}=a_n+b_n$、$f_{2n}=a_n-b_n$。

**a)** $(a_n)$ 两两正交且各平方范数为 $1/2$，由正弦函数在半区间上的正交性得到。区间 $J_n$ 两两不交且与 $(0,1/2)$ 不交，$|J_n|=2^{-2n-1}$，所以 $(b_n)$ 两两正交且各平方范数也是 $1/2$。每个 $a_n$ 与每个 $b_m$ 正交，故给定的和与差组成单位正交族。

**b)** 代入展开，得到
$$
N(x,y)=2\sum_{n\ge1}\big(a_n(x)\mathbf1_{J_n}(y)+\mathbf1_{J_n}(x)a_n(y)\big).
$$
对任一 $(x,y)$，至多有一项非零：它要求一个坐标落在 $(0,1/2)$，另一个落在唯一的 $J_n$。故 $N$ 可测且 $|N|\le 2\sqrt2=2^{3/2}$。每一截面属于 $L^\infty$，其范数平方的上积分至多 $8\mu(X)=8$。

**c)** 对 $f\in L^1$，$N(\cdot,y)f$ 对每个 $y$ 可积，其积分与 $f$ 的零测集内改动无关。联合可测性及支配估计给出 $y\mapsto u_N(f)(y)$ 可测，且 $|u_N(f)(y)|\le2\sqrt2\|f\|_1$。因为 $\mu(X)=1$，这给出到 $L^2$ 的有界线性映射。

**d)** 题中 $g_n=2^n(f_{2n-1}-f_{2n})=2^{2n+1}\mathbf1_{J_n}$，故 $\|g_n\|_1=1$。由 b) 的式子直接得到 $u_N(g_n)=2a_n$。这些非零向量两两正交，范数统一为 $\sqrt2$，故无范数收敛子列，证明 $u_N$ 不紧。

---
