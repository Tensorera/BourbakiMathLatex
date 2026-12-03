## 题面

**第 9 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

沿用上一习题的记号，并进一步假设 g 是幂零的。

**a)** 证明可以选取基 $(e_{1},\ldots,e_{n})$ ，使得对任意一对 $(i,j)$ ，$[e_{i},e_{j}]$ 是诸 $e_{h}$ （ $h > \sup(i,j)$ ）的线性组合。以下假设诸 $e_{i}$ 满足此条件。对 $i=1,\ldots,n$ 选取 p 的幂 $q(i)$ 使 $\operatorname{ad}(e_{i})^{q(i)} = 0$ ，并置 $z_{i} = e_{i}^{q(i)}, A = k[z_{1},\ldots,z_{n}]$ ，参见习题 8. b)。设 $\rho : g \to gl(V)$ 是 g 的线性表示。假设 $\rho(e_{i})$ 对 $i = 1,\ldots,n$ 幂零。证明 $\rho(x)$ 对一切 $x \in g$ 幂零。（对 $n = \dim g$ 作归纳论证，并化归到 $\rho$ 不可约的情形。证明在此情形 $\rho(e_{n}) = 0$ ，然后应用归纳假设。）

**b)** 设 $\rho_1: \mathfrak{g} \to \mathfrak{gl}(V_1)$ 与 $\rho_2: \mathfrak{g} \to \mathfrak{gl}(V_2)$ 是 $\mathfrak{g}$ 的两个线性表示。假设 $V_1$ 与 $V_2$ 均 $\neq 0$ ，且 $V_1 = V^{\lambda_1}(\mathfrak{g}), V_2 = V^{\lambda_2}(\mathfrak{g})$ ，其中 $\lambda_1$ 与 $\lambda_2$ 是 $\mathfrak{g}$ 上的两个函数，参见第 3 节。证明：若 $\lambda_1(e_i) = \lambda_2(e_i)$ 对 $i = 1, \ldots, n$ 成立，则 $\lambda_1 = \lambda_2$ ，且存在一个非零 $\mathfrak{g}$ -同态，从 $V_1$ 到 $V_2$ （把 $b$ 应用于 $\mathfrak{g}$ -模 $V = \mathcal{L}(V_1, V_2)$ ，并用 Engel 定理证明 $V$ 含有非零的 $\mathfrak{g}$ -不变元）。推出：若此外 $V_1$ 与 $V_2$ 还是单模，则它们同构。

**c)** 假设 k 代数闭。设 R 是 g 的不可约表示的等价类全体所成的集。若 $\rho \in R$ ，置

$$
x _ {\rho} = (x _ {\rho} (1), \dots , x _ {\rho} (n)) \in k ^ {n},
$$

其中 $x_{\rho}(i)$ 是 $\rho(e_{i})$ 的唯一特征值。证明 $\rho \mapsto x_{\rho}$ 是从 R 到 $k^{n}$ 的双射。（单性由 c) 得出，满性由习题 8 d) 得出。）由此推出下列结论：

**(i)** 对 A 的任一极大理想 $\mathfrak{m}$ ，U/mU 模其根基的商是矩阵代数。

**(ii)** $\mathfrak{g}$ 的任一不可约表示的次数都是 $p$ 的幂（这由 (i) 及 $[\mathrm{U} / \mathfrak{mU}:k]$ 是 $p$ 的幂这一事实得出）。

**(iii)** 每个从 A 到 k 的同态都可唯一扩张为从 C 到 k 的同态（利用 C/mC 包含于 U/mU 的中心之中这一事实，而该中心是剩余域为 k 的局部 k-代数）。

**(iv)** 存在整数 N ≥ 0，使 $x^{p^{N}} \in A$ 对一切 $x \in C$ 成立（这由 (iii) 得出）。$^{6}$

## 解答

---
