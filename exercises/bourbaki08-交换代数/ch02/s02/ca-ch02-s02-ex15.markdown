## 题面

**第 15 题** ¶

设 X 是完全正则拓扑空间，βX 是它的 Stone-Čech 紧化（《一般拓扑学》第 IX 章 § 1 习题 7）。对所有 $x \in \mathbf{X}$ ，用 $\mathfrak{J}(x)$ 表示环 $\mathcal{C}(\mathbf{X}; \mathbf{R})$ 中由那些 $f \in \mathcal{C}(\mathbf{X}; \mathbf{R})$ 组成的极大理想（对这些 f，$x$ 属于 X 的子集 $\bar{f}^1(0)$ 在 X 中的闭包）（《一般拓扑学》第 X 章 § 4 习题 15）；用 $\mathfrak{U}(x)$ 表示由那些 $f \in \mathcal{C}(\mathbf{X}; \mathbf{R})$ 组成的理想（对这些 f，$\bar{f}^1(0)$ 是 $x$ 在 X 中的某个邻域在 X 上的迹）；$\mathfrak{U}(x)$ 等于它的根。

理想 $\mathfrak{a}$ （ $\mathfrak{C}(\mathbf{X};\mathbf{R})$ 的）称为孤立的（相应地，绝对孤立的），如果对所有 $f\geqslant 0$ （ $\mathfrak{a}$ 中的），每个 $g$ （满足 $0\leqslant g\leqslant f$ （相应地，$|g|\leqslant f$ ）的）都属于 $\mathfrak{a}$ （参见《代数》第 IV 章 §1 习题 4）；这时 $\mathcal{C}(\mathbf{X};\mathbf{R}) / \mathfrak{a}$ 具有一个与其环结构相容的序结构（相应地，格序结构），并且其 $\geqslant 0$ 的元素是模 $\mathfrak{a}$ 的类：即 $\geqslant 0$ 的元素（ $\mathcal{C}(\mathbf{X};\mathbf{R})$ 中的）的类（同上）。

**(a)** 证明理想 $\mathfrak{a}$ （ $\mathcal{C}(\mathbf{X};\mathbf{R})$ 的、等于其自身的根的）是绝对孤立的（若 $f\in \mathfrak{a}$ 且 $|g|\leqslant |f|$ ，考虑当 $f(x) = 0$ 时等于 0、否则等于 $(g(x))^2 /f(x)$ （此时 $f(x)\neq 0$ ）的函数）。在这种情形，为使 $\mathcal{C}(\mathbf{X};\mathbf{R}) / \mathfrak{a}$ 是全序的，充分必要条件是 $\mathfrak{a}$ 为素理想；这时 $\mathcal{C}(\mathbf{X};\mathbf{R}) / \mathfrak{a}$ 的素理想集按包含关系是全序的。

**(b)** 为使孤立理想 $\mathfrak{a}$ （ $\mathcal{C}(\dot{\mathbf{X}};\mathbf{R})$ 的）满足 $\mathcal{C}(\mathbf{X};\mathbf{R}) / \mathfrak{a}$ 是全序的，必要的是 $\mathfrak{a}$ 含于唯一的极大理想 $\mathfrak{J}(x)$ 之中，且这时 $\mathfrak{a}$ 必然包含 $\mathfrak{U}(x)$ ；充分的是 $\mathfrak{a}$ 包含一个素理想，这时 $\mathfrak{a}$ 是绝对孤立的（注意这时关系 $fg = 0$ 蕴含 $f\in \mathfrak{a}$ 或 $g\in \mathfrak{a}$ ）。

**(c)** 取 $\mathbf{X} = \mathbf{R}$ ，$x = 0$ ；证明由函数 $t \mapsto |t|$ 生成的主理想含于 $\mathfrak{J}(0)$ 且包含 $\mathfrak{U}(0)$ ，但不是孤立的；由恒等映射 $t \mapsto t$ 生成的主理想含于 $\mathfrak{J}(0)$ ，包含 $\mathfrak{U}(0)$ ，并且是孤立的但不是绝对孤立的。

**(d)** 证明若 $\mathfrak{p}$ 与 $\mathfrak{q}$ 是 $\mathcal{C}(\mathbf{X};\mathbf{R})$ 中两个素理想，则 $\mathfrak{pq} = \mathfrak{p} \cap \mathfrak{q}$ （特别地，$\mathfrak{p}^2 = \mathfrak{p}$ ），并且 $\mathfrak{p} + \mathfrak{q}$ 是素的或等于 $\mathcal{C}(\mathbf{X};\mathbf{R})$ 。（若 $\mathfrak{p} + \mathfrak{q} \neq \mathcal{C}(\mathbf{X};\mathbf{R})$ ，注意 $\mathfrak{p} + \mathfrak{q}$ 是绝对孤立的且等于它的根，然后利用 (a)。）

