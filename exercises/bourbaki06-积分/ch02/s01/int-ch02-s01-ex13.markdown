## 题面

**a)** 设 E 是一个完全格序空间。若 $u \neq 0$ 是 E 的任意一个元素，试证由这样的 $x \in E$ 所成的集：存在一个整数 $n$ 使得 $|x| \leqslant n|u|$ ；该集是 E 的一个线性子空间 $C_u$ ，它是 E 的一个完全格序的且余格子的子空间（习题 3）。对每个 $x \in C_u$ ，用 $\|x\|$ 表示标量 $\lambda > 0$ （满足 $|x| \leqslant \lambda |u|$ ）的下确界；试证 $\|x\|$ 是 $C_u$ 上的一个范数（利用 E 是阿基米德的这一事实（习题 5）），赋以此范数的 $C_u$ 是完备的，且 $\|x\| = \sup(\|x^+\|, \|x^-\|)$ 。

**b)** 设 $\mathcal{I}$ 是 $u$ 在空间 $\mathrm{C}_u$ 的诸带中的分量所成的集；试证 $\mathcal{I}$ 是由元素 $c$ （属于 $\mathrm{C}_u$ ，满足 $0 \leqslant c \leqslant u$ 且 $\inf(c, u - c) = 0$ ）组成的集（利用 Riesz 定理）。试证 $\mathcal{I}$ 在赋范空间 $\mathrm{C}_u$ 中是闭的，且对于由 $\mathrm{C}_u$ 的序关系诱导的序关系，$\mathcal{I}$ 是一个完备布尔代数（S, III, §1, 习题 11 与 17；只需证明若 $(c_\iota)$ 是 $\mathcal{I}$ 的元素的一个族，则 $\sup_{\iota} c_\iota$ 属于 $\mathcal{I}$ ）。

**c)** 设 $x$ 是 $\mathbf{C}_u$ 的任意一个元素；对每个 $\lambda \in \mathbf{R}$ ，设 $c(\lambda)$ 是 $u$ 在 $\mathbf{C}_u$ 的由 $(\lambda u - x)^+$ 生成的带中的分量。试证若 $\lambda \leqslant \mu$ ，则 $c(\lambda) \leqslant c(\mu)$ ；$c(\lambda) = 0$ 对 $\lambda < -\|x\|$ ，而 $c(\lambda) = u$ 对 $\lambda > \|x\|$ 。试证若 $c \in \mathcal{I}$ 满足 $c \leqslant c(\lambda)$ ，则 $x$ 在由 $c$ 生成的带中的分量 $\leqslant \lambda c$ （注意由 $c(\lambda)$ 生成的带与由 $(\lambda u - x)^+$ 生成的带是相同的，且 $\lambda u - x$ 在此带中的分量等于 $(\lambda u - x)^+$ 在此带中的分量；由此推出 $x$ 在这同一个带中的分量 $\leqslant \lambda c(\lambda)$ ）。类似地，试证若 $c \in \mathcal{I}$ 满足 $c \leqslant u - c(\lambda)$ ，则 $x$ 在由 $c$ 生成的带中的分量 $\geqslant \lambda c$ 。

**d)** 已知（GT, II, §4, 习题 12）存在一个序结构同构 $c \mapsto \theta_c$ ，它把布尔代数 $\mathcal{I}$ 映到由一个紧全不连通空间 S 中既开又闭的集合的特征函数所组成的布尔代数上。试证关系 $\sum_{i} \lambda_i c_i = 0$ 蕴涵函数 $\sum_{i} \lambda_i \theta_{c_i}$ 在 S 上为 0（利用分解引理）；由这一注记与 c) 推出，映射 $c \mapsto \theta_{c}$ 可以延拓为一个同构 $x \mapsto \theta_{x}$ ，它把赋范空间 $C_{u}$ 映到 S 上连续实值函数所成的赋范空间 $\mathcal{C}(\mathrm{S};\mathbf{R})$ 上，使得 $(\theta_{x})^{+} = \theta_{x^{+}}$ 。（借助 c)，试证对每个 $x \in C_{u}$ 与每个 $\varepsilon > 0$ ，存在实数的一个递增序列 $(\lambda_{i})_{0 \leqslant i \leqslant n}$ ，使得 $\lambda_{i} - \lambda_{i-1} \leqslant \varepsilon$

