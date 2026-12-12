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

**(a)** 先由 Engel 定理给 $\mathfrak g$ 的伴随模选完整旗 $F_i=\langle e_i,\ldots,e_n\rangle$ 且 $[\mathfrak g,F_i]\subseteq F_{i+1}$，即得所需基。取各 $q(i)$ 足够大便得到相应中心元。题面（a）后半在原书单列为（b）。对其中的表示，按组成列化归简单模：若所有次商上的 $\rho(x)$ 幂零，本身也幂零。简单模上，$e_n$ 中央，$\rho(e_n)$ 的核非零且是子模，因为它幂零；故它作用为零。商掉 $ke_n$，其余基保持同类条件，按 $\dim\mathfrak g$ 归纳，得所有 $\rho(x)$ 幂零。

**(b)** 在 $H=\operatorname{Hom}_k(V_1,V_2)$ 上，$e_i$ 的作用是左乘 $\rho_2(e_i)$ 减右乘 $\rho_1(e_i)$。因二者的单一本征值相同，标量抵消，余下两个可交换幂零算子的差，故幂零。由（a），整个 $\mathfrak g$ 的作用均幂零，Engel 定理给非零不变元 $h\in H$，即模同态。对任何 $x$，$\operatorname{im}h\ne0$ 是 $V_1,V_2$ 中相应表示的非零次商／子模，故 $x$ 在它上的唯一本征值既是 $\lambda_1(x)$ 又是 $\lambda_2(x)$，得到 $\lambda_1=\lambda_2$。若两模简单，$h$ 必为同构。

**(c)**（原书（d））现设 $k$ 代数闭。简单模由广义权分解只能有一项，并且 $e_i^{q(i)}$ 的标量值等于 $x_\rho(i)^{q(i)}$。任给坐标 $t_i$，令 $\alpha(z_i)=t_i^{q(i)}$，由第 8 题（d）得到简单模。因 $q(i)$ 是 $p$ 的幂，Frobenius 的幂在 $k$ 上单射，故它的坐标就是 $t_i$。唯一性来自（b）。

**(i)** 每个极大理想 $\mathfrak m$ 的余域为 $k$。有限维代数 $B=U/\mathfrak mU$ 恰有一个简单模同构类，由 Artin–Wedderburn 定理，$B/\operatorname{rad}B$ 即一个矩阵代数。

**(ii)** $B$ 的左正则模的每个组成因子都是该唯一简单模，所以其维数是简单模维数的整数倍。由 PBW 自由基，$\dim B=\prod_i q(i)$ 是 $p$ 的幂，从而简单模维数也是 $p$ 的幂。

**(iii)** 每个 $\alpha:A\to k$ 由唯一简单模的中央作用产生一个扩张。若另有 $\gamma:C\to k$ 扩张 $\alpha$，第 8 题（d）给出实现它的简单模；由已经证明的唯一性，其中央作用与原来相同。因此扩张唯一。

**(iv)** 在有限型 $k$-代数 $C\otimes_A C$ 中，任一闭点等价于一对在 $A$ 上相同的 $k$-点；由（iii）这两点相同。因此对每个 $c\in C$，$c\otimes1-1\otimes c$ 在全部闭点处消失，由零点定理是幂零元。对有限多个生成 $C$ 的 $A$-代数生成元统一选取 $p^N$ 消去这些差，Frobenius 随即给对所有 $c$ 有 $c^{p^N}\otimes1=1\otimes c^{p^N}$。再在 $L\otimes_K L$（$K=\operatorname{Frac}A,\ L=\operatorname{Frac}C$）中读此等式。由选一个含 $1$ 的 $K$-基可知，元素 $a\in L$ 满足 $a\otimes1=1\otimes a$ 时必在 $K$，故 $c^{p^N}\in K$。它又整于 $A$，而 $A$ 为整闭多项式环，遂得 $c^{p^N}\in A$。

---