**(e)** 为使 $\mathfrak{U}(x)$ 是素的，充分必要条件是：对每个函数 $f\in\mathcal{C}(\mathbf{X};\mathbf{R})$ ，在 $\beta\mathbf{X}$ 中，两个集合 $\bar{f}^{-1}\left([0,+\infty[),\bar{f}^{-1}([- \infty,0])\right)$ 之一的闭包是 $x$ 的邻域。由此推出一个使 $\mathfrak{U}(x)$ 是素的但非极大的例子（考虑与一个非平凡超滤子相伴的拓扑空间；参见《一般拓扑学》第 I 章 § 6 第 5 节）。

**(f)** 设 $x \in \mathbf{X}$ 。为使 $\mathfrak{U}(x) = \mathfrak{J}(x)$ ，充分必要条件是 $x$ 在 $\mathbf{X}$ 中的邻域的每个可数交仍是 $x$ 在 $\mathbf{X}$ 中的邻域。（参见《一般拓扑学》第 I 章 § 7 习题 7。）

**(g)** 证明 $\mathcal{C}(\mathbf{X};\mathbf{R})$ 典范地等同于 $\mathcal{C}^{\infty}(\mathbf{X};\mathbf{R})$ 的全分式环。

## 解答

令 $C=\mathcal C(X;\mathbb R)$，将题面有关 $\beta X$ 的记号读作
$$
\mathfrak J(x)=\{f:x\in\overline{Z(f)}^{\,\beta X}\},\qquad
\mathfrak U(x)=\{f:Z(f)\supseteq U\cap X\text{ 对某个 }x\text{ 的邻域 }U\subseteq\beta X\},
$$
其中 $Z(f)$ 在 $X$ 中取，$x$ 可在 $\beta X$ 中。一般拓扑中的 Stone–Čech 极大理想描述给出这些 $\mathfrak J(x)$。$\mathfrak U(x)$ 是根理想，因为 $Z(f^n)=Z(f)$。为使 (c) 的区分成立，“绝对孤立”须读成 $f\in\mathfrak a,\ |g|\le |f|$ 蕴含 $g\in\mathfrak a$；若只对 $f\ge0$ 要求 $|g|\le f$，将 $g$ 分成正负部便知它与“孤立”等价。

**(a)** 若 $|g|\le|f|$ 且 $f\in\mathfrak a$，令 $h=g^2/f$ 在 $f\ne0$ 处定义，在 $f=0$ 处置零。由于 $|h|\le|f|$，$h$ 连续，且 $g^2=fh\in\mathfrak a$；取根得 $g\in\mathfrak a$。若 $\mathfrak a$ 素，则对任意 $f$，其正负部积为零，故至少一部在 $\mathfrak a$ 中，使得 $[f]\ge0$ 或 $[f]\le0$。反之，若商全序且 $fg\in\mathfrak a$，置 $w=\min(|f|,|g|)$，则 $0\le w^2\le|fg|$，所以 $w\in\mathfrak a$。绝对孤立理想的商保留正负部和取最小值，因而在全序商中 $[w]=0$ 迫使 $[|f|]=0$ 或 $[|g|]=0$，故 $\mathfrak a$ 素。最后，商的素理想都是凸理想：其逆像是 $C$ 的根理想，故绝对孤立；凸性可通过选择非负代表传给商。全序中任意两个凸理想可比较，因为若各取一个在另一理想外的非负元素，它们的大小关系使较小者也落入含较大者的理想。

**(b)** 更一般地，若孤立理想 $\mathfrak a$ 的商全序，则任何含它的极大理想的像都是凸的。确实若 $0\le[g]\le[f]$ 且 $[f]$ 属于该极大理想的像，可取 $g,h\ge0$ 使 $[f]=[g+h]$；于是 $g+h$ 在该极大理想中，而 $g$ 由孤立性也在其中。因全序中的凸理想可比较，极大理想只能有一个，记作 $\mathfrak J(x)$。若 $f\in\mathfrak U(x)$，在 $\beta X$ 上取一个连续函数 $h$，在 $x$ 等于 $1$，支撑在 $f$ 于 $X$ 上消失的邻域内。则 $fh=0$ 且 $h|_X\notin\mathfrak J(x)$，所以它模 $\mathfrak a$ 为单位，得 $f\in\mathfrak a$。

反之，若 $\mathfrak p\subseteq\mathfrak a$ 是素理想，则对任意 $f$，$f^+,f^-$ 之一在 $\mathfrak p$ 中，故商中 $[f]$ 总有符号。若同时 $f\in\mathfrak a$，则两个部分均在 $\mathfrak a$ 中，从而 $|f|\in\mathfrak a$。孤立性遂可用于被 $|f|$ 控制的任意 $g$ 的正负部，证明绝对孤立性。

**(c)** 在 $X=\mathbb R$ 中两个主理想的函数都在 $0$ 消失，且每个在 $0$ 邻域消失的函数都可连续地除以 $t$ 或 $|t|$（商在零点置零）。故二者均在 $\mathfrak U(0)$ 与 $\mathfrak J(0)$ 之间。函数 $t^+=\max(t,0)$ 介于 $0$ 和 $|t|$ 之间，但 $t^+/|t|$ 在零处左右极限不同，故 $(|t|)$ 不是孤立理想。若 $0\le f(t)=t h(t)$ 且 $h$ 连续，符号条件使 $h(0)=0$。对 $0\le g\le f$，有 $|g(t)/t|\le |h(t)|$，所以 $g/t$ 可连续延拓，$g\in(t)$。这证明 $(t)$ 孤立。但它含 $t$ 而不含 $|t|$，故按上述绝对孤立定义它不绝对孤立。

**(d)** 若 $f\in\mathfrak p\cap\mathfrak q$，其实立方根 $r$ 在两者中（$r^3=f$），故 $f=r\cdot r^2\in\mathfrak p\mathfrak q$。反向由理想性得出。再证 $\mathfrak p+\mathfrak q$ 是绝对孤立的根理想。若 $|g|\le|u|+|v|$，其中 $u\in\mathfrak p,v\in\mathfrak q$，对 $g$ 的正负部分别在 $|u|$ 处截断；截断部分由 $|u|$ 控制，其余由 $|v|$ 控制，从而 $g\in\mathfrak p+\mathfrak q$。若 $f^n=u+v$，则 $|f|\le |u|^{1/n}+|v|^{1/n}$，两根分别属于相应素理想，故 $f$ 在和中。这证明根性。若和为真，商作为 $C/\mathfrak p$ 的保序商仍是全序，故由 (a) 它为素。

**(e)** 由 (a)，$\mathfrak U(x)$ 素当且仅当每个 $f$ 在某个 $x$ 的邻域迹上全为非负或全为非正。对任一符号集 $S_f\subset X$，$S_f$ 在 $X$ 中闭，且其在 $\beta X$ 的闭包为 $x$ 的邻域当且仅当 $S_f$ 包含某个这样的邻域迹（用 $X$ 的稠密性）。若使用取值于扩展实数的 $\bar f$，同一判准成立，因为相应符号集在 $\beta X$ 中闭，且与 $X$ 的交为 $S_f$。

例取 $X=\mathbb N\cup\{x\}$，整数点孤立，而 $x$ 的基本邻域是 $\{x\}\cup D$，$D$ 属于一个自由超滤子。该空间有开闭基，故完全正则。两个符号集合至少一个在超滤子中；连续性保证 $f(x)$ 也有该符号，故 $\mathfrak U(x)$ 素。然而 $f(n)=1/(n+1), f(x)=0$ 连续，属于 $\mathfrak J(x)$ 且不在任何 $x$ 邻域上消失，所以 $\mathfrak U(x)$ 不是极大理想。

**(f)** 对 $x\in X$，$\mathfrak J(x)$ 就是 $f(x)=0$ 的理想。如果邻域的每个可数交仍为邻域，则每个 $Z(f)$（$f(x)=0$）是邻域，因为它等于 $\bigcap_{n\ge1}\{|f|<1/n\}$。反之，给定开邻域 $U_n$，用完全正则性选 $f_n:X\to[0,1]$，在 $x$ 为 $0$，在 $X\setminus U_n$ 为 $1$。一致收敛和 $\sum_n2^{-n}f_n$ 连续且在 $x$ 为零，其零点集包含于 $\bigcap_n U_n$。若两理想相等，此零点集是邻域，故可数交亦是邻域。

**(g)** 这里 $\mathcal C^\infty$ 指有界连续函数。对于其中处处不为零的函数组成的乘性集 $S$，正确的结论是 $S^{-1}\mathcal C^\infty\simeq C$。因为这些分母在 $C$ 中可逆，而且任意 $f\in C$ 都是有界连续函数 $f/(1+|f|)$ 与处处非零的有界函数 $1/(1+|f|)$ 之商；局部化映射也明显单射。若“全分式环”按通常意义取所有非零因子作分母，题设等同一般不成立。例如 $X=[0,1]$ 时所有连续函数已有界，而 $t\mapsto t$ 是非零因子（从 $tg=0$ 在 $(0,1]$ 得 $g=0$，再由连续性得 $g(0)=0$）却不可逆。

---
