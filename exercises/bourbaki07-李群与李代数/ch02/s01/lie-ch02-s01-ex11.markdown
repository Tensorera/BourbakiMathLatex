## 题面

**第 11 题** ¶

设 E 为双代数，I 为有限集。给定一组基 $(e_{\alpha})$

它由 $\alpha$ 中的元素 $\mathbf{N}^{\mathrm{I}}$ 编号，并满足：

**(i)** $e_{0} = 1$；

**(ii)** 对所有 $c(e_{\gamma}) = \sum_{\alpha + \beta = \gamma} e_{\alpha} \otimes e_{\beta}$，有 $\gamma \in \mathbf{N}^{\mathrm{I}}$。

条件 (ii) 蕴含，作为余代数，E 同构于 $\mathrm{TS}(\mathrm{K}^{\mathrm{I}})$ 的对称张量余代数 $\mathrm{K}^{\mathrm{I}}$（参见《代数》，第 IV 章，§ 5，第 7 号）。

**(a)** 令 $\mathrm{E}' = \mathrm{Hom}(\mathrm{E},\mathrm{K})$ 为 $\mathbf{E}$ 的对偶代数，令 $\Lambda = \mathrm{K}[[(\mathrm{X}_i)_{\mathrm{i}\in I}]]$ 为关于由 I 编号的不定元 $\mathbf{X}_i$ 的形式幂级数代数。对所有 $u\in \mathrm{E}'$，令 $\phi_u$ 为形式幂级数

$$
\sum_ {\alpha} u (e _ {\alpha}) x ^ {\alpha},
$$

其中 $x^{\alpha} = \prod_{i\in I}\mathrm{X}_{i}^{\alpha (i)}$

证明 $u \mapsto \phi_u$ 是从 $E'$ 到 $\Lambda$ 的同构，并且这个同构将 $E'$ 上的逐点收敛拓扑映到 $\Lambda$ 上的乘积拓扑。

**(b)** 令 $c_{\alpha \beta \gamma}$ 为代数 $E$ 关于基 $(e_{\alpha})$ 的结构常数。则

$$
e _ {\alpha} e _ {\beta} = \sum_ {\gamma} c _ {\alpha \beta \gamma} e _ {\gamma}.
$$

用 x 代替 $(\mathbf{X}_{i})_{i\in\mathbb{I}}$，用 y 代替 $(\mathbf{Y}_{i})_{i\in\mathbb{I}}$，其中 $Y_{i}$ 是新的不定元。证明，存在关于变量 x、y 的形式幂级数族 $f(\boldsymbol{x},\boldsymbol{y})=(f_{i}(\boldsymbol{x},\boldsymbol{y}))_{i\in\mathbb{I}}$，使得

$$
\boldsymbol {f} (\boldsymbol {x}, \boldsymbol {y}) ^ {\gamma} = \sum_ {\alpha , \beta} c _ {\alpha \beta \gamma} \boldsymbol {x} ^ {\alpha} \boldsymbol {y} ^ {\beta} \quad \text { for   all } \gamma \in \mathbf {N} ^ {\mathrm{I}},
$$

其中如上记 $x^{\alpha} = \prod_{i} X_{i}^{\alpha(i)}$，对于 $y^{\beta}$ 和 $f(x, y)^{\gamma}$ 也作类似记号。

证明 $f(x, y)$ 是 $K$ 上维数为 $n = \text{Card}(I)$ 的形式群律，其意义见第 I 章 § 1 习题 24†；定义这个形式群律到李代数 $P(E)$ 的李代数同构，其中 $e_{\alpha}$（满足 $|\alpha| = 1$）构成一组基。

**(c)** 反之，证明 K 上关于 x、y 的每个形式群律都可由上述步骤得到，并且所得结果在同构意义下唯一。

**(d)** 当 K 是 Q-代数时，将上述结果应用于在 K 上具有有限基的李代数 g 的包络双代数。推出存在以 g 为李代数的形式群律（且在同构意义下唯一）。

**(e)** 明确给出与单参数形式群律 $f(x, y) = x + y$（分别为 $f(x, y) = x + y + xy$）相对应的双代数。

## 解答

**(a)** 因 $(e_\alpha)$ 是基，$\phi_u=\sum_\alpha u(e_\alpha)x^\alpha$ 确定并可任意指定 $u$。卷积的系数为
$$
(uv)(e_\gamma)=\sum_{\alpha+\beta=\gamma}u(e_\alpha)v(e_\beta),
$$
正是幂级数乘积。逐点收敛等价于在每个 $e_\alpha$ 上收敛，因为每个向量只涉及有限个基元素，故对应于系数的乘积拓扑。

