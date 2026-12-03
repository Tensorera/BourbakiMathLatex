## 题面

a) 在第 2 小节的记号下，设 $x_{i}$ ( $1 \leqslant i \leqslant n$ ) 是 E 中满足 $f(x_{i}) = 0$ 的元素；证明有 $i_{j}(x_{1} \otimes x_{2} \otimes \cdots \otimes x_{n}) = 0$ 。特别地，若 F 是 E 上的一个双线性型，满足 F( $x_{i}, x_{j}$ ) = 0 （对 $i > j$ ），则有 $i_{x_{1}}^{\mathrm{F}}(x_{2} \otimes x_{3} \otimes \cdots \otimes x_{n}) = 0$ 。

b) 在第 3 小节命题 3 的记号下，设 $x_i$ ( $1 \leqslant i \leqslant n$ ) 是 E 中满足 $F(x_i, x_j) = 0$ （对 $i > j$ ）的元素。证明我们有 $\overline{\lambda}_{\mathrm{F}}(\rho_{\mathrm{Q}'}(x_1) \ldots \rho_{\mathrm{Q}'}(x_n)) = \rho_{\mathrm{Q}}(x_1) \ldots \rho_{\mathrm{Q}}(x_n)$ （利用 $a$ ) 及第 2 小节的公式 (10)）。

c) 假设 A 是特征 $\neq 2$ 的体；对 E 上的每个二次型 Q，令 $\mu_{\mathrm{Q}}$ 为映射 $\overline{\lambda}_{\mathrm{F}}$ （从 C(Q) 到 $\wedge$ E 上），它对应于 $F(x, y) = \frac{1}{2}\Phi(x, y)$ 。证明：若诸向量 $x_i$ ( $1 \leqslant i \leqslant n$ ) 两两正交，则有

$$
\mu_ {\mathrm{Q}} (x _ {1} x _ {2} \dots x _ {n}) = x _ {1} \wedge x _ {2} \wedge \dots \wedge x _ {n}.
$$

由此推出：若 $y_{i}$ ( $1 \leqslant i \leqslant n$ ) 是 $n$ 个任意向量，则有

$$
n! \mu_ {0} ^ {- 1} (y _ {1} \wedge y _ {2} \wedge \dots \wedge y _ {n}) = \sum_ {\sigma \in \mathfrak {S} _ {n}} \varepsilon_ {\sigma} y _ {\sigma (1)} y _ {\sigma (2)} \dots y _ {\sigma (n)}.
$$

## 解答

**(a)** 递推关系 $i_f(x\otimes t)=f(x)t-x\otimes i_f(t)$ 给出
$$
i_f(x_1\otimes\cdots\otimes x_n)=
\sum_{j=1}^n(-1)^{j-1}f(x_j)x_1\otimes\cdots\widehat{x_j}\cdots\otimes x_n.
$$
各 $f(x_j)=0$ 时右端为零。此处题面的 $i_j$ 指 $i_f$。按本节 $i_x^F=i_{F(x,-)}$ 的定义，特例所用方向应为 $F(x_i,x_j)=0$ 对 $i<j$ 成立。

**(b)** 取上述修正后的方向，按 $n$ 归纳，由公式（10）
$$
\lambda_F(x_1\otimes t)=(x_1\otimes -+i_{x_1}^F)\lambda_F(t).
$$
归纳假设使 $\lambda_F(t)=t$，(a) 消去第二项，过渡到 Clifford 代数即得等式。若依题面取 $i>j$，则所述特例及等式通常不成立。例如对二维空间取 $Q=0$，令 $F(e_1,e_2)=1$，其余基对取值为零。此时 $\bar\lambda_F(\rho_{Q'}(e_1)\rho_{Q'}(e_2))=e_1\wedge e_2+1$。

**(c)** 对称 $F=\Phi/2$ 在两两正交的向量之间消失，故可应用 (b)（其中目标二次型为零），即得 $\mu_Q(x_1\cdots x_n)=x_1\wedge\cdots\wedge x_n$。若右端的交错和取值于 $C(Q)$，最后一式左端应为 $n!\mu_Q^{-1}$；题面的 $\mu_0^{-1}$ 是 $Q=0$ 时的式子。两端均为交错多线性映射，故可在给定向量张成的有限维空间的一组正交基上比较。遇重复基向量，两端均为零；对于互异基向量，每一项经 Clifford 反交换关系整理后都等于原顺序的乘积，故和为其 $n!$ 倍。这也涵盖 $n!$ 在域中为零的情形。

---
