## 题面

¶ 称 k-代数 A 的一个增广是 k-代数的一个含幺同态 π : A → k；称 (A, π) 为增广 k-代数。该增广赋予 k 一个左 A-模结构。设 M 为左 A-模，N 为右 A-模；令

$$
\mathrm{H} _ {n} (\mathrm{A}, \pi ; \mathrm{N}) = \operatorname{Tor} _ {n} ^ {\mathrm{A}} (\mathrm{N}, k) \quad \text { and } \quad \mathrm{H} ^ {n} (\mathrm{A}, \pi ; \mathrm{M}) = \operatorname{Ext} _ {\mathrm{A}} ^ {n} (k, \mathrm{M}) \quad \text { for   every } \quad n \geqslant 0.
$$

a) 我们用 $\mathbf{M}_{(\pi)}$ (相应地， $\mathbf{N}_{(\pi)}$ ) 表示群 $\mathbf{M}$ (相应地， $\mathbf{N}$ )，赋予它由下式定义的 (A, A)-双模结构：

$$
a m a ^ {\prime} = \pi (a ^ {\prime}) a m (\text { resp. } a n a ^ {\prime} = n \pi (a) a ^ {\prime} \quad \text { for } \quad a, \quad a ^ {\prime} \in \mathbf {A}, \quad m \in \mathbf {M}, \quad n \in \mathbf {N}).
$$

证明 $k$ -模 $\mathbf{H}_0(\mathbf{A}, \pi; \mathbf{N})$ (相应地， $\mathbf{H}^0(\mathbf{A}, \pi; \mathbf{M})$ ，相应地 $\mathbf{H}^1(\mathbf{A}, \pi; \mathbf{M})$ )同构于练习26中定义的 $k$ -模 $\mathbf{H}_0(\mathbf{A}, \mathbf{N}_{(\pi)})$ (相应地， $\mathbf{H}^0(\mathbf{A}, \mathbf{M}_{(\pi)})$ ，相应地 $\mathbf{H}^1(\mathbf{A}, \mathbf{M}_{(\pi)})$ )。 $b)$ 我们现在假设 $\mathbf{A}$ 是一个投射 $k$ -模。使用标准分解 (X, p.～58) 定义 $k$ -同构 $\varphi_n: \mathbf{H}_n(\mathbf{A}, \mathbf{N}_{(\pi)}) \to \mathbf{H}_n(\mathbf{A}, \pi; \mathbf{N})$ 和 $\varphi^n: \mathbf{H}^n(\mathbf{A}, \mathbf{M}_{(\pi)}) \to \mathbf{H}^n(\mathbf{A}, \pi; \mathbf{M})$ （对所有 $n \geqslant 0$ ）。

c) 我们假设存在一个 $k$ -代数的同态 $\rho: \mathbf{A} \to \mathbf{A}^e$ ，使得 $\mathbf{A}^e$ 是一个投射右 $\mathbf{A}$ -模，且使得 $\mathbf{A}^e$ 中由 $\rho(\text{Ker } \pi)$ 生成的左理想等于同态 $\mathbf{A} \otimes_k \mathbf{A}^* \to \mathbf{A}$ （由 $\mathbf{A}$ 中的乘法所定义）的核。证明对于每一个 $(\mathbf{A}, \mathbf{A})$ -双模 $\mathbf{Q}$ 及每个整数 $n \geqslant 0$ 有 $k$ -同构 $\mathrm{H}_n(\mathbf{A}, \pi; \mathbf{Q}) \to \mathrm{H}_n(\mathbf{A}, \mathbf{Q})$ (相应地， $\mathrm{H}^n(\mathbf{A}, \pi; \mathbf{Q}) \to \mathrm{H}^n(\mathbf{A}, \mathbf{Q})$ )，这里 $\mathbf{Q}$ 被视为右侧（相应地，左侧）的 $\mathbf{A}$ -模，且经由同态 $\rho$ 。（使用 $\mathbf{X}$ ，第109页的典范同态。）

d) 证明以下情形满足c)的假设条件：

$\alpha)$ A 是（在 $k$ 上的）群 $\mathbf{G}$ 的代数， $\rho$ 定义为 $\rho(e_g) = e_g \otimes e_{g-1}$ 。

