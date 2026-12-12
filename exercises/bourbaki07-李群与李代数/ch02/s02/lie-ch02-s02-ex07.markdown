## 题面

**第 7 题**

设 K 是一个域。令 l 是具有基本族 $(x_{i})_{i\in I}$ 的自由李代数，并令 M 是一个 l-模。

**(a)** 证明 $\mathbf{H}^2 (\mathbf{l},\mathbf{M}) = \{0\}$（参见~第一章 §3 的习题 12。使用命题 1 的推论 2 以及所述习题的 (i) 部分）。

**(b)** 证明对于 M 中元素的每个族 $(m_{i})_{i\in I}$，存在唯一的一个 1 次协循环 $\phi:l\to M$，满足 $\phi (x_i) = m_i$。推出正合列：

$$
0 \rightarrow \mathrm{H} ^ {0} (\mathfrak {l}, \mathrm{M}) \rightarrow \mathrm{M} \rightarrow \mathrm{M} ^ {\mathrm{I}} \rightarrow \mathrm{H} ^ {1} (\mathfrak {l}, \mathrm{M}) \rightarrow 0.
$$

若 I 的基数为有限数 $n$，且 M 在 K 上具有有限秩，则

$$
\operatorname{rg} \mathrm{H} ^ {1} (\mathfrak {l}, \mathrm{M}) - \operatorname{rg} \mathrm{H} ^ {0} (\mathfrak {l}, \mathrm{M}) = (n - 1) \operatorname{rg} \mathrm{M}.
$$

## 解答

**(a)** 任一二次协循环 $\omega$ 定义李代数 $M\oplus\mathfrak l$，其中 $M$ 为交换理想，括号为
$$
[(m,x),(n,y)]=(x\cdot n-y\cdot m+\omega(x,y),[x,y]).
$$
Jacobi 恒等式正由 $M$ 的模恒等式及 $\omega$ 的协循环恒等式给出。投影到 $\mathfrak l$ 的扩张取每个自由生成元的提升 $(0,x_i)$，由自由泛性质有一个李代数截面 $x\mapsto (s(x),x)$。其保持括号给出 $s([x,y])=x\cdot s(y)-y\cdot s(x)+\omega(x,y)$，即 $\omega$ 为上边缘，故 $H^2=0$。

**(b)** 对半直积 $M\rtimes\mathfrak l$，取生成元的提升 $(m_i,x_i)$，得到唯一李代数截面 $x\mapsto(\phi(x),x)$。保持括号等价于 $\phi([x,y])=x\cdot\phi(y)-y\cdot\phi(x)$，故一次协循环恰对应 $M^I$。一次上边缘对应 $m\mapsto(x_i\cdot m)_i$，其核由生成性恰为 $M^{\mathfrak l}=H^0$，其余核像由上同调的定义得到题中正合列。有限维时取交错维数即得所列秩公式。

---
