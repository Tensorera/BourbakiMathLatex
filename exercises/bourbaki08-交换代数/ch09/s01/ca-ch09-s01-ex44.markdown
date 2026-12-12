## 题面

**第 44 题**

设 A 是一个环。

**a)** 集合 $\hat{\mathbf{U}}(\mathbf{A})$——由 $\mathrm{U}(\mathbf{A})$ 中坐标为幂零且除有限多个外皆为零的元素组成——是环 $\mathrm{U}(\mathbf{A})$ 的一个理想。对每个 $n \in \mathbf{J}$，它在 $\mathrm{F}_n$ 与 $\mathrm{V}_n$ 下稳定。

**b)** 设 $\boldsymbol{a} \in \hat{\mathbf{U}}(\mathbf{A})$。则元素 $\mathrm{E}(\boldsymbol{a})$（$\Lambda(\mathbf{A})$ 中的元素）是 T 的一个多项式。它在 $-1$ 处的值是 A 的一个可逆元；对每个 $n \in \mathbf{J}$，它也是 $-1$ 处多项式 $\mathrm{E}(\mathrm{V}_n\boldsymbol{a})$ 的值。

**c)** 若 $\boldsymbol{a} \in \mathrm{U}(\mathbf{A})$ 且 $\boldsymbol{b} \in \hat{\mathbf{U}}(\mathbf{A})$，以 $\langle \boldsymbol{a}, \boldsymbol{b} \rangle$ 表示 $-1$ 处多项式 $\mathrm{E}(\boldsymbol{a}\boldsymbol{b})$ 的值。这样就定义了一个从 $\mathrm{U}(\mathbf{A}) \times \hat{\mathbf{U}}(\mathbf{A})$ 到 $\mathbf{A}^*$ 中的 Z -双线性映射，且有

$$
\begin{array}{l} \langle \mathbf {F} _ {n} \boldsymbol {a}, \boldsymbol {b} \rangle = \langle \boldsymbol {a}, \mathbf {V} _ {n} \boldsymbol {b} \rangle \\ \langle \mathbf {V} _ {n} \boldsymbol {a}, \boldsymbol {b} \rangle = \langle \boldsymbol {a}, \mathbf {F} _ {n} \boldsymbol {b} \rangle \quad \text { for every } n \in \mathbf {J}. \end{array}
$$

## 解答

**a)** 一个有用的等价刻画是，$a\in\widehat U(A)$ 当且仅当 $E(a)$ 是常数项 $1$、其余系数全幂零的多项式。正向由有限积立即得出。反向令 $J$ 为多项式的正次系数生成的理想，它有限生成且幂零。由习题 43 的三角递推，第 $n$ Witt 坐标是把指标 $j$ 的级数系数赋权 $j$ 的权 $n$ 整多项式。若给定多项式次数为 $D$、$J^s=0$，则当 $n>D(s-1)$ 时每个非零候选项都至少含 $s$ 个正次系数，故坐标为零。各坐标亦属 $J$。这也说明 $\widehat U(A)$ 是加法子群：在级数端普通乘积仍有上述性质，普通倒数是关于有限生成幂零理想的有限几何级数。

用习题 37 展开任意 $a$ 与有限支撑的 $b$，再用习题 36(d)，每对单项的乘积为
$$
V_n\tau(a_n)V_m\tau(b_m)
=(n,m)\,V_{nm/(n,m)}
 \tau(a_n^{m/(n,m)} b_m^{n/(n,m)}).
$$
若固定 $m$ 且 $b_m^s=0$，$n\ge ms$ 时该积为零。故与全部 $b$ 相乘时仅有限多个 $n$ 有贡献；每个所得单项属 $\widehat U(A)$，它们的和也属之。得理想性。$V_n$ 只移指标，$F_n V_m\tau(b_m)=(n,m)V_{m/(n,m)}\tau(b_m^{n/(n,m)})$，故两种运算均保持此理想。

**b)** $E(a)$ 有限且在 $-1$ 处值为 $\prod_m(1-a_m)$，每个因子是单位。$V_n$ 只把指标 $m$ 换成 $nm$，所以在 $-1$ 处该积不变。

**c)** 理想性使配对定义良好。由习题 43，Witt 加法在 $E$ 下转为普通乘法，因而配对对两个加法变量均转为 $A^\times$ 的群运算。投影公式 $xV_n(y)=V_n(F_n(x)y)$ 可在泛环按鬼分量核对后特化。用它把任一有 $V_n$ 的积移出 $V_n$，再用 b) 的取值不变式，即得两条伴随关系。

---
