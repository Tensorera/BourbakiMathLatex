## 题面

**第 17 题** ¶

(a) 令 c 表示具有基 $(a, b, c)$ 的实可解李代数, 满足 $[a, b] = c$, $[a, c] = -b$, $[b, c] = 0$. 令 d 表示具有基 $(a, b, c, d)$ 的实可解李代数, 满足 $[a, b] = c$, $[a, c] = -b$, $[b, c] = d$, $[a, d] = [b, d] = [c, d] = 0$. 令 g 为实可解李代数. 若 g 含有非零元素 x, y, z, 满足 $[x, y] = z$ 且 $[x, z] = -y$, 则 g 含有同构于 c 或 d 的子代数.~(令 $a_{1} = y$, $b_{1} = z$, $c_{1} = [y, z]$; 递归地由 $a_{i}$$b_{i}$$c_{i}$$a_{i} = [a_{i-1}, c_{i-1}]$, $b_{i} = [b_{i-1}, c_{i-1}]$, $c_{i} = [a_{i}, b_{i}]$ 定义 . 考虑满足 $c_{k} = 0$ 的最小整数 k.)

**(b)** 设 g 和 $g^{*}$ 是实可解李代数, $\phi$ 是从 g 到 $g^{*}$ 的满射同态. 若 $g^{*}$ 含有同构于 c 或 d 的子代数, 则 g 也具有同样性质.

**(c)** 设 $\mathfrak{h}$ 是复可解李代数. 考虑 $\mathfrak{h}$ 的伴随表示的 Jordan-Hölder 列; 该列的商定义了 $\mathfrak{h}$ 的一维表示, 从而定义了 $\mathfrak{h}$ 上的线性形式. 这些只依赖于 $\mathfrak{h}$ 的线性形式称为 $\mathfrak{h}$ 的根. 若 $\mathfrak{h}'$ 是实可解李代数, 则 $\mathfrak{h}'$ 的根是  的根在 $\mathfrak{h}'$ 上的限制.$\mathfrak{h}' \otimes_{\mathbf{R}} \mathbf{C}$

然后令 G 为有限维单连通可解实李群, g 为其李代数. 证明以下条件等价: (α) exp₄ 是单射; (β) exp₅ 是满射; (γ) exp₆ 是双射; (δ) exp₇ 是从解析流形 L(G) 到解析流形 G 的同构; (ε) L(G) 不含同构于 c 或 d 的子代数; (ζ) L(G) 没有商代数含有同构于 c 的子代数; (η) g 的每个根都具有 $\phi + i\delta'$ 的形式, 其中 $\phi$, $\phi'$ 属于 $g^*$, 且 $\phi'$ 与 $\phi$ 成比例; (θ) 对所有 $x \in g$,  的唯一纯虚特征值 (在 C 中) 是 0.†

## 解答

记题中的两个模型为 $\mathfrak c,\mathfrak d$，并记 $\mathfrak n$ 为可解代数 $\mathfrak g$ 的幂零根。特征零时 $[\mathfrak g,\mathfrak g]\subset\mathfrak n$。

**(a)** 所给 $y,z$ 线性无关，且因 $y,z$ 都是括号而在 $\mathfrak n$ 中。按提示构造 $a_i,b_i,c_i$。由归纳与 Jacobi 恒等式，
$$
[x,a_i]=b_i,\qquad [x,b_i]=-a_i,\qquad [x,c_i]=0.
$$
随着 $i$ 增加，有关非零元素落入 $\mathfrak n$ 的愈来愈深的下中心项，故最终为零。取 $c_k=0$ 的最小 $k$。若 $a_k,b_k$ 非零，则由旋转关系线性无关且互相交换，连同 $x$ 张成 $\mathfrak c$。这里 $x$ 不可能在二者张成中，否则两个括号 $[x,a_k],[x,b_k]$ 均为零。若 $a_k=b_k=0$，则 $k>1$，而 $c_{k-1}\ne0$ 与 $a_{k-1},b_{k-1},x$ 交换。$a_{k-1},b_{k-1}$ 构成旋转平面，$x,c_{k-1}$ 在 $\operatorname{ad}x$ 下为零；后两者也独立，因为非零倍的 $x$ 不会与该平面交换。于是这四元恰张成 $\mathfrak d$。若 $a_k$ 或 $b_k$ 之一为零，旋转关系使两者都为零，故已穷尽。

