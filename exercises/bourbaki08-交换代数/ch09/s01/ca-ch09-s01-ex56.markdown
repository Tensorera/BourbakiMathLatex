## 题面

**第 56 题**

设 G 是由一个元素 T 生成的自由幺半群，于是 $\mathrm{C}^{(\mathrm{G})}$ 等同于 C[T]。用 $C_{0}$ 表示模 $C{[}T{]}/T C{[}T{]}$。则 $[C_{0}]$ 是 $\mathrm{R}_{\mathrm{C}}(\mathrm{C}[\mathrm{T}])$ 的一个幂等元。典范 $\lambda$-态射 $\mathrm{R}_{\mathrm{C}}(\mathrm{C}[\mathrm{T}]) \rightarrow \mathrm{K}_{0}(\mathrm{C})$ 的核是由 $1 - [\mathrm{C}_{0}]$ 生成的理想。令

$$
\tilde {\mathrm{R}} _ {\mathrm{C}} (\mathrm{C} [ \mathrm{T} ]) = \mathrm{R} _ {\mathrm{C}} (\mathrm{C} [ \mathrm{T} ]) / [ \mathrm{C} _ {0} ]. \mathrm{R} _ {\mathrm{C}} (\mathrm{C} [ \mathrm{T} ]).
$$

**a)** 证明 $[C_{0}].R_{C}(C[T])$ 是 $\lambda$-理想，从而 $\tilde{R}_{C}(C[T])$ 具有一个商准-$\lambda$-环。

**b)** 对每个 $\operatorname{Rep}_{\mathbf{C}}(\mathbf{C}[\mathbf{T}])$ 型的有限型模 E，用 $\mathbf{T}_{\mathbf{E}}$ 表示 E 中比为 T 的位似。我们有

以及

$$
\begin{array}{l} \overline {{\chi}} _ {\mathrm{E}} (\mathrm{T}) = \det _ {\mathrm{E} [ \mathrm{T} ]} (1 + \mathrm{T} _ {\mathrm{E}} \mathrm{T}) \in \Lambda (\mathrm{C}) \\ \chi_ {\mathrm{E}} (\mathrm{T}) = \det _ {\mathrm{E} [ \mathrm{T} ]} (\mathrm{T} - \mathrm{T} _ {\mathrm{E}}) \end{array}
$$

是 $T_{E}$ 的特征多项式（参见第 62 页习题 49）。证明 $[E] \mapsto \overline{\chi}_{E}(T)$ 定义了一个 $\lambda$-态射 $R_{C}(C[T]) \to \Lambda(C)$，它的核包含 $[C_{0}]$。通过过渡到商，我们得到 $\lambda$-态射

$$
\overline {{\chi}}: \tilde {\mathrm{R}} _ {\mathrm{C}} (\mathrm{C} [ \mathrm{T} ]) \to \Lambda (\mathrm{C}).
$$

**c)** 用 $\Lambda_{\mathrm{rat}}(\mathbf{C})$ 表示 $\Lambda(\mathbf{C})$ 的由 $\Lambda(\mathbf{C})$ 中 T 的多项式元素所生成的子群。证明 $\overline{\chi}$ 的像是 $\Lambda_{\mathrm{rat}}(\mathbf{C})$。由此得出 $\Lambda_{\mathrm{rat}}(\mathbf{C})$ 是一个子 $\lambda$-环，包含在 $\Lambda(\mathbf{C})$ 中。

