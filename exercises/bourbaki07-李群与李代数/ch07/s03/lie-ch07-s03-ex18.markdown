## 题面

**第 18 题** ¶

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 g 是李代数，h 是 g 的嘉当子代数，Ug（相应地 Uh）是 g（相应地 h）的包络代数。Ug 上的线性形式 $\varphi$ 称为中心的，若它在 [Ug, Ug] 上为零，即若 $\varphi(a.b) = \varphi(b.a)$ 对一切 $a, b \in Ug$ 成立。

$a)$ 设 $x, y \in \mathfrak{g}$ 。假设存在 $s \in \operatorname{Aut}_e(\mathfrak{g})$ 使得 $s(x) = y$ 。证明

$$
\varphi (x ^ {n}) = \varphi (y ^ {n})
$$

对一切 $n \in \mathbf{N}$ 与每个中心线性形式 $\varphi$ （$\mathrm{Ug}$ 上的）成立。

**b)** 设 $\varphi$ 是 Ug 上的中心线性形式，它在 Uh 上的限制为零。证明 $\varphi = 0$ 。（可以假设 k 代数闭。由 a) 推出此时 $\varphi(x^{n}) = 0$ 对一切 $n \in N$ 及一切正则的 $x \in g$ 成立；用稠密性论证去掉正则性假设。）

**c)** 证明 $Ug = [Ug, Ug] + Uh$ 。

$d$ ) 设 V 是半单 $\mathfrak{g}$ -模。证明 V 作为 $\mathfrak{h}$ -模半单。特别地，$V^{\lambda}(\mathfrak{h}) = V_{\lambda}(\mathfrak{h})$ 对一切 $\lambda \in \mathfrak{h}^{*}$ 成立。

**e)** 设 $V'$ 是半单 g-模。假设 V 与 $V'$ 作为 h-模同构。证明它们作为 g-模同构。（若 $a \in Uh$ ，注意 $\operatorname{Tr}(a_{\mathrm{V}}) = \operatorname{Tr}(a_{\mathrm{V}'})$ 。）利用 b) 或 c) 推出 $\operatorname{Tr}(x_{\mathrm{V}}) = \operatorname{Tr}(x_{\mathrm{V}'})$ 对一切 $x \in Ug$ 成立，并借助《代数学》第八章得出结论。

若 k 代数闭，则假定“V 与 V' 是 h-同构的”等价于说 $\dim\mathrm{V}_{\lambda}(\mathfrak{h})=\dim\mathrm{V}_{\lambda}^{\prime}(\mathfrak{h})$ 对一切 $\lambda\in\mathfrak{h}^{*}$ 成立。

## 解答

**(a)** 当 $\operatorname{ad}_{\mathfrak g}z$ 幂零时，其在 $U_{\mathfrak g}$ 上的延拓导子在每个 PBW 滤过层上幂零：在一个有界长度的乘积上，用 Leibniz 法则迭代，足够高阶必有一个因子被消去。因此相应指数在 $U_{\mathfrak g}$ 上有定义。对任意 $u\in U_{\mathfrak g}$，中心线性形式 $\varphi$ 消去所有 $[z,v]$，故指数级数在应用 $\varphi$ 后只剩常数项。于是 $\varphi$ 在每个生成指数及其乘积下不变。取 $u=x^n$ 即得等式。

**(b)** 可将 $\varphi$ 扩张到代数闭包，仍为中心形式且消去 $U_{\mathfrak h}$ 的扩张。此时任意正则 $x$ 属于一个与 $\mathfrak h$ 初等共轭的 Cartan 子代数，由（a）得 $\varphi(x^n)=0$。对固定 $n$，它是 $x$ 的多项式函数，由正则集稠密可去掉正则条件。特征零下，PBW 对称化的各齐次部分由 $x^n$ 张成（用极化公式），合起来张成全部包络代数，所以 $\varphi=0$。

**(c)** 若 $[U_{\mathfrak g},U_{\mathfrak g}]+U_{\mathfrak h}$ 是真子空间，可在其商上取非零线性形式，拉回给出（b）所排除的非零形式。因此它等于全部。

**(d)** 在半单模 $V$ 上，表示像 $\rho(\mathfrak g)$ 是约化代数：根基与全体的括号消去每个简单分量，故在忠实像中根基中央。$\rho(\mathfrak h)$ 是该像的 Cartan 子代数，由 §2 定理 2 推论 3，它交换且其作用算子全半单。交换半单算子生成的结合代数是有限个可分域的积（或扩到代数闭包同时对角化并下降），所以 $V$ 限制到 $\mathfrak h$ 仍半单。特别地，广义权空间等于真正的特征权空间。

**(e)** 两模的迹之差是中心线性形式，且因限制同构，它消去 $U_{\mathfrak h}$。由（b），全包络代数上的迹相同。令 $R$ 为 $U_{\mathfrak g}$ 在 $V\oplus V'$ 的端同态代数中的像。它有这个忠实半单模，故是有限维半单结合代数。每个简单块的中央身份幂等元，在任一模上的迹就是同型分量的维数；特征零下此数确定该块唯一简单模的重数。两模迹相等，所以所有重数相等，因而同构。在代数闭域上，由（d）限制的 $\mathfrak h$-模分解为线性权的一维模，故同构恰等价于各权空间维数相同。

---