β) A 是投射 k-模 V 的张量（相应地，对称）代数；ρ 由下式定义

$$
\rho (v) = v \otimes 1 - 1 \otimes v.
$$

\* γ) A 是 k 上李代数 g 的包络代数，作为 k-模是自由的；我们有

$$
\rho (x) = x \otimes 1 - 1 \otimes x \quad \text { for } \quad x \in \mathfrak {g}
$$

(利用LIE I，§2，第7号中定理1的推论5)。

δ) A 是域 k 上光滑代数群 G 的函数环；我们取

$$
\rho (f) = \sum_ {i = 1} ^ {k} f _ {i} ^ {\prime} \otimes f _ {i} ^ {\prime \prime}, \quad \text { where } \quad f (g h ^ {- 1}) = \sum_ {i = 1} ^ {k} f _ {i} ^ {\prime} (g) f _ {i} ^ {\prime \prime} (h) \quad \text { for } \quad g, h \in G. *
$$

设g是交换环k上的李代数，U是其包络代数。我们赋予k以对应于g的平凡表示的左U-模结构。设N为右g-模，M为左g-模，n为整数≥0；我们令

$$
\mathrm{H} _ {n} (\mathfrak {g}, \mathrm{N}) = \operatorname{Tor} _ {n} ^ {\mathrm{U}} (\mathrm{N}, k) \quad \text { and } \quad \mathrm{H} ^ {n} (\mathfrak {g}, \mathrm{M}) = \operatorname{Ext} _ {\mathrm{U}} ^ {n} (k, \mathrm{M}).
$$

a) $k$ -模 $\mathbf{H}_0(\mathfrak{g}, \mathbf{N})$ (相应地， $\mathbf{H}^0(\mathfrak{g}, \mathbf{M})$ )同构于 $\mathbf{N}/\mathbf{Ng}$ （相应地，$\mathbf{M}$ 的由被 $\mathfrak{g}$ 所零化的元素组成的子模）。我们用 $\mathbf{Z}^1(\mathfrak{g}, \mathbf{M})$ (相应地， $\mathbf{B}^1(\mathfrak{g}, \mathbf{M})$ ) 表示子 $k$ -模（$\mathrm{Hom}_k(\mathfrak{g}, \mathbf{M})$ 的），它由元素 $f$ （满足 $f([x, y]) = xf(y) - yf(x)$ ，对 $x, y \in \mathfrak{g}$ ）组成（相应地，由元素 $f_m$ （对 $m \in \mathbf{M}$ ，满足 $f_m(x) = xm$ ，对 $x \in \mathfrak{g}$ ）组成）。证明 $\mathbf{H}^1(\mathfrak{g}, \mathbf{M})$ 与商 $\mathbf{Z}^1(\mathfrak{g}, \mathbf{M})/\mathbf{B}^1(\mathfrak{g}, \mathbf{M})$ 等同。

b) 我们现在假设 $\mathfrak{g}$ 是一个自由 $k$ -模。证明 $k$ -模 $\mathbf{H}^n(\mathfrak{g}, \mathbf{M})$ 与复形 $\mathbf{C}(\mathfrak{g}, \mathbf{M})$ 的同调模等同，其中对于 $p \geqslant 0$ , $\mathbf{C}^p(\mathfrak{g}, \mathbf{M})$ 是这样的 $k$ -模：它由从 $\mathfrak{g}^p$ 到 $\mathbf{M}$ 的交替多重线性映射组成， $\mathbf{C}^p(\mathfrak{g}, \mathbf{M}) = 0$ 当 $p < 0$ ，其微分由以下公式给出

$$
\begin{array}{r l} d f (x _ {1}, \dots , x _ {p + 1}) = & \sum_ {1 \leqslant i \leqslant p + 1} (- 1) ^ {i + 1} x _ {i}. f (x _ {1}, \dots , \hat {x} _ {i}, \dots , x _ {p + 1}) \\ & + \sum_ {1 \leqslant i <   j \leqslant p + 1} (- 1) ^ {i + j} f ([ x _ {i}, x _ {j} ], x _ {1}, \dots , \hat {x} _ {i}, \dots , \hat {x} _ {j}, \dots , x _ {p + 1}) \end{array}
$$

