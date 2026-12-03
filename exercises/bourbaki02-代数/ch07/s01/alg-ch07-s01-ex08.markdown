## 题面

设 $\mathbf{K}$ 是一个二次域，即 $\mathbf{Q}$ 的次数为 2 的扩张。

a) 证明： $\mathbf{K} = \mathbf{Q}(e)$ ，其中 $e^2$ 是一个有理整数 $d \neq 1$ ，不被 $>1$ 的平方数整除（在 $\mathbf{Z}$ 中）.

b) 如果 $\alpha = a + be$ ( $a, b \in \mathbf{Q}$ ），令 $\overline{\alpha}$ 表示共轭 $a - be$ （即 $\alpha$ 的共轭）。我们称 $\alpha$ 是二次域 $\mathbf{K}$ 的整数，如果其范数 $\alpha\overline{\alpha}$ 及其迹 $\alpha + \overline{\alpha}$ 是有理整数。证明这些整数（$\mathbf{K}$ 的整数）构成一个环 $\mathbf{A}$ （注意如果 $\alpha$ 和 $\beta$ 是 $\mathbf{K}$ 的整数，那么有理数 $\alpha\beta + \overline{\alpha\beta}$ 和 $\alpha\overline{\beta} + \overline{\alpha}\beta$ 的和与积是整数，因此这些有理数是 $\mathbf{Z}$ 上某个首一多项式的根；由此推断它们是有理整数）。

c) 证明 $\mathbf{K} = \mathbf{Q}(e)$ 的整数构成一个 $\mathbf{Z}$ -模，其基为 $(1, e)$ ，当 $d - 1 \not\equiv 0 \pmod{4}$ 时；或为 $(1/2(1 + e), 1/2(1 - e))$ ，当 $d - 1 \equiv 0 \pmod{4}$ 时（若 $a + be$ 是 $\mathbf{K}$ 的整数，验证 $2a$ 和 $2b$ 是满足 $(2a)^2 - d(2b)^2 \equiv 0(4)$ 的有理整数，并研究它们是否可能为奇数）。证明这些基的判别式（III，第～549页，定义～3）分别为 $4d$ 和 $d$ 。

## 解答

**(a)** 取 $\alpha\in K\setminus\mathbb Q$，其首一极小多项式为 $T^2+sT+t$。完成平方得 $(2\alpha+s)^2=s^2-4t=D\in\mathbb Q^\times$，其中 $D$ 不是平方。按有理数的素因数指数取奇偶，可唯一写 $D=d u^2$，$u\in\mathbb Q^\times$、$d$ 为带符号无平方因子的整数，且 $d\ne1$。令 $e=(2\alpha+s)/u$，就有 $e^2=d$ 且 $K=\mathbb Q(e)$。

**(b)** 记 $\operatorname{Tr}(\alpha)=\alpha+\bar\alpha$、$N(\alpha)=\alpha\bar\alpha$。设 $\alpha,\beta$ 的迹和范数都是整数，令 $u=\operatorname{Tr}(\alpha\beta)$、$v=\operatorname{Tr}(\alpha\bar\beta)$。直接展开给出
$$
u+v=\operatorname{Tr}(\alpha)\operatorname{Tr}(\beta),\qquad
uv=N(\beta)\operatorname{Tr}(\alpha^2)+N(\alpha)\operatorname{Tr}(\beta^2).
$$
又 $\operatorname{Tr}(\gamma^2)=\operatorname{Tr}(\gamma)^2-2N(\gamma)$，故 $u,v\in\mathbb Q$ 是同一个首一整系数二次式的根，因而是整数。于是 $\alpha\beta$ 的迹、范数为整数；$\alpha+\beta$ 的迹显然是整数，其范数为 $N(\alpha)+N(\beta)+v$，也是整数。负元、零元、单位元都满足条件，故这些元素构成环。

**(c)** 写 $\alpha=a+be$，$u=2a$、$v=2b$。整数条件给出 $u\in\mathbb Z$ 及 $dv^2=u^2-4N(\alpha)\in\mathbb Z$。由于 $d$ 无平方因子，$v$ 的既约分母若大于 $1$，其平方不可能整除 $d$；故 $v\in\mathbb Z$。现在整数条件恰等价于 $u^2-dv^2\equiv0\pmod4$。若 $v$ 为偶数，则 $u$ 为偶数；若 $v$ 为奇数，则只有 $d\equiv1\pmod4$ 且 $u$ 为奇数时可满足。故 $d\not\equiv1\pmod4$ 时基为 $(1,e)$；$d\equiv1\pmod4$ 时 $u,v$ 只须同奇偶，且
$$
\alpha=\frac{u+v}{2}\frac{1+e}{2}+\frac{u-v}{2}\frac{1-e}{2},
$$
所以给定的另一组元素正是一组基。两种基的判别式都是由两实或复嵌入取值得到的 $2\times2$ 矩阵行列式的平方。两矩阵行列式分别为 $-2e$ 和 $e$，故判别式分别为 $4d$ 和 $d$。

---
