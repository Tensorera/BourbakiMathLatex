## 题面

设 $p \in \mathbb{N}$ 是一个素数， $C_p$ 为级为 $p$ 的、关于 $\mathbf{Q}$ 的分圆扩张， $\zeta \in C_p$ 为一个本原 $p$ 次单位根， $n$ 为一个整数。记

$$
\mathrm{X} _ {n} (\zeta) = \sum_ {\alpha \in \mathbf {Z} / p \mathbf {Z}} \zeta^ {\alpha^ {n}}.
$$

a) 计算 $d = [\mathbf{Q}(\mathbf{X}_n(\zeta)) : \mathbf{Q}]$ 。确定扩张 $\mathbf{Q}(\mathbf{X}_n(\zeta))$ （ $\mathbf{Q}$ 上的）的伽罗瓦群，以及 $\mathbf{X}_n(\zeta)$ 的共轭元。

b) 设 $T^{d} + a_{1}T^{d-1} + \cdots + a_{d}$ 为 $\mathbf{X}_{n}(\zeta)$ 在 Q 上的极小多项式。证明 $a_{1} = 0$ .

c) 假设 $n > 1$ 且 $p \equiv 1 \pmod{n}$ 。证明 $a_2 = -\frac{n(n - 1)p}{2}$ （当 $\frac{p - 1}{n}$ 为偶数时），而 $a_2 = \frac{np}{2}$ （当 $\frac{p - 1}{n}$ 为奇数时）。

d) 假设 $p \equiv 1 \pmod{n}$ 。设 $\beta \in \mathbf{F}_p^*$ 是这样一个元素，其在 $\mathbf{F}_p^* / \mathbf{F}_p^{*n}$ 中的剩余类是一个生成元。设 $\mu$ 为方程在 $\mathbf{F}_p^n$ 中的解的个数，该方程为 $\sum_{i=1}^{n} \beta^{i-1} \mathbf{X}_i^n = 0$ 。证明 $a_n = \frac{(-1)^n p(\mu - p^{n-1})}{p-1}$ .

e) 计算 $a_3$ ，其中 $n = 3$ 且 $p = 7, 13, 19$ .

\*1 域 $\mathbf{Q}_p$ （即 $p$ -进数域）在其代数闭包中的最大完全分歧扩张是一个具有相同性质的特征为 0 的域。\*

## 解答

以下按 $n\ge1$ 理解题意。$n<0$ 时 $0^n$ 无定义，而若令 $0^0=1$，则 $n=0$ 时 $X_0=p\zeta$，其迹不为零。

**a)** 令 $d=\gcd(n,p-1)$，$H=(\mathbf F_p^\times)^n$。幂映射在每个非零像上的纤维有 $d$ 个元素，因而
$$
X_n(\zeta)=1+d\sum_{a\in H}\zeta^a.
$$
分圆群 $\mathbf F_p^\times$ 的 $b$ 作用后把 $H$ 换成 $bH$。不同陪集的和不可能相等，因为 $\zeta^0,\ldots,\zeta^{p-1}$ 的有理系数线性关系仅由全系数相等的关系生成。故稳定子为 $H$，所求次数为 $d$，群为循环商 $\mathbf F_p^\times/H$，共轭元由 $bH$ 逐一给出。

**b)** 对所有陪集求和，共轭元总和为 $d+d\sum_{a\ne0}\zeta^a=0$，故 $a_1=0$。

**c)** 此时 $d=n$。令 $M$ 为 $x^n+y^n=0$ 在 $\mathbf F_p^2$ 中的解数。若 $-1\in H$，则固定任意 $x\ne0$ 时有 $n$ 个 $y$，故 $M=1+n(p-1)$；若 $-1\notin H$，则 $M=1$。前一条件等价于 $(p-1)/n$ 为偶数。设 $S_2$ 为各共轭元平方之和，则
$$
S_2=\frac{n}{p-1}\sum_{b\in\mathbf F_p^\times}\sum_{x,y\in\mathbf F_p}\zeta^{b(x^n+y^n)}
=\frac{n}{p-1}(pM-p^2).
$$
由于 $a_1=0$，Newton 恒等式给出 $a_2=-S_2/2$。代入两个 $M$ 值即为所求。

**d)** 令 $Q(x)=\sum_{i=1}^n\beta^{i-1}x_i^n$。各共轭元的积为 $\sum_{x\in\mathbf F_p^n}\zeta^{Q(x)}$，该值是有理数。把它在所有分圆自同构下平均，得 $(p\mu-p^n)/(p-1)$。乘以 $(-1)^n$ 就是 $a_n$。

**e)** 分别取 $p=7,13,19$ 时的 $\beta$ 为 $3,2,2$。三个加数的非零值分别在互异陪集 $H,\beta H,\beta^2H$ 中，且 $-1\in H$，故只可能三项同时为零或同时非零。非零时除以第一项，计数化为每个 $u\in H$ 选 $v\in\beta H$ 使 $-1-v\in\beta^2H$。逐个检验的结果为
$$
\begin{array}{c|l|l|l}
 p&\beta H&\beta^2H&v\\\hline
 7&3,4&2,5&4\\
 13&2,3,10,11&4,6,7,9&3\\
 19&2,3,5,14,16,17&4,6,9,10,13,15&3,5,14
\end{array}
$$
每组三个非零值在原方程中有 $3^3$ 个原像。因此 $\mu$ 分别为 $55,109,487$，由 d) 得 $a_3$ 分别为 $-7,65,-133$。

---