且 $0 \leqslant x - \sum_{i=1}^{n} \lambda_{i-1} (c(\lambda_{i-1}) - c(\lambda_i)) \leqslant \varepsilon u$ 。

**e)** 为使 S 有限，必须且只须 $C_{u}$ 是有限维的；由此（借助习题 12）推出每个有限维完全格序空间都同构于一个乘积空间 $R^{n}$ （参见 §2, 习题 7）。

**f)** 试证 S 是一个极不连通空间 (GT, I, §11, 习题 21)（利用 $\mathcal{I}$ 是完备布尔代数这一事实）。极不连通紧空间称为 Stone 空间。试证若 X 是一个 Stone 空间，则对 X 上每个下半连续数值函数 $f$ ，上半连续正则化 $g$ （由 $f$ 经正则化而得，GT, IV, §6, No. 2）是连续的（对每个 $a < g(x)$ ，试证 $x$ 不可能属于这样的 $y$ 所成的（开）集的闭包：$g(y) < a$ ；办法是注意 $f(z) \leqslant a$ 在此集闭包的一点 $z$ 处成立）。由此推出 $\mathcal{C}(\mathrm{X};\mathbf{R})$ 这时是一个完全格序空间。试证当 Stone 空间 X 无穷时，一个上有界的集在 $\mathcal{C}(\mathrm{X};\mathbf{R})$ 中的上确界未必等于它的上包络（考虑 X 中一个非闭的开集）；不过这两个函数在一个贫集的余集上相等（考虑使它们的差 $\geqslant 1/n$ 的点所成的集）。

**g)** 设 X 是一个 Stone 空间；试证若 f 是一个有界实值函数，定义在 X 的一个无处稠密子集 M 的余集上且在 X - M 上连续，则 $f$ 可以连续地延拓到整个 X（利用 $\mathcal{C}(X; \mathbf{R})$ 是完全格序的这一事实）。由此推出，若记 $\mathcal{Q}(X; \overline{\mathbf{R}})$ 为 X 上（有限与否皆可的）连续数值函数 $f$ 中满足 $f(+\infty)$ 与 $f(-\infty)$ 在 X 中无处稠密者所成的集，则它是一个完全格序向量空间。

**h)** 试证 E 中由 u 生成的带 $B_{u}$ （作为序空间）同构于 $\mathcal{Q}(\mathrm{X};\overline{\mathbf{R}})$ 的一个孤立子空间（习题 4）（把元素 $f \geqslant 0$ ——它属于 $\mathcal{Q}(\mathrm{X};\overline{\mathbf{R}})$ ——看作诸元素 $\inf(f,n)$ 的上确界）。

## 解答

**(a)** 写 $v=|u|$。由格的不等式 $|x+y|\le|x|+|y|$ 可知 $C_u$ 是线性序理想，故是子格。有上界的非空子集在 $E$ 中的上确界夹在该子集某一元素与上界之间，故仍在 $C_u$，给 Dedekind 完备。题给范数的下确界可取到：若 $|x|\le(\lambda+1/n)v$ 对每个 $n$ 成立，则 $n(|x|-\lambda v)\le v$，由阿基米德性得 $|x|\le\lambda v$。三角与齐次由序估计，若范数为零则同一论证给 $x=0$。因 $|x|=x^+\vee x^-$ 而范数单调，得到 $\|x\|=\max(\|x^+\|,\|x^-\|)$。范数 Cauchy 序列最终有统一序界，尾部满足 $|x_j-x_k|\le\epsilon v$；按习题 9 其尾上下极限相同，且这个极限仍距充分靠后项至多 $\epsilon v$，故范数收敛。

后面 (b)–(h) 中的 $u$ 是正序单位；若初取一般非零 $u$，须在这些问中以 $|u|$ 代 $u$，否则例如所列 $0\le c\le u$ 可能无解。以下记 $u>0$。