当 $f \in C^{p}(\mathfrak{g}, \mathbf{M}), x_{1}, \ldots, x_{p+1} \in \mathfrak{g}$ （其中字母上的符号表示该字母应被省略）。

给出 $k$ -模 $\mathbf{H}_p(\mathfrak{g}, \mathbf{M})$ 的类似表达式。（使用 $\mathbf{X}$ ，第184页，练习21。） c) 我们假设 $\dim_k(\mathfrak{g}) = n < \infty$ 。证明 $\mathbf{H}^p(\mathfrak{g}, \mathbf{M}) = 0$ 对所有 $p \geqslant n + 1$ 且对每个 $\mathfrak{g}$ -模 $\mathbf{M}$ 成立，且存在一个 $\mathfrak{g}$ -模 $\mathbf{N}$ 使得 $\mathbf{H}^n(\mathfrak{g}, \mathbf{N}) \neq 0$ （取 $\mathbf{N} = \Lambda^n\mathfrak{g}$ ，其中 $\mathfrak{g}$ 通过公式

$$
x _ {*} \left(x _ {1} \wedge \dots \wedge x _ {n}\right) = \sum_ {i = 1} ^ {n} x _ {1} \wedge \dots \wedge x _ {i - 1} \wedge [ x, x _ {i} ] \wedge x _ {i + 1} \wedge \dots \wedge x _ {n};
$$

作用；证明 $df = 0$ 对所有 $f \in \mathbf{C}^{n-1}(\mathfrak{g}, \mathbf{N})$ 。

d) g 的伴随表示以及 g 在 M 上的表示定义了 g 在 C(g, M) 中的一个表示 θ，使得

$$
\left(\theta (x) f\right) \left(x _ {1}, \dots , x _ {p}\right) = x. f (x _ {1}, \dots , x _ {p}) - \sum_ {i = 1} ^ {p} f (x _ {1}, \dots , [ x, x _ {i} ], \dots , x _ {p})
$$

当 $f \in \mathbf{C}^p(\mathfrak{g}, \mathbf{M})$ , $x, x_1, \ldots, x_p \in \mathfrak{g}$ 。证明：对每个 $x \in \mathfrak{g}$ ， $\theta(x)$ 是复形 $\mathbf{C}(\mathfrak{g}, \mathbf{M})$ 的一个同伦于零的自同态（定义一个同伦 $i(x)$ ，令 $(i(x) f) (x_1, \ldots, x_p) = f(x, x_1, \ldots, x_p)$ ）。 \* 29) 我们沿用前一练习的记号；此外假设 $k$ 是特征零的域，且李代数 $\mathfrak{g}$ 是半单的（LIE, I, § 6）。设 M 是 $k$ 上有限维的 g-模。

a) 若 M 是单的且非平凡的，则 $H^{p}(g, M)=0$ 对每个 p\textgreater0 成立（与 M 相关联的 g 上的双线性形式是非退化的（LIE, I, § 6, n° 1, 命题 1）；注意乘以相应的 Casimir 元素（LIE, I, § 3, n° 7）在 k 中为零而在 M 上是双射的）。

b) 证明 $\mathbf{H}^{1}(\mathfrak{g},\mathbf{M}) = 0$ 对每个 $\mathbf{M}$ 成立（利用 $a$ ）以及 $\mathfrak{g} = \mathcal{D}\mathfrak{g}$ 这一事实。反之，一个 $k$ -李代数 $\mathfrak{h}$ （有限维的），若 $\mathbf{H}^{1}(\mathfrak{h},\mathbf{M}) = 0$ 对所有有限维 $\mathfrak{h}$ -模 $\mathbf{M}$ 成立，则它是半单的。

c) 我们赋予 k 对应于平凡表示的 g-模结构。证明：对每个 $p \geqslant 0$ ，k-向量空间 $H^{p}(g, k)$ 同构于 $C^{p}(g, k)$ 中由不变的交错 p-线性形式 f 组成的子空间，即满足

$$
\sum_ {i = 1} ^ {p} f (x _ {1}, \dots , [ x, x _ {i} ], \dots , x _ {p}) = 0 \quad \text { for   all } \quad x, x _ {1}, \dots , x _ {p} \in \mathfrak {g}.
$$

