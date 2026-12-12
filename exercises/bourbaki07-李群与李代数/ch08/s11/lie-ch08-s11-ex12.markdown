## 题面

**第 12 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 g 是半单的。令 $x \in g$，并令 s（分别地 n）为 x 的半单（分别地幂零）分量。令 $a_{x}$（分别地 $a_{s}$）为 x（分别地 s）在 g 中的交换子。

**a)** 证明 $n$ 是半单代数 $\mathcal{D}(\mathfrak{a}_s)$ 的幂零元素，且 $n$ 在 $\mathfrak{a}_s$ 中的交换子等于 $\mathfrak{a}_x$。由此推出 $\dim \mathfrak{a}_x < \dim \mathfrak{a}_s$（若 $n \neq 0$，即若 $x$ 不是半单的）。

**b)** 证明 $\dim \mathfrak{a}_x = \mathrm{rk}(\mathfrak{g})$ 当且仅当 $n$ 是 $\mathcal{D}(\mathfrak{a}_s)$ 的主幂零元素。

**c)** 置 $\mathrm{G} = \mathrm{Aut}_{e}(\mathfrak{g})$。证明对所有 $\lambda \in k$，存在 $\sigma_{\lambda} \in G$ 使得 $\sigma_{\lambda}x = s + \lambda^{2}n$。（证明：若 $n \neq 0$，则存在一个 $sl_{2}$ 三元组（在 $a_{s}$ 中），其第一分量为 n，由此得到一个同态 $\varphi : \mathbf{SL}(2, k) \to \mathbf{G}$；取 $\sigma_{\lambda}$ 为在 $\varphi$ 下 $\mathbf{SL}(2, k)$ 的适当对角元素的像。）由此推出 s 属于 G.x 在 Zariski 拓扑中的闭包。

$d$ ) 证明，若 $x$ 不是半单的，则 $x$ 不属于 G.s 在 Zariski 拓扑中的闭包（利用不等式 $\dim \mathfrak{a}_x < \dim \mathfrak{a}_s$，参见 $a$ )）。

**e)** 假设 $k$ 代数闭。证明下列性质等价：

**(i)** $x$ 是半单的；

**(ii)** G.x 在 g 中是 Zariski 拓扑意义下闭的。

（蕴含关系 (ii) $\Longrightarrow$ (i) 由 c) 得到。若 (i) 成立且 $x'$ 属于 G.x 的闭包，则§8的习题15表明 $s'$（$x'$ 的半单分量）属于 G.x，于是 $x'$ 属于 G. $s'$ 的闭包；对 $x'$ 与 $s'$ 应用 d) 即得结论。）

$f$ ) 假设 $k$ 代数闭。令 $\mathrm{F}_x$ 为由元素 $y\in \mathfrak{g}$（满足 $f(x) = f(y)$，对每个不变多项式函数 $f$（$\mathfrak{g}$ 上的））组成的集合；我们有 $y\in \mathrm{F}_x$ 当且仅当 $y$ 的半单分量 G-共轭于 $s$（§8习题17）。证明 $\mathrm{F}_x$ 是 G 的有限多条轨道的并，且轨道条数 $\leq 3^{l(x)}$，其中 $l(x)$ 是 $\mathcal{D}(\mathfrak{a}_s)$ 的秩。这些轨道中只有一条是闭的：$s$ 的轨道；只有一条在 $\mathrm{F}_x$ 中是开的：由元素 $y\in \mathrm{F}_x$（满足 $\dim \mathfrak{a}_y = \operatorname {rk}(\mathfrak{g})$）组成的那条。

## 解答

**(a)** 设 $\mathfrak a_s=Z_{\mathfrak g}(s)$。它在 $\mathfrak g$ 中约化（第 VII 章 §1 的中心化子定理），故为其半单导出代数 $\mathfrak d=\mathcal D\mathfrak a_s$ 与中心 $\mathfrak c$ 的直积，而中心中的元素在 $\mathfrak g$ 上伴随半单。$n\in\mathfrak a_s$，且矩阵 Jordan 分解在此伴随实现中保留 $\mathfrak a_s$ 并与直积分量相容：若写 $n=c+d$，对 $d$ 作分解，在与半单的 $c$ 相加时半单、幂零分量分别为 $c+d_s,d_n$。由于 $n$ 幂零，$c+d_s=0$，故 $c=0$。这样 $n$ 是 $\mathfrak d$ 中的幂零元。另一方面凡中心化 $x=s+n$ 的元素必中心化其两个分量（$\operatorname{ad}s,\operatorname{ad}n$ 是 $\operatorname{ad}x$ 的多项式）。所以 $\mathfrak a_x=Z_{\mathfrak a_s}(n)$。若 $n\ne0$，它不是 $\mathfrak d$ 的中心，故此中心化子真小于 $\mathfrak a_s$。

