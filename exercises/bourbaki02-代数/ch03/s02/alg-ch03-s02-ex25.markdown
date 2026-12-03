## 题面

设 A 为一个环（不管交换与否），并设 $\sigma$ 为 A 的一个自同态。在加法乘积群 $\mathbf{E} = \mathbf{A}^{\mathbf{N}}$ 上定义一个内部合成律，写作 $(\alpha_{n})(\beta_{n}) = (\gamma_{n})$ ，其中 $\gamma_{n} = \sum_{p + q = n}\alpha_{p}\sigma^{p}(\beta_{q})$ （约定 $\sigma^0 (\xi) = \xi$ ）。

(a) 证明这个合成律与 E 上的加法一起，在 E 上定义了一个环结构，并以序列 $(\alpha_{n})$ （其中 $\alpha_{0}=1$ 和 $\alpha_{n}=0$ ，对 $n\geqslant1$ ）为单位元 e。把每个 $\xi\in A$ 对应到元素 $(\alpha_{n})\in E$ （满足 $\alpha_{0}=\xi,\alpha_{n}=0$ ，对 $n\geqslant1$ ）的映射是 A 到一个

E 的子环，并与之等同。于是我们记 $\sum_{n=0}^{\infty} \alpha_n X^n$ 而不是

$$
u = \sum_ {n = 0} ^ {\infty} \alpha_ {n} X ^ {n} \neq 0.
$$

$(\alpha_{n})$ ，并且 $\mathbf{X}^{p}\beta = \sigma^{p}(\beta)\mathbf{X}^{p}$ 对所有 $\beta \in \mathbf{A}$ 成立；若 $u = \sum_{n=0}^{\infty} \alpha_{n}\mathbf{X}^{n} \neq 0$ ，则最小整数 $n$ （使得 $\alpha_{n} \neq 0$ ）称为 $u$ 的阶，记作 $\omega(u)$ 。

(b) 若 A 是一个没有零因子的环，且 $\sigma$ 是 A 到 A 的一个子环上的同构，证明 E 是一个无零因子的环，并且

$$
\omega (u v) = \omega (u) + \omega (v)
$$

对 $u \neq 0$ 和 $v \neq 0$ 。

(c) $u = \sum_{n=0}^{\infty} \alpha_n X^n$ 可逆的必要充分条件是 $\alpha_0$ 在 A 中可逆。

(d) 假设 A 是一个域，且 $\sigma$ 是 A 的一个自同构。证明 E 具有一个左分式域（I，§ 9，习题 15），并且在这个域 F 中，每个元素 $\neq0$ 都可以唯一地写成 $uX^{-h}$ 的形式，其中 u 是 E 中阶为 0 的元素。

## 解答

**(a)** 使用本书的含幺环同态约定，$\sigma(1)=1$。乘法的分配性来自 $\sigma$ 的可加性。对三个级数的任意次数 $n$，无论怎样结合，其系数都等于有限和

$$
\sum_{p+q+r=n}\alpha_p\,\sigma^p(\beta_q)\,\sigma^{p+q}(\delta_r),
$$

因为 $\sigma^p$ 保持积且 $\sigma^p\sigma^q=\sigma^{p+q}$。因此乘法结合。常数列 $1$ 从左右相乘都保持各项，故为单位元。常数列构成与 $A$ 同构的子环。写 $X$ 为次数 $1$ 上系数为 $1$ 的单项式，公式给出 $\alpha X^p$ 正是次数 $p$ 上系数为 $\alpha$ 的单项式，且 $X^p\beta=\sigma^p(\beta)X^p$。所以可用所给级数记号，各非零元的阶就是其最小非零系数指标。若允许不保持单位的环自同态，题中的单位元结论一般错误，例如 $\sigma=0$ 时 $X\cdot1=0$。

**(b)** 设 $u,v$ 的阶分别为 $r,s$，首个非零系数分别为 $\alpha_r,\beta_s$。低于 $r+s$ 的系数都为零，而在 $r+s$ 次唯一可能的非零贡献是 $\alpha_r\sigma^r(\beta_s)$。因 $\sigma$ 单射且 $A$ 无零因子，该乘积非零。因此 $uv\ne0$ 且 $\omega(uv)=r+s$。

**(c)** 取常数项是到 $A$ 的环同态，所以若 $u$ 可逆，其常数项 $\alpha_0$ 必可逆。反过来，若 $\alpha_0$ 可逆，写 $u=\alpha_0(1-z)$，其中 $z$ 无常数项。乘法公式表明 $z^j$ 的次数小于 $j$ 的系数全为零。所以 $w=\sum_{j\geqslant0}z^j$ 可逐系数定义。由有限部分和的几何恒等式，逐系数有 $(1-z)w=w(1-z)=1$。于是 $u$ 的逆为 $w\alpha_0^{-1}$。

**(d)** 构造 $F$ 为所有整数指标且指数有下界的形式级数，沿用同一乘法公式，这次允许 $p,q$ 为整数并用 $\sigma$ 的整数次幂。对每个固定的总指数，两个支集的下界保证求和有限。与 (a) 同样归并三个指标，乘法结合。$F$ 包含 $E$，且 $X$ 的逆是指数为 $-1$、系数为 $1$ 的单项式。

任一非零级数最小指数为 $k\in\mathbf Z$，可唯一写为 $uX^k$，其中 $u\in E$ 的常数项非零。这由右乘单项式 $X^k$ 只移动系数指标即可看出。由于 $A$ 是域，(c) 保证 $u$ 可逆，因此 $F$ 是除环。写 $h=-k$ 即得题中的标准形。若 $h\geqslant0$，则 $uX^{-h}=X^{-h}\sigma^h(u)$，其中 $\sigma$ 逐系数作用，因而此元是左分式 $(X^h)^{-1}\sigma^h(u)$。若 $h<0$，该元已在 $E$ 中，也是分母为 $1$ 的左分式。所以 $F$ 就是一个左分式域。

---