**(b)** 设 $X_i$ 对应于从 $E$ 取出 $e_{\delta_i}$ 系数的线性形式，其中 $\delta_i$ 在第 $i$ 坐标为 $1$，其余为 $0$。在两套变量中定义
$$
f_i(x,y)=\sum_{\alpha,\beta}c_{\alpha\beta,\delta_i}\,x^\alpha y^\beta .
$$
更一般地，乘法的对偶将 $\phi_u$ 送到系数为 $u(e_\alpha e_\beta)$ 的二元级数。这一映射保持乘法，因为 $c(ab)=c(a)c(b)$；按每个 $(\alpha,\beta)$ 计算，仅涉及有限项。将其应用到 $X^\gamma=\prod_iX_i^{\gamma(i)}$，就给出所求 $f(x,y)^\gamma$ 的公式。

单位恒等式给出 $f(x,0)=x$、$f(0,y)=y$，其中线性部分为 $x+y$。乘法结合性给出 $f(f(x,y),z)=f(x,f(y,z))$（逐个比较 $e_\alpha e_\beta e_\lambda$ 的系数）。形式逆由逐次比较齐次次数构造：令第一阶为 $-x$，此后 $f(x,\iota(x))=0$ 每阶对新项的系数为恒等。另一侧同理，结合性保证两逆相同。因此这是正式的形式群律。

对 $|\alpha|=1$，$e_\alpha$ 本原。比较 $c(\sum a_\alpha e_\alpha)$ 中两因子均有正次数的系数，任一 $|\alpha|\ge2$ 皆可分拆且该系数就是 $a_\alpha$，故本原元恰由 $e_{\delta_i}$ 张成。把形式群的坐标切向量 $v=(v_i)$ 送到 $\sum_i v_i e_{\delta_i}$。$f_i$ 的 $X_jY_k$ 系数为 $c_{\delta_j\delta_k,\delta_i}$；其反对称化正是 $[e_{\delta_j},e_{\delta_k}]$ 的系数，因此该切向同构保持李括号。

**(c)** 反过来，给出形式群 $f$ 后，令 $E$ 为以上述 $e_\alpha$ 为自由基的模，余乘法依照 (ii)，余单位取 $e_0$ 的系数。在 $e_\alpha e_\beta$ 中规定 $e_\gamma$ 的系数为 $[x^\alpha y^\beta]f(x,y)^\gamma$。因 $f$ 无常数项，只有 $|\gamma|\le|\alpha|+|\beta|$ 可能非零，所以乘积是有限和。单位、结合性及余乘法的乘法相容性分别由 $f$ 的单位、结合性以及 $f^{\gamma+\lambda}=f^\gamma f^\lambda$ 在系数上直接读出。由此恢复 b) 的原形式群律。换正式坐标（线性部分可逆）对应系数泛函的对偶变换；每个泛函仍有限支撑，因为无常数项的代换不降低总次数。这给出相应双代数之间的同构，也证明往返构造的唯一性。

**(d)** 当 $K$ 是 $\mathbb Q$-代数，$U(\mathfrak g)$ 的有序 PBW 单项式除以各指数的阶乘后构成满足 (ii) 的基，因而上述构造给出以 $\mathfrak g$ 为李代数的形式群律。反之，任一这样的形式群律给出的 $E$ 有按 $|\alpha|$ 滤过的相容滤子：乘法滤过来自 (c) 的总次数界，余乘法滤过来自 (ii)。其本原模为自由模，故第 10 题给出 $E\simeq U(\mathfrak g)$。由 (c) 中的双向对应，形式群律在同构意义下也唯一。

**(e)** 写 $e_n$ 为一元基，始终有 $c(e_n)=\sum_{i+j=n}e_i\otimes e_j$、$\varepsilon(e_n)=[n=0]$。对 $f=x+y$，有 $e_m e_n=\binom{m+n}m e_{m+n}$。对 $f=x+y+xy$，取 $(x+y+xy)^j$ 的系数，得到
$$
e_m e_n=\sum_{r=0}^{\min(m,n)}
\frac{(m+n-r)!}{(m-r)!(n-r)!r!}e_{m+n-r}.
$$
这些系数是多项式展开中的整数，因而在任意所给基环中有意义。

---
