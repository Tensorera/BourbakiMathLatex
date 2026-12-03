## 题面

**a)** 设 E 为复 Banach 空间，$x: \mathbf{C}=\{1\}\to\mathrm{E}$ 为 $1/(\zeta-1)$ 的整函数。用 $x(\zeta)=\sum_{n=0}^{\infty}a_{n}\zeta^{n}$、$x(\zeta)=\sum_{n=0}^{\infty}b_{n}\zeta^{-n}$ 分别表示 $x$ 在 $|\zeta|<1$、$|\zeta|>1$ 中的展开式。假设存在 $\alpha>0$ 使得 $\|a_{n}\|=o(n^{\alpha})$、$\|b_{n}\|=o(n^{\alpha})$。则 $x(\zeta)$ 是 $1 / (\zeta - 1)$ 的次数 $< \alpha + 1$ 的多项式。（设 $\varepsilon > 0$。我们有：当 $\|x(\zeta)\| \leqslant \varepsilon(1 - r)^{-1 - \alpha}$ 时 $r_{\varepsilon} \leqslant r = |\zeta| < 1$；当 $\|x(\zeta)\| \leqslant \varepsilon(1 - r^{-1})^{-1 - \alpha}$ 时 $1 < r \leqslant r_{\varepsilon}'$。令 $1 - \zeta = (\omega + \frac{1}{2})^{-1}$、$\omega = \mathrm{Re}^{i\theta}$，证明：对 $0 \leqslant r < 1$ 与 $\mathrm{R} \geqslant 1$，有

$$
(1 - r) ^ {- 1} \leqslant \frac {9}{4} \frac {\mathrm{R}}{\cos \theta}
$$

并且，对 1 < r 与 R ≥ 1，

$$
(1 - r ^ {- 1}) ^ {- 1} \leqslant \frac {9}{4} \frac {\mathrm{R}}{\cos \theta}.
$$

令 $y(\omega) = x(\zeta)$，并证明当 $R^{-\alpha - 1}|\cos \theta|^{\alpha + 1}\| y(Re^{i\theta})\|$ 趋于 $R$ 时 $+\infty$ 关于 $\theta$ 一致地趋于 0。然后应用习题 29 的 b)。

设 A 为复幺 Banach 代数，$q \in A$ 为拟幂零元，且 $x = 1 + q$。

**b)** 为使 $q^{N}=0$，充要条件是当 n 趋于 $\|x^{\pm n}\|=o(n^{N})$ 时 $+\infty$。（为看出条件是充分的，应用 a) 证明 $\mathrm{R}(\lambda,x)$ 是 $1/(\lambda-1)$ 的次数 $\leqslant N$ 的多项式。另一方面，$\mathrm{R}(\lambda,x)=\sum_{n=0}^{\infty}q^{n}(\lambda-1)^{-n-1}$。）

**c)** 设 R 为 A 的根，G 为 A 的可逆元群的一个子群。若对每个 $x \in G$，当 $\|x^{n}\| = o(n)$ 时有 $\|x^{-n}\| = o(n)$、$n \to +\infty$，则典范映射 $A \to A/R$ 在 G 上的限制是单射。

## 解答

a) 由 $\|a_n\|=o(n^\alpha)$，把有限首项与可用 $\varepsilon n^\alpha$ 控制的尾项分开。用 $\sum_{n\ge1}n^\alpha r^n\le C_\alpha(1-r)^{-\alpha-1}$（比较指数积分），得 $(1-r)^{\alpha+1}\|x(\zeta)\|\to0$，在 $|\zeta|=r<1$ 上一致。对外侧用 $b_n$ 与 $r^{-1}$ 得对应结论。

令 $\omega=1/(1-\zeta)-1/2$，则 $\zeta=(\omega-1/2)/(\omega+1/2)$，$y(\omega)=x(\zeta)$ 是整函数（$\omega=-1/2$ 对应原无穷远处的全纯点）。在 $\omega=Re^{i\theta}$ 上，$1-r^2=2R\cos\theta/|\omega+1/2|^2$。当 $r<1$，用 $1+r\le2$ 给题中估计；当 $r>1$，对 $r^{-1}$ 使用同一计算，得到 $9R/(4|\cos\theta|)$，后式必须取余弦绝对值。随 $R\to\infty$，$r\to1$ 一致。上述估计给
$$
R^{-\alpha-1}|\cos\theta|^{\alpha+1}\|y(Re^{i\theta})\|\longrightarrow0
$$
一致；$\cos\theta=0$ 时权值为零。取整数 $m\ge\alpha+1$，以 $P=\cos^m\theta$ 用习题 29 a)，若 $\alpha+1$ 为整数再用 b)，得到严格低于 $\alpha+1$ 的次数。换回变量即得。

b) 若 $q^N=0$，正和负整数幂的二项公式都是关于整数 $n$ 次数至多 $N-1$ 的多项式，故有增长条件。反之，$q$ 拟幂零使 $x$ 的谱仅为 $\{1\}$。其预解式在外域有展开 $\sum_{n\ge0} x^n\lambda^{-n-1}$，内域有展开 $-\sum_{n\ge0}x^{-n-1}\lambda^n$。a) 以 $\alpha=N$ 表明它是 $(\lambda-1)^{-1}$ 次数至多 $N$ 的多项式。与 $\sum_{n\ge0}q^n(\lambda-1)^{-n-1}$ 比较，得 $q^N=0$。

c) 法文条件是对每个 $x\in G$ 正、负幂都满足 $o(n)$，并非只要求一个蕴含式。在该条件下若 $g$ 模根为 1，则 $g=1+q$ 且 $q$ 拟幂零，由 b) 取 $N=1$ 得 $q=0$。群同态的核平凡即单射。若只要求题面读成的蕴含式，取双数代数及由 $1+\epsilon$（$\epsilon^2=0$、$\epsilon\ne0$）生成的离散循环子群。除单位外每个元素的正、负幂范数均线性增长，该蕴含式成立，但整个群模根为 1。

---