**(b)** 带投影 $c=P_Bu$ 与 $u-c$ 跨互余带，故互奇异。反过来若两者互奇异，则主带 $B_c$ 的投影恰取到 $c$。范数下模及二元格运算连续（例如 $\big||x|-|y|\big|\le|x-y|$，正锥闭由此也成立），故这些条件给闭集。两个分量的 meet 与 join 还是分量：可用 $u=c+(u-c)=d+(u-d)$ 的共同四块分解，四块为相应的 meet，且彼此奇异。这样继承格分配律，以 $u-c$ 为补。若 $c=\sup_i c_i$，每个 $c_i$ 与 $u-c$ 奇异，因为 $u-c\le u-c_i$；$u-c$ 的奇异带对有界上确界闭，所以 $c$ 与 $u-c$ 也奇异。空族的并取零，故布尔代数完备。

**(c)** $w_\lambda=(\lambda u-x)^+$ 随 $\lambda$ 递增，故其主带递增，$c(\lambda)=P_{B_{w_\lambda}}u$ 亦递增。若 $\lambda<-\|x\|$，$w_\lambda=0$；若 $\lambda>\|x\|$，$w_\lambda\ge(\lambda-\|x\|)u$，所以带为全体、$c(\lambda)=u$。主带 $B_{w_\lambda}$ 等于 $B_{c(\lambda)}$：一向因投影所得分量属于该带，另一向因 $w_\lambda\le M u$（某 $M$），投影给 $w_\lambda\le M c(\lambda)$。在该带中，$\lambda u-x$ 的负部被消去，所以 $P x\le\lambda P u$。若 $c\le c(\lambda)$，再投影到 $B_c$ 即得 $P_{B_c}x\le\lambda c$。若 $c\le u-c(\lambda)$，则在 $B_c$ 上正部消失，给 $P_{B_c}x\ge\lambda c$。

**(d)** 有限多个布尔分量有一个共同的有限开闭分划（同时细分各分量与其补），其代数端为两两奇异分量 $d_j$，其和为 $u$。每个有限线性组合都可写为 $\sum_j a_jd_j$。对非零块作带投影表明该和为零当且仅当各相应 $a_j=0$，因此函数端的线性组合也为零。并且这种对应保持正部，范数等于 $\max_{d_j\ne0}|a_j|$，与函数的一致范数相同。

原印本最后显示式中的相邻差须改为 $c(\lambda_i)-c(\lambda_{i-1})$（其应为非负分量）。取 $\lambda_0<-\|x\|$、$\lambda_n>\|x\|$ 及网格步长 $\le\epsilon$。$d_i=c(\lambda_i)-c(\lambda_{i-1})$ 两两奇异且和为 $u$；由 (c) 在该带上的 $x$ 分量满足 $\lambda_{i-1}d_i\le P_{B_{d_i}}x\le\lambda_i d_i$。分量相加给
$$
0\le x-\sum_i\lambda_{i-1}d_i\le\epsilon u .
$$
故分量线性张成在 $C_u$ 内稠密。函数端开闭示性函数的线性张成也一致稠密：用开闭基与紧性细分成有限开闭分划，使给定连续函数在每片振幅小。由完备性，相应等距线性映射延拓为满同构，且由连续性保持正部。

**(e)** $S$ 有限时 $C(S;\mathbb R)$ 有限维。若 $S$ 无限，任取 $m$ 个不同点可用有限开闭分割把它们放在不同非空块，示性函数线性独立，故维数至少 $m$，任意 $m$ 都可。有限维 Dedekind 完备的 $E$，用线性基 $e_i$ 取 $u=\sum_i|e_i|$，便有 $E=C_u$，于是由 (d) 同构于有限维坐标格。

**(f)** 任一开集 $U$ 为开闭集之并。由布尔完备性这些开闭集有布尔上确界 $V$，它包含 $\overline U$。若 $V\setminus\overline U$ 非空，可在其中取非空开闭子集，并从 $V$ 去掉而仍支配原族，矛盾。因此 $\overline U=V$ 开，$S$ 极不连通。

