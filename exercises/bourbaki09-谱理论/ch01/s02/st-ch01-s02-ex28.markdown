## 题面

设 A 为复幺 Banach 代数，$\Delta$ 为 C 的开子集，$\lambda \mapsto \mathrm{R}(\lambda)$ 为从 $\Delta$ 到 A 中的映射，使得

$$
\mathrm{R} (\lambda) - \mathrm{R} (\mu) = - (\lambda - \mu) \mathrm{R} (\lambda) \mathrm{R} (\mu)\tag{5}
$$

对所有 $\lambda,\mu\in\Delta$ 成立。

**a)** 设 $\lambda_0\in \Delta$。对每个满足 $\lambda \in \Delta$ 的 $|\lambda -\lambda_0|\cdot \| \mathrm{R}(\lambda)\| <  1$，我们有：

$$
\mathrm{R} (\lambda) = \sum_ {n = 0} ^ {\infty} (\lambda_ {0} - \lambda) ^ {n} \mathrm{R} (\lambda_ {0}) ^ {n + 1}.
$$

**b)** 对每个 $\lambda \in \Delta$ 和每个整数 $n\geqslant 0$，有

$$
\frac {\partial^ {n}}{\partial \lambda^ {n}} \mathrm{R} (\lambda) = (- 1) ^ {n} n! \mathrm{R} (\lambda) ^ {n + 1}.
$$

**c)** 若 R 在无穷远处全纯，则存在 $z, j, x \in \mathrm{A}$ 使得 $z^2 = 0$、$j^2 = j$、$zj = jz = 0$、$x \in j\mathrm{Aj}$，且当 $\mathrm{R}(\lambda) = z + j\mathrm{R}(\lambda, x)$ 充分大时 $|\lambda|$。（当 $\mathrm{R}(\lambda) = \sum_{n=0}^{\infty} c_n \lambda^{-n}$ 时写出 $|\lambda| > \lambda_0$，并表出 R 满足 (5)。可令 $c_0 = z$、$c_1 = j$、$c_2 = x$。）

**d)** 为存在 $a \in A$ 使 $R$ 是 $\Delta$ 的预解式 $\lambda \mapsto R(a, \lambda)$ 在 $a$ 上的限制，充要条件是存在 $\lambda_0 \in \Delta$ 使 $R(\lambda_0)$ 可逆。

**e)** 对每个 $x \in A$，函数 $\lambda \mapsto \sum_{n=0}^{\infty} (\lambda_0 - \lambda)^n x^{n+1}$ 在条件 $|\lambda - \lambda_0| \cdot \|x\| < 1$ 下满足 (5)。

## 解答

交换 $\lambda,\mu$ 可知各 $R(\lambda)$ 互相交换。记 $a_0=R(\lambda_0)$。由 (5) 有 $R(\lambda)(1+(\lambda-\lambda_0)a_0)=a_0$，且两因子交换。

a) 级数所需的正确条件是 $|\lambda-\lambda_0|\|R(\lambda_0)\|<1$。此时对 $1+(\lambda-\lambda_0)a_0$ 用 Neumann 级数即得。原条件反例为标量 $R(\lambda)=1/\lambda$、$\lambda_0=1,\lambda=3$：原小量为 $2/3$，所列级数却发散。

b) 在每个中心使用刚证的局部幂级数，取各阶导数，得到 $(-1)^n n!R(\lambda)^{n+1}$。

c) 写 $R(\mu)=z+j/\mu+x/\mu^2+\cdots$。在 (5) 中固定 $\lambda$ 比较 $\mu$ 的一次、零次及负一次项，分别得 $R(\lambda)z=0$、$R(\lambda)-z=R(\lambda)j$、$-j=R(\lambda)x-\lambda R(\lambda)j$。系数均与 $R(\lambda)$ 交换。再在这些关系中令 $\lambda\to\infty$ 及比较 Laurent 系数，得 $z^2=0$、$zj=jz=zx=xz=0$、$j^2=j$、$x=jx=xj$。因此 $R(\lambda)-z$ 位于 $jAj$，而最后式说明它是在该角代数（单位为 $j$）中 $\lambda j-x$ 的逆。它等于充分大 $|\lambda|$ 时 $A$ 中预解式 $(\lambda1-x)^{-1}$ 乘 $j$，得题式。

d) 若某个 $a_0$ 可逆，令 $a=\lambda_0 1-a_0^{-1}$。上面首式给 $R(\lambda)(\lambda1-a)=1$，且两因子交换，故双侧逆成立。反向真实预解式在每一点均可逆。

e) 所列函数写成 $a_0(1+(\lambda-\lambda_0)a_0)^{-1}$（这里任取 $a_0=x$），对两个参数直接相减并合并两个可交换逆，得 (5)。

---