的形式。（由 g 的表示的半单性以及练习 28, d) 推出 $\mathbf{H}^p(\mathfrak{g}, k)$ 同构于 $\mathbf{H}^p(\mathbf{C}_{\theta}(\mathfrak{g}, k))$ ，其中 $\mathbf{C}_{\theta}(\mathfrak{g}, k)$ 是 $\mathbf{C}(\mathfrak{g}, k)$ 中被所有自同态 $\theta(x)$ （对 $x \in \mathfrak{g}$ ）零化的子复形；然后证明 $\mathbf{C}_{\theta}(\mathfrak{g}, k)$ 的微分为零。）

d) 由 c) 推出：对 k 上每个有限维 g-模 M， $\mathrm{H}^{2}(\mathrm{g},\mathrm{M})=0$ 。（证明 g 上每个不变双线性形式都是对称的，办法是归结到 g 为单且 k 为代数闭的情形。） \*

## 解答

### 第 27 题

**(a)** 令 $I=\ker\pi$。$H_0(A,\pi;N)=N/NI$，而 $H^0(A,\pi;M)=\{m:Im=0\}$。题定义的两个双模中，交换子恰为 $n(a-\pi(a))$（允许差一个负号），与 $A$ 交换的元素恰是上述不变元。由上一题 (a)，Hochschild 一上同调是满足
$$
d(ab)=a d(b)+\pi(b)d(a)
$$
的 $k$-导子模除去 $a\mapsto(a-\pi(a))m$。任意这样的导子在 $I$ 上限制为左 $A$-线性映射 $I\to M$；反之，$\ell:I\to M$ 延拓为 $d(a)=\ell(a-\pi(a))$，直接满足导子式。对 $0\to I\to A\to k\to0$ 应用 $\operatorname{Hom}_A(-,M)$，恰给同一个商，得所需一上同调同构。

**(b)** $k$ 的标准左 $A$-分解第 $p$ 项为 $A\otimes_k A^{\otimes p}$，在 $k$ 上有插入 $1$ 的收缩，且由 $A$ 的 $k$-投射性逐项为左 $A$-投射。微分的末面用 $\pi(a_p)$。应用 $\operatorname{Hom}_A(-,M)$，得到上一题的 Hochschild 上链公式，其中末项的右作用就是乘以 $\pi(a_p)$。应用 $N\otimes_A-$，得到 Hochschild 链公式，其中末面的左作用也就是乘以 $\pi(a_p)$。这些逐项恒等识别诱导 $\varphi^n,\varphi_n$。

**(c)** 令 $E=A^e$，$E$ 的右 $A$-作用由 $\rho$ 给出。左 $E$-线性的乘法映射 $E\to A$ 由题设给出 $E/E\rho(I)\simeq A$，即 $E\otimes_A k\simeq A$。若 $L\to k$ 为投射左 $A$-分解，$E_A$ 平坦使 $E\otimes_A L$ 正合，且标量延拓保持投射性，因此它分解左 $E$-模 $A$。有复形同构
$$
Q\otimes_E(E\otimes_A L)\simeq Q\otimes_A L,\qquad
\operatorname{Hom}_E(E\otimes_A L,Q)\simeq\operatorname{Hom}_A(L,Q).
$$
取同调并按题定方向取逆，就是两个典范同构。

**(d)** 四例可统一用 Hopf 代数恒等式。记 $\Delta(a)=\sum a_1\otimes a_2$、余单位 $\pi$、对极 $S$。则
$$
\rho(a)=\sum a_1\otimes S(a_2)^{\rm op}
$$
是代数同态。从 $A\otimes_k A$（第二因子带通常右作用）到 $E_A$ 的同构为
$$
b\otimes a\longmapsto (1\otimes b^{\rm op})\rho(a)
=\sum a_1\otimes(S(a_2)b)^{\rm op},
$$
逆映射把 $x\otimes y^{\rm op}$ 送到 $\sum x_2y\otimes x_1$。两复合用 $\sum S(a_1)a_2=\sum a_1S(a_2)=\pi(a)1$ 与余结合律消去中间因子，得恒等。其后作乘法得到 $b\pi(a)$，故乘法的核恰为此同构下 $A\otimes I$ 的像，即 $E\rho(I)$。若 $A$ 在 $k$ 上投射，该同构也给出 $E_A$ 投射。