**d)** 对每个 $r \in \mathbf{Z}$，定义 $\sigma_r: \mathrm{C}[\mathrm{T}, \mathrm{T}^{-1}] \to \mathrm{C}[\mathrm{T}, \mathrm{T}^{-1}]$ 为 $(\sigma_r f)(\mathrm{T}) = \mathrm{T}^{r} f((-\mathrm{T})^{-1})$。我们有 $(\sigma_r(\sigma_s f))(\mathrm{T}) = (-1)^s \mathrm{T}^{r-s} f(\mathrm{T})$，特别地 $\sigma_r(\sigma_r f) = (-1)^r f$，以及 $(\sigma_r f).(\sigma_s g) = \sigma_{r+s}(f.g)$（$r, s$ 取遍 $\mathbf{Z}$，$f, g$ 取遍 $\mathrm{C}[\mathrm{T}, \mathrm{T}^{-1}]$）。若 $f$ 是 $T$ 的次数 $\leqslant r$（$r \geqslant 0$）的多项式，则 $\sigma_r f$ 也是。此外，若 $f \in \Lambda(\mathrm{C})$（即 $f(0) = 1$），则 $\sigma_r f$ 是次数为 $r$ 的首一多项式。若 E 是 C[T]-模，且是秩为 $r$ 的自由 C-模，则有 $\sigma_r(\overline{\chi}_{\mathrm{E}}(\mathrm{T})) = \chi_{\mathrm{E}}(\mathrm{T})$。e) 若 $f \in \Lambda(\mathrm{C})$ 是 $T$ 的次数 $\leqslant r$ 的多项式，令 $E_{r,f} = C[T]/\sigma_r f.C[T]$；它是秩为 $r$ 的自由 C-模。若 $f = 1$，我们有 $E_{r,1} = C[T]/T^{r}C[T]$。若 $g \in \Lambda(\mathrm{C})$ 是 $T$ 的次数 $\leqslant s$ 的多项式，则有 C[T]-模的一个正合列

$$
(*) \quad 0 \rightarrow \mathrm{E} _ {s, g} \rightarrow \mathrm{E} _ {r + s, f g} \rightarrow \mathrm{E} _ {r, f} \rightarrow 0
$$

（利用 $d$）。）证明 $\tau(f)$（$\mathrm{E}_{r,f}$ 在 $\tilde{\mathrm{R}}_{\mathrm{C}}(\mathrm{C}[\mathrm{T}])$ 中的类）与 $r$（ $\geqslant \deg(f)$ ）无关。（事实上，$\sigma_{r+s}f = (\sigma_s1).(\sigma_rf) = \mathrm{T}^s.(\sigma_rf)$，而模 $\mathrm{C}[\mathrm{T}] / \mathrm{T}^s\mathrm{C}[\mathrm{T}]$ 在 $\tilde{\mathrm{R}}_{\mathrm{C}}(\mathrm{C}[\mathrm{T}])$ 中的类为零。）证明：若 $g$ 是 $\Lambda(\mathrm{C})$ 中的多项式，则有 $\tau(fg) = \tau(f) + \tau(g)$。（再次利用正合列 (*)。）由此推出，$\tau$ 可扩张为群同态

$$
\tau : \Lambda_ {\mathrm{rat}} (\mathrm{C}) \rightarrow \tilde {\mathrm{R}} _ {\mathrm{C}} (\mathrm{C} [ \mathrm{T} ]).
$$

**f)** 证明 $\overline{\chi} \circ \tau$ 是 $\Lambda_{\mathrm{rat}}(\mathbf{C})$ 的恒等映射（利用下述事实：若 $f \in \Lambda(\mathbf{C})$ 是次数 $\leqslant r$ 的多项式，则 $\mathrm{T}_{\mathrm{E}_r,f}$ 的特征多项式是 $\sigma_r f$。）

**g)** 证明 $\tilde{\mathrm{R}}_{\mathrm{C}}(\mathrm{C}[\mathrm{T}])$ 的每个元素都是某个作为自由 C-模的 C[T]-模 E 的类。

$h$ ) 设 E 是 C[T]-模，用 $u\in \mathrm{End}_{\mathrm{C}}(\mathrm{E})$ 表示 E 中比为 T 的位似；令 $\overline{u} = \mathrm{Id}_{\mathrm{C[T]}}\otimes_{\mathrm{C}}u\in \mathrm{End}_{\mathrm{C[T]}}(\mathrm{E}[\mathrm{T}])$。我们有一个 C[T]-模的正合列

$$
0 \longrightarrow \mathrm{E} [ \mathrm{T} ] \xrightarrow {\mathrm{T} - \bar {u}} \mathrm{E} [ \mathrm{T} ] \longrightarrow \mathrm{E} \longrightarrow 0
$$