对极不连通紧 Hausdorff 空间 $X$，下半连续 $f$ 的上半连续正则化 $g$ 是 $g(x)=\inf_{U\ni x}\sup_U f$。若 $a<g(x)$，则 $x\in\overline{\{f>a\}}$。开集 $\{f>a\}$ 与 $\{g<a\}$ 不交，由极不连通性闭包也不交，故 $x$ 有邻域满足 $g\ge a$。在任何低于 $g(x)$ 的阈值上先插入严格中间的 $a$，即得下半连续，故 $g$ 连续（扩充实数亦同）。对非空且上有界的连续函数族，取逐点上包络 $f$，它下半连续；正则化 $g$ 仍夹在原族任一固定成员与任一连续上界之间，故有限且是最小连续上界。这给完备性。无限 $X$ 有非闭开集 $U$，取所有包含在 $U$ 内的开闭集的示性函数（含零），其逐点包络为 $\mathbf1_U$，格上确界却是 $\mathbf1_{\overline U}$。一般 $\{g-f\ge1/n\}$ 闭且无内部：若包含一开邻域，缩小到 $g$ 振幅小于 $1/(2n)$ 的邻域，就有 $f$ 在其上比中心的 $g$ 小至少 $1/(2n)$，与定义矛盾。因此差异点集为贫集。

**(g)** 令 $D=X\setminus M$，它稠密。补域上有界连续函数在每点有相对邻域的上、下极限；若二者有间隔，则可取 $a<b$ 在其间，该点同时在 $D$ 中的两个相对开集 $\{f<a\},\{f>b\}$ 的闭包内。把二者提升为 $X$ 的开集，由 $D$ 稠密知提升仍不交，而极不连通性使闭包不交，矛盾。两极限相等给连续延拓，且在 $D$ 上取原值。借扩充实直线到紧区间的同胚，相同论证也适用于稠密域上的连续扩充值函数。

对题给 $\mathcal Q(X;\overline{\mathbb R})$，每个元素有稠密开的有限值域。和与数乘先在共同有限值域定义，再按刚证的性质连续延拓；延拓仍在密开集有限，故在 $\mathcal Q$ 中。向量与序运算的恒等式在共同密开集验证；二元 max、min 也是连续且在那里有限。对任一非空上有界族，取逐点上包络的上正则化，按 (f) 得扩充实值连续函数，夹在某个族成员和一个上界之间，故在这两者的共同有限值域有限；并且同样由定义是最小连续上界。故得到 Dedekind 完备的格序向量空间。

**(h)** 对 $x\in B_u$、$x\ge0$，令 $g_n=\theta_{x\wedge nu}$。这些函数满足 $g_n=g_m\wedge n$（$m\ge n$），所以令 $g=\sup_n g_n$ 逐点取扩充值后，$g\wedge n=g_n$，给扩充实值连续性。若 $g$ 在某非空开集恒 $+\infty$，其中取非空开闭集及相应布尔分量 $c>0$，便得 $x\ge n c$ 对所有 $n$，反于阿基米德性。因此 $g\in\mathcal Q$。向量 $x$ 由诸截断决定，因为 $x=\sup_n(x\wedge nu)$（Riesz 主带投影公式）。故此对应保序亦反映序。正元加法由截断恒等式
$((x\wedge nu)+(y\wedge nu))\wedge nu=(x+y)\wedge nu$
给出（用格的分解性质验证），在共同有限值域取截断极限即可；正数乘同理。依正负分解得到线性保序嵌入。最后若 $0\le f\le g$，各 $f\wedge n$ 在 $C(X;\mathbb R)$ 中，对应 $x_n\in C_u$ 且 $x_n\le x\wedge nu$。令 $y=\sup_n x_n\in B_u$，则 $y\wedge mu=\sup_n(x_n\wedge mu)=x_m$，故 $y$ 对应 $f$。对模受支配的元素分别取正负部，便得像为序理想。

---