- 群代数有 $\Delta(e_g)=e_g\otimes e_g$、$S(e_g)=e_{g^{-1}}$，余单位发送各 $e_g$ 到 $1$，且它在 $k$ 上自由。
- 张量、对称代数都将 $v$ 规定为原始元，即 $\Delta(v)=v\otimes1+1\otimes v$，$S(v)=-v$，$\pi(v)=0$。这些定义分别通过自由代数和交换自由代数的泛性质成立。张量幂与对称幂保持任意投射模的情形：从自由模的收缩得到各幂的收缩，自由模上的这些幂都有单项式基，故整个代数 $k$-投射。
- 包络代数同样将 $x\in\mathfrak g$ 规定为原始元。$\Delta$ 中两张量因子上的像交换，因而保李括号并延拓为代数同态；$S(x)=-x$ 延拓为反同态。Hopf 恒等式在生成元上成立并延拓。题设 $U$ 在 $k$ 上自由。
- 函数环有 $\Delta(f)(g,h)=f(gh)$、$S(f)(g)=f(g^{-1})$、$\pi(f)=f(1)$，均为群概形结构映射的拉回（公式可在任意基环扩张的点上理解）。因此 $\rho(f)(g,h)=f(gh^{-1})$。因 $k$ 为域，投射性自动成立。

### 第 28 题

**(a)** $U$ 的增广理想是由 $\mathfrak g$ 生成的左、右理想，故零次为 $N/N\mathfrak g$ 与被 $\mathfrak g$ 零化的元素。由第 27 题 (a)，一上同调为增广导子取商。把导子限制到 $\mathfrak g$，包络代数关系 $xy-yx=[x,y]$ 给出
$$
f([x,y])=xf(y)-yf(x).
$$
反过来，满足此式的 $k$-线性 $f$ 以增广导子公式唯一延拓到张量代数；它杀掉各定义关系，因这些关系的增广也为零，故杀掉它们生成的理想，下降到 $U$。内导子限制为 $x\mapsto xm$。这给出与 $Z^1/B^1$ 的同构。

**(b)** 当 $\mathfrak g$ 自由时，用 Chevalley–Eilenberg 分解 $U\otimes_k\bigwedge^p\mathfrak g$。其微分在 $u\otimes x_1\wedge\cdots\wedge x_p$ 上是两类项的和：第一类为 $(-1)^{i+1}u x_i$ 张量删去 $x_i$ 的楔积；第二类为 $(-1)^{i+j}u$ 张量把 $[x_i,x_j]$ 放到前面再接删去 $i,j$ 的楔积。微分平方为零，因为双乘项之差化为括号、与混合项抵消，三重括号项由 Jacobi 恒等式抵消。按 $U$ 的 PBW 次数加楔积次数过滤，关联分次复形是自由模上的对称代数的 Koszul 复形：括号项下降一个过滤次数，第一类成为乘以相应变量。它分解 $k$，因为有限基时是各变量的二项分解的张量，一般基时取有限子集的滤过直极限。过滤由非负次数开始且穷尽，故原复形也正合（对每个闭链逐次扣除最高过滤次数的边界）。各项自由，故这是左 $U$-投射分解。

取 $\operatorname{Hom}_U(-,M)$ 得到题给的上链微分。与右模 $N$ 张量，得到链项 $N\otimes_k\bigwedge^p\mathfrak g$；其微分按刚才两类项的公式，将 $u x_i$ 换成 $n x_i$、括号项中的 $u$ 换成 $n$。该复形的同调为 $H_p(\mathfrak g,N)$。

**(c)** 若 $\mathfrak g$ 有限维 $n$，上面分解在次数 $>n$ 消失。令 $N=\bigwedge^n\mathfrak g$ 带题给作用。对 $n>0$，每个 $(n-1)$-上链为某个 $f_v:(x_1,\ldots,x_{n-1})\mapsto v\wedge x_1\wedge\cdots\wedge x_{n-1}$，因为该映射从 $\mathfrak g$ 到对应 Hom 是同构。取基 $e_1,\ldots,e_n$，只需令 $v=e_j$，在整个基上算 $df_v$。第一和只有 $i=j$ 的项，值为 $\operatorname{tr}(\operatorname{ad}e_j)$ 乘基楔积。第二和只有涉及 $j$ 的项，按楔积符号每个 $i\ne j$ 贡献 $-[e_j,e_i]$ 的 $e_i$ 坐标乘基楔积，总和为相反数。故 $df_v=0$。于是 $H^n(\mathfrak g,N)=\operatorname{Hom}_k(\bigwedge^n\mathfrak g,N)\ne0$。若 $n=0$，$H^0(0,k)=k$。