（A, III, 第 106 页）。设 E 是以 $(e_1, \ldots, e_r)$ 为基的自由 C-模。则 E[T] 是自由 C[T]-模，以 $(1 \otimes e_i)$ 为基。若 $u$ 在基 $(e_i)$ 下的矩阵是 $(a_{ij})$，则 T - $\overline{u}$ 在基 $(1 \otimes e_i)$ 下的矩阵是 $(\mathrm{T}\delta_{ij} - a_{ij})$。

**i)** 设 $f = (f_{ij})_{1 \leqslant i,j \leqslant r}$ 是系数在 C[T] 中的矩阵。则称 $f$ 为特殊矩阵，如果对所有 $i, j$（属于 $\{1, \dots, r\}$ 且 $i \neq j$），$f_{ii}$ 都是首一多项式且 $\deg(f_{ii}) > \deg(f_{ij})$。证明 $\det(f)$ 是首一多项式（次数为 $\deg(f_{11}) + \cdots + \deg(f_{rr})$），且 $f$ 定义了 C[T] $^r$ 的一个单射自同态。由 h) 推出：每个 C[T]-模，只要是秩为 $r$ 的自由 C-模，就同构于 C[T] $^r$ 的这样一个自同态的余核。

**j)** 设 f 是如 i) 中的特殊矩阵。置 $f = \begin{pmatrix} f_{11} & f_{+} \\ f_{-} & f' \end{pmatrix}$，其中 $f_{+}$，$f_{-}$，$f'$ 分别是 $(1, r - 1)$，$(r - 1, 1)$ 与 $(r - 1, r - 1)$ 型的矩阵。令

$$
g = \left( \begin{array}{c c} 1 & 0 \\ - f _ {-} & f _ {1 1} \mathrm{I} \end{array} \right) \quad \text {and} \quad h = g f = \left( \begin{array}{c c} f _ {1 1} & f _ {+} \\ 0 & \overline {{f}} \end{array} \right) \quad \text {where} \quad \overline {{f}} = f _ {1 1} f ^ {\prime} - f _ {-} f _ {+}.
$$

证明 h 是特殊矩阵。此外，把方阵与相应的自同态等同起来，就得到 C[T]-模的正合列

$$
0 \rightarrow \operatorname{Coker} (f) \rightarrow \operatorname{Coker} (h) \rightarrow \operatorname{Coker} (g) \rightarrow 0,
$$

（其中 Coker(g) 同构于 $\mathbf{C}[\mathbf{T}]^{r - 1} / f_{11}\mathbf{C}[\mathbf{T}]^{r - 1}$ ）以及

$$
0 \rightarrow \mathrm{C} [ \mathrm{T} ] / f _ {1 1} \mathrm{C} [ \mathrm{T} ] \rightarrow \operatorname{Coker} (h) \rightarrow \operatorname{Coker} (\bar {f}) \rightarrow 0.
$$

由此对 $r$ 作归纳推出：$\operatorname{Coker}(f)$ 是投射 C-模，且它在 $\mathbf{R}_{\mathrm{C}}(\mathbf{C}[\mathrm{T}])$ 中的类是 $\mathbf{Z}$-线性组合，其项形如 $[\mathbf{C}[\mathrm{T}] / p\mathbf{C}[\mathrm{T}]]$，其中 $p$ 是首一多项式。

$k$ ) 利用前面的 $f$、$g$、$i)$ 与 $j)$ 各款，证明 $\tau : \Lambda_{\mathrm{rat}}(\mathbf{C}) \to \tilde{\mathbf{R}}_{\mathrm{C}}(\mathbf{C}[\mathrm{T}])$ 是满射，从而 $\overline{\chi} : \tilde{\mathbf{R}}_{\mathrm{C}}(\mathbf{C}[\mathrm{T}]) \to \Lambda_{\mathrm{rat}}(\mathbf{C})$ 是同构。