**(b)** 在商的任一模型中，$\operatorname{ad}a$ 有纯虚本征值 $i$。将 $a$ 提到 $\mathfrak g$，由于原伴随算子在商上诱导该算子，其复谱也含 $i$。取本征向量的实、虚部分（可调整符号），得到满足 (a) 的实旋转对，从而原代数也含一个模型。

**(c) 代数条件。** 根在 $x$ 处的值正是三角化的 $\operatorname{ad}x$ 的本征值。写根为 $\lambda+i\mu$。没有非零纯虚本征值当且仅当每根有 $\ker\lambda\subset\ker\mu$，即 $\mu$ 是 $\lambda$ 的实倍。这给出 $(\eta)\Leftrightarrow(\theta)$。若 $(\theta)$ 失败，缩放相应的 $x$，其本征向量给出 (a) 的旋转关系；反向任一模型均给纯虚本征值，故 $(\varepsilon)\Leftrightarrow(\theta)$。若商含 $\mathfrak c$，原谱也含纯虚本征值。反向若 $\operatorname{ad}x$ 在复化上有非零纯虚本征值，该本征值在 $\mathfrak n_\mathbb C$ 上出现，因为 $\mathfrak g/\mathfrak n$ 交换。取 $\mathfrak n$ 中仍有此本征值的最深一个下中心项 $\mathfrak n_j$；在商掉 $\mathfrak n_{j+1}$ 后取相应的实旋转平面。它仍非零，且其括号在 $[\mathfrak n_j,\mathfrak n_j]\subset\mathfrak n_{j+1}$ 中，故在商中连同适当缩放的 $x$ 给出 $\mathfrak c$。这给出 $(\zeta)\Leftrightarrow(\theta)$。

**(c) 指数条件。** 证明 $(\theta)$ 蕴含解析双射，并同时证明若 $(\theta)$ 失败则不满射。对维数作归纳。非交换可解情形中，取非零、真交换理想 $\mathfrak a$（如最后一个非零导出项），对应闭单连通向量子群 $A$，而 $G/A$ 也单连通可解。对 $x\in\mathfrak g,a\in\mathfrak a$，在由 $A$ 和 $x$ 的一参数群生成的半直积中，求一参数曲线得到
$$
\exp(x+a)=\exp(x)\exp\left(\int_0^1e^{-t\operatorname{ad}x}a\,dt\right).
$$
例如先写左侧的一参数曲线的左平移部分为 $\int_0^s e^{t\operatorname{ad}x}a\,dt$，再将其移到 $\exp(sx)$ 的右边，即得此式。若 $(\theta)$ 成立，它在商上也成立。由归纳，给定群元素的商类有唯一对数 $\bar x$；取一个线性截面给其提升 $x$。在 $\mathfrak a$ 上，上式积分算子是 $f(\operatorname{ad}x)$，$f(z)=(1-e^{-z})/z$、$f(0)=1$。由谱映射和 $(\theta)$，它可逆。故对全群元素能唯一解出 $a$，且此逆由解析商对数、解析群运算及可逆矩阵求逆给出，因此解析。交换情形是向量群，归纳起点成立。

若 $(\theta)$ 失败而商上也失败，由归纳商的指数不满射，原指数亦不满射。若商上成立，则纯虚非零本征值出现在 $\operatorname{ad}x|_{\mathfrak a}$ 中，缩放 $x$ 使之为非零的 $2\pi i$ 整数倍。此时上式积分算子不满射。取 $a_0$ 在其像外，$\exp(x)\exp(a_0)$ 的任一对数必须投影为 $\bar x$（商指数唯一），因而只能形如 $x+a$，但上式排除了可能。这证明 $(\beta)\Rightarrow(\theta)$。

最后若 $(\theta)$ 失败，取 $x$ 如上并取对应实旋转平面中的非零 $y$，则 $e^{\operatorname{ad}x}y=y$ 而 $[y,x]\ne0$。因此 $\exp(tx)$ 的伴随公式给出 $\exp(x)$ 与 $\exp(sy)$ 对易，并有
$$
\exp(\operatorname{Ad}(\exp(sy))x)=\exp(x).
$$
但左侧的指数参数在 $s=0$ 的导数是 $[y,x]\ne0$，故指数不单射。于是 $(\alpha)\Rightarrow(\theta)$；而已证的 $(\theta)\Rightarrow(\delta)$ 显然蕴含单射、满射与双射。八条件遂等价。

---