**(b)** $\mathfrak a_s$ 的 Cartan 子代数也是 $\mathfrak g$ 的 Cartan 子代数（第 VII 章 §2 命题 10 应用于 $ks$），故 $\operatorname{rk}\mathfrak g=\dim\mathfrak c+\operatorname{rk}\mathfrak d$。由（a），$\dim\mathfrak a_x=\dim\mathfrak c+\dim Z_{\mathfrak d}(n)$，因此等号恰为 $n$ 在 $\mathfrak d$ 中主幂零。若 $\mathfrak d=0$，按维数定义零是其中的主幂零元。

**(c)** 扫描原文此处也写了所有 $\lambda\in k$，但若 $n\ne0$，$\lambda=0$ 时不可能，因为 $x$ 与半单的 $s$ 不共轭。正确结论对所有 $\lambda\ne0$ 成立。若 $n=0$，则恒等即可。若 $n\ne0$，在 $\mathfrak d$ 中用 Jacobson–Morozov 定理将其扩为三元组。由有限维 $\mathfrak{sl}_2$ 模的积分，得到 $\mathrm{SL}_2(k)$ 到 $G$ 的作用同态：上、下三角幺幂生成元分别作用为对应的伴随指数，所以像在 $G$ 中。此作用固定 $s$，而对角矩阵 $\operatorname{diag}(\lambda,\lambda^{-1})$ 把 $n$ 乘以 $\lambda^2$。因 $k$ 无限，多项式曲线 $\lambda\mapsto s+\lambda^2n$ 在 $\lambda=0$ 的值属于其非零参数值的 Zariski 闭包，所以 $s\in\overline{Gx}$。

**(d)** $\{u:\dim Z_{\mathfrak g}(u)\ge\dim\mathfrak a_s\}$ 是由 $\operatorname{ad}u$ 的子式给出的闭集，且含 $Gs$。若 $n\ne0$，（a）说明它不含 $x$，所以 $x\notin\overline{Gs}$。

**(e)** 若 $Gx$ 闭，则由（c）含 $s$，故 $x$ 半单。反过来，若 $x=s$ 半单且 $u\in\overline{Gs}$，所有不变量在 $u,s$ 上相同，因而 $u$ 的半单分量 $s_u$ 与 $s$ 共轭（§8 第 17 题）。于是 $u\in\overline{Gs_u}$，由（d）知 $u=s_u$，即 $u\in Gs$。所以 $Gs$ 闭。

**(f)** 每个元素的半单分量都可共轭成 $s$，于是纤维各轨道都有代表 $s+v$，其中 $v\in\mathfrak d$ 幂零，由（a）。$\operatorname{Aut}_e(\mathfrak d)$ 的各生成指数可在 $\mathfrak g$ 上实现，且固定 $s$：半单子代数的伴随幂零元在整个限制模上仍幂零。因此纤维轨道条数不超过 $\mathfrak d$ 的幂零轨道条数。其非零轨道由三元组中间元的加权 Dynkin 数据分类（命题 5、6），每个简单根的标签为 $0,1,2$。全零标签只能对应零元，所以计入零轨道后总数仍至多 $3^{\operatorname{rk}\mathfrak d}$。

由（e），唯一闭轨道是 $Gs$，因为纤维本身闭且所有半单者均共轭至 $s$。由（b），在 $\mathfrak g$ 中中心化子维数为秩者恰对应于 $\mathfrak d$ 的主幂零元。这些存在且在代数闭域上只有一个轨道，所以在纤维中给出一个轨道。中心化子维数取最小值是开条件，故这个轨道开。又 $\mathfrak d$ 的主幂零元在其幂零锥中稠密（第 9 题），所以所有 $s+v$ 都在这个轨道的闭包内，再由 $G$-稳定性得整个纤维都在其中。故没有另一个不相交的非空开轨道。

---
