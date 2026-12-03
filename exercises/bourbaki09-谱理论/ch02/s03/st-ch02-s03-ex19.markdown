## 题面

在第 II 章的所有习题中，我们按照 II，第 236 页推论 3，把 $R^{n}$（相应地，$(\mathbf{R}/\mathbf{Z})^{n}$、$Z^{n}$）的对偶与 $R^{n}$（相应地，$Z^{n}$、$(\mathbf{R}/\mathbf{Z})^{n}$）等同。对 $R^{n}$ 中的 x 与 y，我们记 $x \cdot y = \sum_{i} x_{i} y_{i}$。我们置 T = R/Z，并给 T 赋以其实 Lie 群结构（LIE，III，第 105 页，命题 11）。我们常把函数 f 的 Fourier 变换记作 $\widehat{f}$。

对 $f \in \mathrm{L}^1(\mathbf{R})$，我们用 $\mathrm{A}_f$ 表示 $\mathrm{L}^1(\mathbf{R})$ 中由 $f$ 生成的闭子代数。

**a)** 存在 $f \in \mathrm{L}^{1}(\mathbf{R})$ 使得 $A_{f}$ 是 $\mathrm{L}^{1}(\mathbf{R})$ 的真极大子代数。

在下文中，我们假设 $f \in \mathrm{L}^{1}(\mathbf{R})$ 是使得 $A_{f}$ 为 $\mathrm{L}^{1}(\mathbf{R})$ 的真极大子代数的函数。

**b)** 我们记 $S = \{0\} \cup \widehat{f}(\mathbf{R}) \subset \mathbf{C}$。证明函数 $z \mapsto \overline{z}$ 不是 S 上多项式函数的一致极限。（首先证明 C-S 不是连通的。）

**c)** $\mathrm{L}^{1}(\mathbf{R})$ 中由 f 与 $\widetilde{f}$ 生成的子代数在 $\mathrm{L}^{1}(\mathbf{R})$ 中稠密。

**d)** f 的 Fourier 变换是单射的且在 R 上不取零值。（证明 S 不可能有两个有界的连通分支。）

## 解答

**a)** 取练习 17 的 $f(x)=2e^{-x}1_{(0,\infty)}(x)$。该练习 b)、h) 说明 $A_f=L^1(\mathbf R_+)$ 是真极大闭子代数。

以下设 $A_f$ 为真极大闭子代数。记 $X=\mathbf R\cup\{\infty\}$ 为单点紧化，令 $F:X\to S$ 为延拓的 Fourier 变换，$F(\infty)=0$。所有 $\widehat g$（$g\in L^1$）也在 $\infty$ 处置零。

先确定 $F$ 的纤维。若 $F(s)=F(t)$ 且 $s\ne t$，则
$$
A_f\subset B_{s,t}=\{g:\widehat g(s)=\widehat g(t)\}.
$$
$B_{s,t}$ 是真闭子代数，因可用紧频谱光滑截断区分 $s,t$，故极大性迫使 $A_f=B_{s,t}$。若再有另一对不同的点 $u,v$ 满足 $F(u)=F(v)$，且 $\{u,v\}\ne\{s,t\}$，同理得 $A_f=B_{u,v}$。但是可对有限点任意指定 Fourier 值，无穷远值固定为零。选取在 $s,t$ 处相同、在 $u,v$ 处不同的指定值，即得两个子代数不同。故 $F$ 或是单射，或恰好只把一对点粘合。由于 $X$ 紧，$S$ 分别同胚于圆周，或由一个圆周粘合两点所得的两个圆周的楔和。

**b)** 由 Jordan 曲线定理，圆周的情形中 $\mathbf C\setminus S$ 有一个有界分支。楔和的情形中也有有界分支，且至少有两个。可取两条只在粘合点相交的 Jordan 曲线。它们的内部若相离，则两个内部都给出有界区域。若一条嵌入另一条的闭内部，则内曲线的内部与两条曲线之间的非空区域给出至少两个有界分支。这里用到每条去掉粘合点后的曲线作为连通集，完全落在另一条曲线的内部或外部。

取一个有界分支 $U$。若多项式 $p_n$ 在 $S$ 上一致趋于 $\overline z$，因 $\partial U\subset S$，最大模原理使 $p_n$ 在 $\overline U$ 上一致 Cauchy。其极限在 $U$ 全纯、在 $\overline U$ 连续，而且边界值为 $\overline z$。实部与虚部分别由调和函数的最大值原理等于 $\Re z$ 与 $-\Im z$，故极限在 $U$ 是 $\overline z$，与全纯性矛盾。

**c)** 卷积对合 $\widetilde f(x)=\overline{f(-x)}$ 满足 $\widehat{\widetilde f}=\overline{\widehat f}$。若 $\widetilde f\in A_f$，则它由无常数项的 $f$ 的卷积多项式在 $L^1$ 中逼近。Fourier 变换把它变成在 $S$ 上一致逼近 $\overline z$ 的多项式，违反 b)。故把 $\widetilde f$ 加到生成元中所得的闭子代数严格包含 $A_f$，由极大性必为全代数。

**d)** 若 $\mathbf C\setminus S$ 有两个不同有界分支 $U_1,U_2$，对任一这样的 $U$ 考虑如下闭子代数 $C_U$。要求 $\widehat g$ 在 $X$ 上沿 $F$ 的纤维恒定，使之下沉为 $S$ 上的连续函数，且此函数在 $\partial U$ 上的值可连续延拓到 $\overline U$、在 $U$ 中全纯。定义满足乘加封闭性。纤维条件在一致极限下保持，而延拓的唯一性及最大模估计保证全纯延拓条件也在一致极限下保持，故 $C_U$ 在 $L^1$ 中闭。多项式均满足上述条件，故 $A_f\subset C_U$。

对 $a\in\mathbf C\setminus S$，由 $S$ 是 $f$ 在环境代数单位化中的谱，$r_a(f)$ 有定义，其中 $r_a(z)=(z-a)^{-1}+a^{-1}$。由于 $r_a(0)=0$，该元素属于原代数，其 Fourier 变换是 $r_a\circ F$。若 $a\in U$，$r_a(f)\notin C_U$。否则把延拓去掉常数再乘 $z-a$，得到在 $\overline U$ 连续而在 $U$ 全纯的函数，在边界上恒为 $1$，却在 $a$ 处为零，矛盾。因此 $C_U$ 为真子代数。若 $a\in U_2$，则 $a\notin\overline{U_1}$，故 $r_a(f)\in C_{U_1}\setminus C_{U_2}$。于是 $C_{U_1}$ 与 $C_{U_2}$ 不同，这与两者因极大性都等于 $A_f$ 矛盾。

这排除了两个圆周的楔和，故 $F$ 在 $X$ 上单射。限制到 $\mathbf R$ 给出 $\widehat f$ 的单射性，并且 $0=F(\infty)$ 不会在有限点再次取得。

---