**l)** 证明 $\Lambda_{\mathrm{rat}}(\mathbf{C})$ 在 $\mathbf{V}_n$ 与 $\mathbf{F}_n$ 之下稳定（对每个 $n \in \mathbf{J}$）。于是它们借助上述同构对应于 $\mathbf{V}_n$ 与 $\mathbf{F}_n$，即 $\tilde{\mathbf{R}}_{\mathbf{C}}(\mathbf{C}[\mathbf{T}])$ 的自同态。设 $\varphi_n$ 是 C[T] 到其自身的、把 T 映为 $\mathbf{T}^n$ 的 C-代数同态。证明 $\mathbf{V}_n$（相应地 $\mathbf{F}_n$）是通过过渡到商从自同态 $\varphi_n^*$（相应地 $(\varphi_n)_*$）导出的，这些自同态定义在 $\mathbf{R}_{\mathbf{C}}(\mathbf{C}[\mathbf{T}])$ 上。

## 解答

记 $R=R_C(C[T])$、$e=[C_0]$。$e^2=e$，且 $e[E]$ 是底层模为 $E$、作用变为零的类，所以忘记作用后再以零作用提升，恰等于乘 $e$（该提升作为加法截面）。故忘记作用的核为 $(1-e)R$。

**a)** $eR$ 由零作用模的类及其形式差组成，外幂的正次数仍为零作用。对形式差，利用 $\lambda(a-b)=\lambda(a)/\lambda(b)$ 的普通级数逆，正次系数仍落在同一个理想。所以 $eR$ 为 $\lambda$-理想，商结构由习题 50 给出。

**b)** 习题 55(d) 对幺半群生成元 $T$ 取值，即给所述 $\lambda$-态射。$C_0$ 的作用为零，特征级数为 $1$，即 $\Lambda(C)$ 的加法零元，故态射经商分解。

**c)** 实际模的特征级数是多项式，故像在 $\Lambda_{\rm rat}(C)$ 中。反过来，对任意常数项为 $1$ 的多项式 $f$，取下述 $E_{r,f}$；其季伴矩阵的特征多项式为 $\sigma_r f$，所以其特征级数为 $f$。因此像恰是由这些多项式生成的加法子群；又像在所有环与 $\lambda$ 运算下封闭，且含单位，故为子 $\lambda$-环。

**d)** 直接代入 $T\mapsto -T^{-1}$ 两次并乘相应幂，得 $\sigma_r\sigma_s f=(-1)^s T^{r-s}f$。同样代入乘积给乘法式。若 $\deg f\le r$，各指数 $r-i$ 非负；$f(0)=1$ 时最高项为 $T^r$。末式是 $T^r\det(1-uT^{-1})=\det(T1-u)$。

**e)** 记 $P=\sigma_r f$、$Q=\sigma_s g$，均首一，$\sigma_{r+s}(fg)=PQ$。所给列的首箭头为乘 $P$ 从 $C[T]/(Q)$ 到 $C[T]/(PQ)$，末箭头为模 $P$，由首一多项式可约去，列正合。各商是相应秩的自由 $C$-模。取 $g=1$ 时，$C[T]/(T^s)$ 的 $T$ 幂过滤共有 $s$ 个 $C_0$ 商，所以其类在 $\widetilde R$ 为零。这给 $\tau(f)$ 与 $r$ 无关。再用任意 $g$ 的正合列得 $\tau(fg)=\tau(f)+\tau(g)$。常数项为 $1$ 的多项式在形式级数的乘法群内成消去幺半群，其生成子群由比 $f/g$ 构成。若两比相等，则交叉相乘的多项式相等，故公式 $\tau(f/g)=\tau(f)-\tau(g)$ 定义良好。

**f)** 在 $1,T,\ldots,T^{r-1}$ 的基下，乘 $T$ 的矩阵为首一多项式 $P$ 的伴随矩阵，特征多项式正为 $P=\sigma_r f$（沿伴随矩阵展开）。再由 d) 或直接换 $T$ 得特征级数 $f$，所以 $\overline\chi\tau$ 在生成元及全群均是恒等。

