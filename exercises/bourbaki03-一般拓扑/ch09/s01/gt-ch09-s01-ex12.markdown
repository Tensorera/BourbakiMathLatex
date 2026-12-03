## 题面

¶ 设 X 是一个完全正则空间，βX 是它的斯通–切赫紧化。

a) 设 $f$ 是 $\beta X$ 上的一个有限连续实值函数，使 $f(x) > 0$ 对所有 $x \in X$ 成立，且使集 $A = \overline{f}^1(0) \subset \beta X - X$ 非空。那么存在点的序列 $(a_n)$ （属于 $X$ ），使数列 $\lambda_n = f(a_n) > 0$ 严格递减，且 $\lim_{n \to \infty} \lambda_n = 0$ 。对每个整数 $n > 0$ ，设 $I_n$ 是以 $\lambda_n$ 为中心的开区间（在 $R_+^*$ 中），使得闭区间 $\overline{I}_n$ 两两不相交，并令 $M_n = \overline{f}^1(I_n) \cap X$ 。对每个子集 $H$ ⊂ $N$ ，令 $M_H$ 为诸 $M_n$ （其中 $n \in H$ ）的并；对每个滤子 $\mathfrak{F}$ （在 $N$ 上且比弗雷歇滤子更细），令 $\mathfrak{F}'$ 表示滤子（在 $X$ 上），它以诸 $M_H(H \in \mathfrak{F})$ 为基。证明 $\mathfrak{F}'$ 是完全正则滤子（习题 8），并且若 $\mathfrak{F}_1, \mathfrak{F}_2$ 是两个不同的超滤子（在 $N$ 上），其中每个都比弗雷歇滤子更细，则 $X$ 上不存在比 $\mathfrak{F}_1', \mathfrak{F}_2'$ 中每个都更细的滤子。由此推出 Card $(A) \geqslant 2^{2\text{Card}(N)}$ [利用习题 8 d) 与第 I 章，§ 4，习题 5]。

b) 假设 X 是无限且离散的。证明由 $\beta\mathbf{X}$ 的一致结构在 X 上诱导的一致结构是有限分划的一致结构（第 II 章，§ 2，第 2 号及 § 4，习题 12）[利用习题 11 b)]。由此证明 Card $(\beta\mathbf{X}) = 2^{2^{\operatorname{Card}(\mathbb{N})}}$ （参看第 I 章，§ 4，习题 5）。证明 X 上存在连续实值函数 $f \geqslant 0$ ，使 $\overline{f}^{1}(0)$ 非空且含于 $\beta\mathbf{X} - \mathbf{X}$ 。

c) 在与 b) 相同的假设下，证明：若 A 是 $\beta X$ 的一个无限闭子集，则 $\operatorname{Card}(A) \geqslant 2^{2\operatorname{Card}(N)}$ 。[首先证明存在点的无限序列 $(a_{n})$ （属于 A ），且对每个 n 存在邻域 $V_{n}$ （$a_{n}$ 在 $\beta X$ 中的），诸 $V_{n}$ 两两不相交；由此推出定义在诸 $a_{n}$ 所成的集 D 上的每个有界实值函数 f 都可以扩张为 $\beta X$ 上的连续函数；为此，考察定义在 X 上的实值函数 g ，使 $f(a_{n})$ 是它在 $X \cap V_{n}$ 每点处的值。于是断言 $\overline{D} \subset A$ 同胚于 D 的斯通–切赫紧化（参看 § 4，习题 17）。]

## 解答

---
