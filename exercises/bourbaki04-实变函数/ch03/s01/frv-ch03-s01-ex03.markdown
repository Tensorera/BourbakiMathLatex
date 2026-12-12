## 题面

a) 试证：$(1+x)^{\alpha} \geqslant 1 + \alpha x$ 对 $\alpha \geqslant 1$ 与 $x \geqslant 0$ 成立，而 $(1+x)^{\alpha} \leqslant 1 + \alpha x$ 对 $0 \leqslant \alpha \leqslant 1$ 与 $x \geqslant 0$ 成立。

b) 试证：$(1 - x)^{\alpha} \leqslant \frac{1}{1 + \alpha x}$ 对 $0 \leqslant x \leqslant 1$ 与 $\alpha \geqslant 0$ 成立。

c) 当 $0 \leqslant \alpha \leqslant 1$ 时，试证：对 $x \geqslant 0$ 与 $y \geqslant 0$ ，有 $x^{\alpha} y^{1 - \alpha} \leqslant \alpha x + by$ ，对每一对 $>0$ 且满足 $a^{\alpha} b^{1 - \alpha} = \alpha (1 - \alpha)^{1 - \alpha}$ 的数成立。

d) 由 c) 推出：若 f 、g 是区间 I 上两个 $\geqslant 0$ 的规则函数，使得积分 $\int_{I} f(t) dt$ 与 $\int_{I} g(t) dt$ 收敛，则积分 $\int_{I} (f(t))^{\alpha}(g(t))^{1-\alpha} dt$ 收敛，并且

$$
\int_ {I} (f (t)) ^ {\alpha} (g (t)) ^ {1 - \alpha} d t \leqslant a \int_ {I} f (t) d t + b \int_ {I} g (t) d t.
$$

由此推出赫尔德不等式

$$
\int_ {I} (f (t)) ^ {\alpha} (g (t)) ^ {1 - \alpha} d t \leqslant \left(\int_ {I} f (t) d t\right) ^ {\alpha} \left(\int_ {I} g (t) d t\right) ^ {1 - \alpha}
$$

（当 $\alpha = \frac{1}{2}$ 时，它称为“柯西–布尼亚科夫斯基–施瓦茨不等式”）。

## 解答

a) 对 $t>0$，函数 $t^\alpha$ 在 $\alpha\ge1$ 时凸，在 $0\le\alpha\le1$ 时凹，这是二阶导数的符号所决定的。比较该函数与 $t=1$ 处的切线，再取 $t=1+x$ 即得两式。

b) 若 $0\le x<1$，凸函数 $t^{-\alpha}$ 在 $1$ 处的切线给出 $(1-x)^{-\alpha}\ge1+\alpha x$。取倒数得所求。$x=1$ 时按连续延拓，$\alpha>0$ 左端为零，$\alpha=0$ 时恒为 $1$。

c) 与 d) 相容的式子右端是 $ax+by$，且约束应为 $a^\alpha b^{1-\alpha}=\alpha^\alpha(1-\alpha)^{1-\alpha}$。当 $0<\alpha<1$ 时，加权算术几何平均给出
$$
ax+by=\alpha\,\frac{ax}{\alpha}+(1-\alpha)\,\frac{by}{1-\alpha}
\ge\left(\frac{ax}{\alpha}\right)^\alpha
\left(\frac{by}{1-\alpha}\right)^{1-\alpha}
=x^\alpha y^{1-\alpha}.
$$
$x$ 或 $y$ 为零时也成立。按端点的连续约定，$\alpha=0$ 要求 $b=1$，$\alpha=1$ 要求 $a=1$，结论直接成立。题面原式可由下例反驳。取 $\alpha=1/2$、$b=1/4$、$a=1/2$，则 $\sqrt{ab}=\alpha(1-\alpha)^{1-\alpha}$，而 $x=y=1$ 时原式右端为 $3/4$。

d) 积函数为规则函数，并由 c) 被非负可积函数 $af+bg$ 控制，故其积分收敛并满足第一条积分不等式。若 $F=\int_I f>0$、$G=\int_I g>0$，将 c) 的标准加权算术几何平均式用于 $f/F,g/G$，积分得 $\int_I(f/F)^\alpha(g/G)^{1-\alpha}\le1$，乘回 $F^\alpha G^{1-\alpha}$ 得结论。零积分的情形可以对任意 $\varepsilon>0$ 改用分母 $F+\varepsilon,G+\varepsilon$，然后令 $\varepsilon$ 下降到零。$\alpha=0,1$ 时为恒等式。

---
