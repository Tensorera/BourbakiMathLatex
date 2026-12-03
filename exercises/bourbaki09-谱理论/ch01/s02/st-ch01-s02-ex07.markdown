## 题面

设 A 为赋范代数。

**a)** 设 S 为 A 的非空有界子集。证明极限

$$
\varrho (\mathrm{S}) = \lim _ {n \to + \infty} \sup _ {x \in \mathrm{S} ^ {n}} \| x \| ^ {1 / n}
$$

存在，并且当 S 仅由单个元素 x 组成时，有 $\varrho(\mathrm{S}) = \varrho(x)$。我们称 $\varrho(\mathrm{S})$ 为子集 S 的谱半径。

**b)** 设 N 为 A 上与 A 的范数等价、且使赋以 p 之后的 A 仍为赋范代数的范数 p 全体所成的集合。设 X 为 A 的一个子集。为存在 $p \in N$ 使得对所有 $p(x) \leqslant 1$ 都有 $x \in X$，充要条件是存在实数 $c \geqslant 0$ 使得

$$
\sup _ {n \geqslant 1} \sup _ {x \in X ^ {n}} \| x \| \leqslant c.
$$

**c)** 证明

$$
\varrho (\mathrm{S}) = \inf _ {p \in \mathrm{N}} \sup _ {x \in \mathrm{S}} p (x).
$$

## 解答

a) 设 $a_n=\sup_{x\in S^n}\|x\|$。则 $a_{m+n}\le a_ma_n$，从乘法形式的 Fekete 引理得 $a_n^{1/n}$ 收敛到其下确界。若有某 $a_n=0$，以后均为零，结论也成立。单元素时是谱半径公式，非完备情形按赋范代数中相应的拓扑谱半径（可在完备化中计算）。

b) 原句的包含方向应反过来，即要求 $X\subset\{x:p(x)\le1\}$。例如 $X=\{0\}$ 满足所列有界条件，却不包含任何范数的单位球；若 $X=A$，原包含要求对任意范数皆成立，乘积有界条件一般失败。修正命题的必要性由次乘性及范数等价得到。

充分性：将 $A$ 添单位并用通常的单位化范数 $q_0$，设 $\Sigma=\{1\}\cup\bigcup_{n\ge1}X^n$，按假设是有界半群。定义 $q(y)=\sup_{s\in\Sigma}q_0(sy)$，它与 $q_0$ 等价。令 $p(a)$ 为左乘 $a$ 在赋以 $q$ 的单位化代数上的算子范数。由作用于单位和乘法界，$p$ 与原范数等价，且次乘。若 $a\in X$，则 $\Sigma a\subset\Sigma$，故 $q(ay)\le q(y)$，即 $p(a)\le1$。

c) 每个等价次乘范数都给 $\rho(S)\le\sup_{x\in S}p(x)$，由 $n$ 次幂及等价常数的 $n$ 次根趋于 1。反向取任何 $r>\rho(S)$，使 $r^{-1}S$ 的所有有限乘积在原范数中有界，再应用 b) 修正后的构造，得到 $\sup_{x\in S}p(x)\le r$。令 $r$ 降至谱半径即可。

---
