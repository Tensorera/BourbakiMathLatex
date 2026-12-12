## 题面

¶ a) 用习题 7 的记号，试证：通项为 $x^n / n!$ 的级数对每个 $x \in \mathfrak{p}$ 收敛（若 $p \neq 2$ ），对每个 $x \in \mathfrak{p}^2$ （但对任何 $x \notin \mathfrak{p}^2$ 都不）收敛（若 $p = 2$ ）（定出 $p$ 在 $n!$ 的素因子分解中的指数）。若 $f(x)$ 是这级数的和，试证 $f$ 是 $\mathfrak{p}$ （相应地，$\mathfrak{p}^2$ ）到 $1 + \mathfrak{p}^2$ 中的连续同态。由此推出：对每个 $z \in \mathbf{Z}_p$ ，有 $f(pz) = e_p^z$ （相应地，$f(p^2z) = e_p^z$ ）；换言之，

$$
e _ {p} = 1 + \frac {p}{1 !} + \frac {p ^ {2}}{2 !} + \dots + \frac {p ^ {n}}{n !} + \dots \quad \text { if } p \neq 2
$$

$$
e _ {2} = 1 + \frac {4}{1 !} + \frac {4 ^ {2}}{2 !} + \dots + \frac {4 ^ {n}}{n !} + \dots
$$

（利用习题 7 e)）。

b) 对每个 $a \in 1 + \mathfrak{p}$ 及每个 $x \in \mathbf{Z}_p$ ，试证 $\log (a^x) = x\log a$ ，并由 a) 与习题 7 d) 推出

$$
a ^ {x} = 1 + \frac {x \log a}{1 !} + \frac {x ^ {2} (\log a) ^ {2}}{2 !} + \dots + \frac {x ^ {n} (\log a) ^ {n}}{n !} + \dots
$$

c) 对每个 $m \in Z_{p}$ ，试证：连续函数 $x \mapsto x^{m}$ （定义在 $1 + p$ 上）的导数等于 $mx^{m-1}$ （利用 b) 与习题 7 e)）。

$d$ ) 试证：对每个 $m\in \mathbf{Z}_p$ 及每个 $x\in \mathfrak{p}$ （当 $p\neq 2$ ）或每个 $x\in \mathfrak{p}^2$ （当 $p = 2$ ），通项为 $\binom{m}{n}x^n$ 的级数收敛，且其和是 $m$ 的连续函数；由此推出这个和等于 $(1 + x)^m$ ，方法是注意 $\mathbf{Z}$ 在 $\mathbf{Z}_p$ 中（处处）稠密。

## 解答

a) 计数 $1,\ldots,n$ 中 $p^j$ 的倍数得到 $v_p(n!)=\sum_{j\ge1}\lfloor n/p^j\rfloor=(n-s_p(n))/(p-1)$，其中 $s_p(n)$ 是 $n$ 的 $p$ 进数字和。于是 $v_p(x^n/n!)$ 当 $v_p(x)>1/(p-1)$ 时趋于无穷，并在相应的理想上统一成立。若 $p=2$ 且 $v_2(x)\le1$，取 $n=2^k$，则 $v_2(x^n/n!)=n(v_2(x)-1)+1$，通项不趋于零。

仍令 $\mathfrak a=p\mathbb Z_p$（$p$ 奇）或 $4\mathbb Z_2$。级数的和 $E(x)$ 在 $\mathfrak a$ 上连续；柯西乘积和二项式给出 $E(x+y)=E(x)E(y)$。对 $n\ge2$ 有 $v_p(x^n/n!)>v_p(x)$，所以 $v_p(E(x)-1)=v_p(x)$（$x\ne0$）。因此像在 $1+\mathfrak a$，而奇素数情形一般不在 $1+p^2\mathbb Z_p$，例如取 $x=p$。

在这些收敛域上，$\log(E(x))=x$。这是有理系数形式幂级数 $\log(1+(\exp X-1))=X$ 的代入，形式等式可以通过求导和常数项验证；代入合法，因为 $v_p(x)>1/(p-1)$ 时指数的高次项赋值随次数线性增长，而对数第 $j$ 项的分母只损失 $v_p(j)$，这些级数及其复合可以按次数重排。配合上一题的双射，$E$ 即 $\log$ 的逆。若 $\ell=p$（$p$ 奇）或 $4$（$p=2$），有 $E(\ell z)=e_p^z$，取 $z=1$ 得两个公式。

b) 对整数先由对数的乘法法则得 $\log(a^x)=x\log a$，由连续性推广到 $\mathbb Z_p$。当 $a\in1+\mathfrak a$ 时，应用逆映射 $E$ 就是所列级数。当 $p=2$ 且 $a\notin1+4\mathbb Z_2$ 时，令 $a=\epsilon a_0$，$\epsilon=-1$、$a_0\in1+4\mathbb Z_2$。正确的全群公式为 $a^x=\epsilon^{\,x\bmod2}E(x\log a)$，其中额外因子来自整数幂再连续延拓。原式在 $a=-1,x=1$ 已失败。

c) 固定 $m\in\mathbb Z_p$。当 $h\to0$ 时，$1+h/x$ 在 $1+\mathfrak a$ 中，且 $(x+h)^m=x^m(1+h/x)^m$，乘法公式由整数幂的稠密性得出。对后一因子用 b)，并用 $\log(1+u)=u+o(u)$、$E(v)=1+v+o(v)$，得
$$
(x+h)^m-x^m=x^m(mh/x+o(h)).
$$
因此导数为 $mx^{m-1}$，全群上都成立。

d) 对 $\binom mn$ 使用上一题 a) 的整数性。因 $v_p(x)>0$，一般项的赋值至少为 $nv_p(x)$，所以级数对 $m$ 一致收敛，和是 $m$ 的连续函数。它在非负整数 $m$ 上由普通二项式等于 $(1+x)^m$；连续性与稠密性给出结论。

---
