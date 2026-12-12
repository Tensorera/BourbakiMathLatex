## 题面

**第 10 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

以下所考虑的所有 g-模都假设为有限维的。

在代数为 $B_{2}$ 型的情形，沿用第VI章图版II的记号。令 n, p 为满足 $\geq 0$ 的整数。

**a)** 有

$$
\begin{array}{c} \mathfrak {P} (n \alpha_ {1} + p (\alpha_ {1} + 2 \alpha_ {2})) = 1 + \frac {1}{2} p (p + 3) \\ \mathfrak {P} (n \alpha_ {2} + p (\alpha_ {1} + \alpha_ {2})) = [ p ^ {2} / 4 ] + p + 1 \\ \mathfrak {P} (n (\alpha_ {1} + \alpha_ {2}) + p (\alpha_ {1} + 2 \alpha_ {2})) = [ n ^ {2} / 4 ] + n + 1 + n p + \frac {1}{2} p (p + 3). \end{array}
$$

**b)** 令 $\lambda = n(\alpha_{1} + \alpha_{2}) + p(\alpha_{1} + 2\alpha_{2})$。$\operatorname{E}(\lambda)$ 中权 0 的重数为

$$
[ n / 2 ] + 1 + n p + p.
$$

## 解答

**a)** 在图版的编号 $\alpha_1$ 长、$\alpha_2$ 短下，令 $P(x,y)=P(x\alpha_1+y\alpha_2)$。取 $\alpha_1+\alpha_2,\alpha_1+2\alpha_2$ 的次数为 $a,b$，余下次数唯一确定，因此
$$
P(x,y)=\sum_{b=0}^{\min(x,\lfloor y/2\rfloor)}
       \big(1+\min(x-b,y-2b)\big)
$$
（负坐标时取零）。题中第一、第二等式的右侧分别只给出了 $n=0$ 的值；例如 $n=1,p=2$ 时，左值分别为 $8,5$，右值为 $6,4$。第三等式成立：取 $x=n+p,y=n+2p$，在 $b=p$ 处分段，所得
$$
\sum_{b=0}^p(1+n+p-b)+\sum_{j=1}^{\lfloor n/2\rfloor}(1+n-2j)
= \lfloor n^2/4\rfloor+n+1+np+p(p+3)/2.
$$

**b)** $\lambda(H_{\alpha_1})=n,\lambda(H_{\alpha_2})=2p$。Kostant 公式中，$s_1$ 给坐标 $(p-1,n+2p)$，计数 $p(p+1)/2$；$s_2$ 给 $(n+p,n-1)$，计数 $\lfloor(n+1)^2/4\rfloor$。前者仅由 $a+b\le p-1$ 约束，后者仅由 $a+2b\le n-1$ 约束，零边界也包括在内。$s_1s_2$ 与 $s_2s_1$ 分别给负坐标 $-p-2,-n-3$；再沿约化字加反射时，从 $w(\lambda+\rho)-\rho$ 减去正的单根倍数，所以其余长元也不贡献。用 a) 的第三式减两项，化简为 $\lfloor n/2\rfloor+1+np+p$。

---