**(d)** 定义 $i(x)f(x_1,\ldots,x_{p-1})=f(x,x_1,\ldots,x_{p-1})$，对零次取零。展开 $di(x)+i(x)d$：仅涉及 $x_i,x_j$ 的括号项和只由 $x_i$ 作用于系数的项各自两两抵消；剩下 $x$ 作用于系数的首项及 $[x,x_i]$ 的各项，恰为所列 $\theta(x)$. 因此 $\theta(x)=di(x)+i(x)d$，且它与 $d$ 交换。

### 第 29 题

**(a)** 令 $\mathfrak s$ 为 $\mathfrak g$ 中补于表示核的半单理想，故 $M$ 忠实地表示 $\mathfrak s$。迹型 $B(x,y)=\operatorname{tr}_M(xy)$ 在其上非退化（半单李代数忠实表示的迹型判据）；若表示核非零，应在此 $\mathfrak s$ 上使用迹型。取互为 $B$ 对偶的一组基 $x_i,y_i$，Casimir 元 $c=\sum_i x_i y_i$ 中央于 $U(\mathfrak g)$：迹型不变使对偶张量不变，另一互补理想与之交换。$c$ 在平凡模 $k$ 上为零，但在 $M$ 上迹为 $\dim\mathfrak s\ne0$，故它作为单模的非零自同态可逆。在平凡模的投射分解上，乘以 $c$ 提升零同态，故链同伦于零；对 Hom 复形预合成它等于在 $M$ 端乘 $c$。因此 $c$ 在上同调上同时为零和可逆，所需上同调消失。

**(b)** 对平凡单模 $k$，$H^1(\mathfrak g,k)=(\mathfrak g/[\mathfrak g,\mathfrak g])^*=0$。其他单模用 (a)，再对组成列应用长正合列，得所有有限维模的一上同调为零。反过来，若 $\mathfrak h$ 的这个消失性对所有有限维模成立，则每个有限维 $\mathfrak h$-模扩张都分裂：取一个 $k$-线性截面 $s:V\to E$，其偏差 $x\mapsto (v\mapsto xs(v)-s(xv))$ 是 $\operatorname{Hom}_k(V,W)$ 值一上循环，其中 $W$ 是子模，对角李作用；一余边界的消失允许修正截面为线性的 $\mathfrak h$-映射。应用到伴随模，根基 $\mathfrak r$ 有不变补 $\mathfrak s$。两者都是理想，故相互交换；而 $H^1(\mathfrak h,k)=0$ 使 $\mathfrak h$ 完全，所以 $\mathfrak r=[\mathfrak r,\mathfrak r]$。根基可解，故 $\mathfrak r=0$，即 $\mathfrak h$ 半单。

**(c)** 由特征零下的完全可约性，有限维 $\mathfrak g$-模上取不变元正合。因此不变上链子复形的上同调为原上同调的不变元。第 28 题 (d) 说明原上同调上的作用为零，故这就是全部上同调。对平凡系数，有公式
$$
2\,df(x_1,\ldots,x_{p+1})
=\sum_i(-1)^{i+1}(\theta(x_i)f)(x_1,\ldots,\widehat{x_i},\ldots,x_{p+1}).
$$
展开右边，每对 $i<j$ 的括号恰出现两次；移到首参数并用反对称性后，两次的符号均为 $(-1)^{i+j}$，即左边公式。因此在特征零下不变上链的微分为零，所求同构成立。

**(d)** 每个不变双线性形式都是对称的。可扩张到代数闭包检验对称性，并将 $\mathfrak g$ 分解为单理想的直和。不同理想间的项消失，因为各理想等于自身括号且相互交换；一个单理想上的不变双线性形式由 Killing 型及 Schur 引理是 Killing 型的倍数。于是没有非零不变交替二形式，(c) 给出 $H^2(\mathfrak g,k)=0$。其他单模由 (a)，用组成列的长正合列推广到每个有限维模。

---
