## 题面

a) 设 g 是一个具有连续 $k^{th}$ 导数的函数，定义在 ]0, +∞[ 上，$g^{(k)}$ 在此区间上递减且 $\lim_{x\to+\infty}g^{(k)}(x)=0$ 。证明：方程 $u(x+1)-u(x)=g(x)$ 存在唯一的解 u ，它具有递增的 $k^{th}$ 导数（在 ]0, +∞[ 上）且在一点取给定值（利用 exerc. 1 b)）。

b) 设 $\alpha$ 是任意实数。设 $S_{\alpha}$ 是定义在 $]0, +\infty[$ 上、满足关系式

$$
\mathrm{S} _ {\alpha} (x + 1) - \mathrm{S} _ {\alpha} (x) = x ^ {\alpha}
$$

使 $S_{\alpha}(1) = 0$ ，此外，$S_{\alpha}$ 的以 $(\alpha + 1)^{+}$ 的整数部分为阶的导数是递增的（由 $a$ )，它是唯一的函数）。证明

$$
\mathrm{S} _ {\alpha} ^ {\prime} (x) - \mathrm{S} _ {\alpha} ^ {\prime} (1) = \alpha \mathrm{S} _ {\alpha - 1} (x),
$$

以及

$$
\mathrm{S} _ {\alpha} \left(\frac {x}{p}\right) + \mathrm{S} _ {\alpha} \left(\frac {x + 1}{p}\right) + \dots + \mathrm{S} _ {\alpha} \left(\frac {x + p - 1}{p}\right) = \frac {1}{p ^ {\alpha}} \mathrm{S} _ {\alpha} (x) + \mathrm{C} _ {\alpha}
$$

对每个整数 $p \geqslant 1$ 成立，其中 $C_{\alpha}$ 是常数，当 $\alpha \neq -1$ 时它等于

$$
\left(\frac {1}{p ^ {\alpha}} - p\right) \frac {S _ {\alpha + 1} ^ {\prime} (1)}{\alpha + 1}
$$

（cf.~VII, p.318, prop. 2 与 VI, p.~291, exerc. 3）。

## 解答

a) 记 \(\Delta u(x)=u(x+1)-u(x)\)。\(p=g^{(k)}\) 非负递减，趋于零。习题 1 给出连续递增的 \(V\) 满足 \(\Delta V=p\)，且这类解相差常数（级数局部一致收敛，因而 \(V\) 连续）。若 \(k=0\) 已完成。若 \(k\ge1\)，取 \(U^{(k)}=V\)，则 \(\Delta U-g\) 是次数小于 \(k\) 的多项式。差分把次数至多 \(k\) 的多项式满射到次数小于 \(k\) 的多项式，因为 \(\Delta x^j\) 的最高项为 \(jx^{j-1}\)。故可加一个次数至多 \(k\) 的多项式消除此误差，只把 \(U^{(k)}\) 改变一个常数，仍递增。另加常数给定点值。若有两解，其 \(k\) 阶导数相差常数，故两解之差为多项式，又因差分为零而周期，只能为常数。定值保证唯一。

b) 取 \(k=\lfloor(\alpha+1)^+\rfloor\)。当 \(\alpha<0\)，\(k=0\)，\(x^\alpha\) 本身递减并趋零；当 \(\alpha>0\) 非整数时，\(k\) 阶导数是正系数乘负次幂；当 \(\alpha\) 为非负整数时，此阶导数为零。故 a) 均适用。

若 \(\alpha>0\)，函数 \((S'_\alpha(x)-S'_\alpha(1))/\alpha\) 满足指数为 \(\alpha-1\) 的方程、归一化及阶数 \(k-1\) 的单调性，故即为 \(S_{\alpha-1}\)。若 \(\alpha<0\)，由习题 1 b) 的级数可逐项求导（导数级数局部一致绝对收敛），得
\[
S'_\alpha(x)=-\alpha\sum_{n=0}^\infty(x+n)^{\alpha-1}.
\]
除以 \(\alpha<0\) 后为递增函数，故同样由唯一性得微分关系。若 \(\alpha=0\)，\(S_0(x)=x-1\)，关系直接成立。

记 \(T_\alpha(x)=\sum_{j=0}^{p-1}S_\alpha((x+j)/p)\)。比较 \(T_\alpha(x+1)\) 与 \(T_\alpha(x)\)，中间项相消得 \(\Delta T_\alpha=p^{-\alpha}x^\alpha\)。又 \(T_\alpha\) 的第 \(k\) 阶导数递增，故由 a) 有 \(T_\alpha=p^{-\alpha}S_\alpha+C_\alpha\)。当 \(\alpha\ne-1\)，对指数 \(\alpha+1\) 的这个恒等式求导，代入 \(S'_{\alpha+1}=(\alpha+1)S_\alpha+S'_{\alpha+1}(1)\)，即得
\[
C_\alpha=(p^{-\alpha}-p)S'_{\alpha+1}(1)/(\alpha+1).
\]

---