**g)** 按字面说每个类由单个自由 $C$-模表示是假的：取 $C$ 为域，$-[(C,T_E=1)]$ 的特征级数是 $(1+T)^{-1}$，它不是任何实际有限表示的多项式。后续论证所需的修正版是每个类为两个底层自由表示类之差。对每个实际有限投射表示 $(E,u)$，选 $C$-模补 $E'$ 使 $E\oplus E'$ 自由，并在 $E'$ 上给零作用。其类差 $[(E',0)]$ 落在 $eR$，故不改变商类。对虚类的正负两项这样处理即可。

**h)** 商箭头把 $\sum_j T^j e_j$ 映为 $\sum_j u^j(e_j)$。它是 $C[T]$-线性的且满。逐项利用 $T e\equiv u(e)\pmod{(T-\bar u)E[T]}$，知其核恰为所给像。左箭头单射，因为对非零多项式向量乘 $T-\bar u$ 后最高非零系数仍出现。自由模基下矩阵显然就是 $(T\delta_{ij}-a_{ij})$。

**i)** 行列式展开中，恒等置换给最高次数的首一项，任何其他置换至少一行选择严格低次的非对角项，其总度严格更小。因此行列式是首一，且为非零因子。伴随矩阵恒等式推出 $f$ 单射。h) 的矩阵满足特殊条件，从而给所求自由模余核表示。

**j)** 直接相乘得所列 $h$。对每个尾行 $i$，对角项 $f_{11}f_{ii}-f_{i1}f_{1i}$ 首一且次数 $\deg f_{11}+\deg f_{ii}$；第二项严格低次，同一行其余项 $f_{11}f_{ij}-f_{i1}f_{1j}$ 也严格低次。首行仍旧，故 $h,\overline f$ 均特殊。$g$ 单射（其对角元为 $1$ 与 $f_{11}$），余核经用首坐标消元等同于 $(C[T]/(f_{11}))^{r-1}$。习题 54(d) 对 $h=gf$ 给第一正合列。第二列由包含首坐标及投影尾坐标给出；首箭头单射因为 $\overline f$ 单射，故当一个像的尾坐标为零时，原向量的尾坐标已为零。右端按 $\overline f$ 模掉，核正为首坐标的像。

从秩 $1$ 起归纳，$\operatorname{coker}\overline f$ 有限投射，且类为所称线性组合。第二列底层分裂，故 $\operatorname{coker}h$ 有限投射；第一列末项也是有限自由 $C$-模，故同样分裂，$\operatorname{coker}f$ 是有限投射。两列给其类为 $\operatorname{coker}\overline f$ 的类加上整数倍的 $C[T]/(f_{11})$，完成归纳。

**k)** 由修正的 g)、i)、j)，商群由首一多项式的循环模生成。任意首一 $P$ 均为某个 $\sigma_r f$（$r=\deg P$、$f(0)=1$），故这些生成元在 $\tau$ 的像里。$\tau$ 满，而 f) 给其左逆，因而互逆。$\overline\chi$ 本为 $\lambda$-态射，遂为同构。

**l)** 限制标量 $\varphi_{n*}$ 把 $u$ 改为 $u^n$，由习题 49(e) 的 Adams 公式，特征级数改为 $F_n$。沿 $\varphi_n$ 扩张标量，$C[T]$ 在源环上以 $1,T,\ldots,T^{n-1}$ 为自由基；新表示是 $E^{\oplus n}$，新作用 $U$ 依次把各块移到下一块，末块经 $u$ 送到首块。分块行列式为 $\det(1+X U)=\det(1-(-X)^n u)$（可对自由 $E$ 消去连续的单位对角块，投射情形局部化）。按习题 47(f)，这就是 $V_n$ 的级数。两函子保持所需正合列与底层有限投射；在零作用模上的像，限制仍零作用，扩张有由各块构成的零作用商过滤，因此保持 $eR$。由 b)–k) 的同构，所得操作下降到所说的 $V_n,F_n$，同时表明有理级数子环对它们稳定。

---
