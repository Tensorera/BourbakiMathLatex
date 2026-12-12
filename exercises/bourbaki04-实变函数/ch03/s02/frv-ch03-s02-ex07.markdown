## 题面

¶ 设 $p$ 是素数，$\mathbf{Q}_p$ 是 $p$ 进数域（Gen.~Top., III, p.~322 and 323, exercs. 23 to 25），$\mathbf{Z}_p$ 是 $p$ 进整数环，$\mathfrak{p}$ 是主理想 $(p)$ （在 $\mathbf{Z}_p$ 中）。

a) 设 $a = 1 + pb$ ，其中 $b \in \mathbf{Z}_p$ 是乘法群 $1 + \mathfrak{p}$ 的元素；试证：当有理整数 $m$ 无限增大时， $p$ 进数 $\frac{(1 + pb)^{p^m} - 1}{p^m}$ 趋于一个极限，它等于收敛级数

$$
\frac {p b}{1} - \frac {p ^ {2} b ^ {2}}{2} + \dots + (- 1) ^ {n - 1} \frac {p ^ {n} b ^ {n}}{n} + \dots
$$

把这个极限记作 $\log a$ 。

b) 试证：当 $p$ 进数 $x$ 在 $\mathbf{Q}_p$ 中趋于 0 时，数 $\frac{a^x - 1}{x}$ 趋于 $\log a$ （利用 $a$ ) 及 $\mathbf{Q}_p$ 的拓扑的定义）。

c) 试证：若 $p \neq 2$ ，则 $\log a \equiv pb \pmod{\mathfrak{p}^2}$ ；若 $p = 2$ ，则 $\log a \equiv 0 \pmod{\mathfrak{p}^2}$ ，且 $\log a \equiv -4b^4 \pmod{\mathfrak{p}^3}$ 。

d) 试证：若 $p \neq 2$ （相应地，p = 2），则 $x \mapsto \log x$ 是乘法拓扑群 $1 + p$ 到加法拓扑群 p 上的同构（相应地，到 $p^{2}$ 上）；特别地，若 $e_{p}$ 是 $1 + p$ 中使 $\log e_{p} = p$ 的元素（相应地，$\log e_{2} = 4$ ），则 $Z_{p}$ 到 $1 + p$ 上的、与 $x \mapsto \frac{1}{p} \log x$ 互逆的同构（相应地，与 $x \mapsto \frac{1}{4} \log x$ 互逆者）就是 $y \mapsto e_{p}^{y}$ （cf.~Gen.~Top., III, p.~323, exerc. 25）。

e) 试证：对每个 $a \in 1 + p$ ，连续函数 $x \mapsto a^{x}$ （定义在 $Z_{p}$ 上）在每一点处的导数等于 $a^{x} \log a$ ；由此推出函数 $\log x$ 在 $1 + p$ 的每一点处的导数等于 1/x 。

## 解答

记 $v_p(p)=1$，并令 $\mathfrak a=p\mathbb Z_p$（$p$ 为奇素数）或 $4\mathbb Z_2$（$p=2$）。

a)、b) 对 $x\in\mathbb Z_p$，$\binom xn\in\mathbb Z_p$，因为它是 $x$ 的连续多项式，且非负整数在 $\mathbb Z_p$ 中稠密。故二项级数 $\sum_{n\ge0}\binom xn(pb)^n$ 对 $x\in\mathbb Z_p$ 一致收敛，其值 $a^x$ 为连续函数，且在非负整数上是普通幂。由稠密性，有 $a^{x+y}=a^xa^y$。对 $x\ne0$，
$$
\frac{a^x-1}{x}=\sum_{n\ge1}\frac{\binom{x-1}{n-1}}{n}(pb)^n .
$$
各项赋值至少为 $n-v_p(n)\to\infty$。所以可在 $x\to0$ 时逐项取极限，$\binom{-1}{n-1}=(-1)^{n-1}$ 给出所列对数。取 $x=p^m$ 即为 a) 的极限。

c) 对奇素数 $p$，$n\ge2$ 时 $n-v_p(n)\ge2$，故 $\log(1+pb)\equiv pb\pmod{p^2} $。对 $p=2$，模 $8$ 只有 $n=1,2,4$ 可能有贡献，故正确的同余为
$$
\log(1+2b)\equiv 2b-2b^2-4b^4\pmod8 .
$$
因 $b(1-b)$ 为偶数，模 $4$ 的结论成立。模 $8$ 的原式少了 $2b-2b^2$，例如取 $b=2$ 就得到 $\log 5\equiv4\pmod8$，而原式右端为 $0$。

d) 对 $a,c\in1+p\mathbb Z_p$，在 a) 的极限中用 $(ac)^{p^m}=a^{p^m}c^{p^m}$，且 $a^{p^m},c^{p^m}\to1$，得到 $\log(ac)=\log a+\log c$。令 $R(u)=\log(1+u)-u$。对 $u,v\in\mathfrak a$，分解 $u^n-v^n$ 后，从 $(n-1)v_p(\mathfrak a)-v_p(n)\ge1$（$n\ge2$）可得
$$
v_p(R(u)-R(v))\ge v_p(u-v)+1,
$$
其中 $v_p(\mathfrak a)$ 指其生成元的赋值。给定 $y\in\mathfrak a$，迭代 $u\mapsto y-R(u)$ 是 $\mathfrak a$ 上的严格收缩，迭代差的赋值逐步增加，故有唯一极限解。又 $v_p(\log(1+u)-\log(1+v))=v_p(u-v)$，故这是拓扑同构 $1+\mathfrak a\to\mathfrak a$。

当 $p=2$，全群 $1+2\mathbb Z_2=\{1,-1\}(1+4\mathbb Z_2)$，而 $2\log(-1)=0$，所以全群对数的核为 $\{1,-1\}$。题面同构在 $p=2$ 时必须把乘法群限制到 $1+4\mathbb Z_2$，并取其中唯一的 $e_2$。取 $\ell=p$（$p\ne2$）或 $\ell=4$（$p=2$），以及该子群内唯一满足 $\log e_p=\ell$ 的元素。对非负整数 $y$ 有 $\log(e_p^y)=\ell y$，由连续性推广到 $y\in\mathbb Z_p$，这就验证逆同构。

e) 利用 $a^{x+h}=a^xa^h$ 与 b)，差商的极限为 $a^x\log a$。对 $\log$，用 $\log(x+h)-\log x=\log(1+h/x)$，再利用 $\log(1+u)=u+O(u^2)$ 在零点附近成立（直接看级数），即可得到导数 $1/x$。这包含 $p=2$ 的全群，因为差商只涉及趋于 $1$ 的商。

---
