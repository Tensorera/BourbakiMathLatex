## 题面

**第 12 题** ¶

设 K 是一个域。令 g 为李 K-代数，M 为 g-模。令$C^{p}(\mathfrak{g}, \mathrm{M})$表示从$g^{p}$到 M 的交错线性映射空间。记$C^{0}(\mathfrak{g}, \mathrm{M}) = \mathrm{M}$，并且当 p< 0 时，$C^{p}(\mathfrak{g}, \mathrm{M}) = \{0\}$。令$C^{*}(\mathfrak{g}, \mathrm{M})$为各个$C^{p}(\mathfrak{g}, \mathrm{M})$的直和。$C^{*}(\mathfrak{g}, \mathrm{M})$中的元素称为 g 取值于 M 的上链；$C^{p}(\mathfrak{g}, \mathrm{M})$中的元素称为 p 次上链。对于所有$y \in g$，记$i(y)$为$C^{*}(\mathfrak{g}, \mathrm{M})$的自同态；它将每个子空间$C^{p}(\mathfrak{g}, \mathrm{M})$映到$C^{p-1}(\mathfrak{g}, \mathrm{M})$，并且当 p> 0 时由下式给出：

$$
(i (y) f) \left(x _ {1}, \dots , x _ {p - 1}\right) = f \left(y, x _ {1}, \dots , x _ {p - 1}\right).\tag{1}
$$

有$i(y)^{2}=0$。

**(a)** g 的伴随表示与 g 在 M 上的表示在从$g^{p}$到 M 的多线性映射空间上定义了 g 的一个表示。证明$C^{p}(g, M)$在此表示下稳定。令$\theta$为 g 在$C^{*}(g, M)$上的上述表示。证明：

$$
\theta (x) i (y) - i (y) \theta (x) = i ([ x, y ])
$$

对 g 中所有 x、y。

**(b)** 证明存在唯一的自同态$d$，它作用于$\mathrm{C}^*(\mathfrak{g},\mathrm{M})$，将$\mathrm{C}^p (\mathfrak{g},\mathrm{M})$映到$\mathrm{C}^{p + 1}(\mathfrak{g},\mathrm{M})$，使得

$$
d i (y) + i (y) d = \theta (y)\tag{3}
$$

对所有$y \in \mathfrak{g}$。（按上链次数作归纳。）证明，对$f \in \mathrm{C}^p(\mathfrak{g}, \mathbf{M})$：

$$
\begin{array}{r l} d f (x _ {1}, x _ {2}, \dots , x _ {p + 1}) & = \sum_ {i <   j} (- 1) ^ {i + j} f ([ x _ {i}, x _ {j} ], x _ {1}, \dots , \hat {x} _ {i}, \dots , \hat {x} _ {j}, \dots , x _ {p + 1}) \\ & \quad + \sum_ {i} (- 1) ^ {i + 1} (x _ {i}) _ {\mathrm{M}} f (x _ {1}, \dots , \hat {x} _ {i}, \dots , x _ {p + 1}) \end{array}
$$

（其中字母上方的符号\^{}表示省略该字母）。

**(c)** 证明，对所有$y \in g$，

$$
d \theta (y) = \theta (y) d.\tag{4}
$$

（先利用 (2) 和 (3) 证明$d\theta(y) - \theta(y)d$与每个$i(x)$交换。然后按上链次数作归纳。）

**(d)** 证明$d^2 = 0$。（先利用 (3) 和 (4) 证明$d^2$与每个$i(x)$交换。然后按上链次数作归纳。）

**(e)** $d$在$\mathrm{C}^p (\mathfrak{g},\mathrm{M})$上的限制的核为$\mathrm{Z}^p (\mathfrak{g},\mathrm{M})$，其中元素称为取值于 M 的$p$次上循环。$d$在$\mathrm{C}^{p - 1}(\mathfrak{g},\mathrm{M})$上的限制的像为$\mathrm{B}^p (\mathfrak{g},\mathrm{M})$，其中元素称为取值于 M 的$p$次上余边界。因此$\mathrm{B}^p (\mathfrak{g},\mathrm{M})\subset \mathrm{Z}^p (\mathfrak{g},\mathrm{M})$。商空间

$$
\mathrm{Z} ^ {p} (\mathfrak {g}, \mathrm{M}) / \mathrm{B} ^ {p} (\mathfrak {g}, \mathrm{M}) = \mathrm{H} ^ {p} (\mathfrak {g}, \mathrm{M})
$$

称为 g 的 p 次、取值于 M 的上同调空间。$\mathrm{H}^{p}(\mathfrak{g},\mathrm{M})$的直和记为$\mathrm{H}^{*}(\mathfrak{g},\mathrm{M})$。证明$\mathrm{H}^{0}(\mathfrak{g},\mathrm{M})$可与 M 的不变元集合等同。令$\phi$为从 g-模 M 到 g-模 N 的同态。对所有$f \in \mathrm{C}^{p}(\mathfrak{g},\mathrm{M})$，$\phi \circ f \in \mathrm{C}^{p}(\mathfrak{g},\mathrm{N})$，因此$\phi$可延拓为 K-线性映射$\phi'$：$\mathrm{C}^{*}(\mathfrak{g},\mathrm{M}) \to \mathrm{C}^{*}(\mathfrak{g},\mathrm{N})$。证明$\phi' \circ d = d \circ \phi'$。由此推出$\phi'$定义了同态

$$
\tilde {\phi} \colon \mathrm{H} ^ {*} (\mathfrak {g}, \mathrm{M}) \to \mathrm{H} ^ {*} (\mathfrak {g}, \mathrm{N})
$$

其称为与$\phi$相关的同态。

**(f)** 令 L 为 M 的子 g-模，N 为商 g-模 M/L。规范同态$L \stackrel{\iota}{\rightarrow} M \stackrel{p}{\rightarrow} N$定义了同态：

$$
\begin{array}{l} \mathrm{C} ^ {*} (\mathfrak {g}, \mathrm{L}) \xrightarrow {\iota^ {\prime}} \mathrm{C} ^ {*} (\mathfrak {g}, \mathrm{M}) \xrightarrow {p ^ {\prime}} \mathrm{C} ^ {*} (\mathfrak {g}, \mathrm{N}), \\ \mathrm{H} ^ {n} (\mathfrak {g}, \mathrm{L}) \xrightarrow {\iota^ {n}} \mathrm{H} ^ {n} (\mathfrak {g}, \mathrm{M}) \xrightarrow {p ^ {n}} \mathrm{H} ^ {n} (\mathfrak {g}, \mathrm{N}). \end{array}
$$

证明$\iota'$是单射，且其像为$p'$的核，并且$p'$是满射。对任意$c \in \mathrm{H}^n(\mathfrak{g},\mathrm{N})$，令$z \in \mathrm{Z}^n(\mathfrak{g},\mathrm{N})$为$c$的一个代表元，并令$a \in \mathrm{C}^n(\mathfrak{g},\mathrm{M})$满足$p'(a) = z$；证明$da \in \mathrm{Z}^{n+1}(\mathfrak{g},\mathrm{L})$，且其在$\mathrm{H}^{n+1}(\mathfrak{g},\mathrm{L})$中的类只依赖于$c$；将此类记为$\delta^n c$。证明以下同态序列：

$$
\begin{array}{r l} 0 \longrightarrow & \mathrm{H} ^ {0} (\mathfrak {g}, \mathrm{L}) \stackrel {{\iota ^ {0}}} {{\longrightarrow}} \mathrm{H} ^ {0} (\mathfrak {g}, \mathrm{M}) \stackrel {{p ^ {0}}} {{\longrightarrow}} \mathrm{H} ^ {0} (\mathfrak {g}, \mathrm{N}) \stackrel {{\delta^ {0}}} {{\longrightarrow}} \\ & \longrightarrow \mathrm{H} ^ {1} (\mathfrak {g}, \mathrm{L}) \stackrel {{\iota ^ {1}}} {{\longrightarrow}} \mathrm{H} ^ {1} (\mathfrak {g}, \mathrm{M}) \stackrel {{p ^ {1}}} {{\longrightarrow}} \mathrm{H} ^ {1} (\mathfrak {g}, \mathrm{N}) \stackrel {{\delta^ {1}}} {{\longrightarrow}} \dots \end{array}
$$

是一个正合序列。

**(g)** 按 (f) 的记号，正合序列：

$$
0 \to \mathscr {L} (\mathrm{N}, \mathrm{L}) \to \mathscr {L} (\mathrm{N}, \mathrm{M}) \to \mathscr {L} (\mathrm{N}, \mathrm{N}) \to 0
$$

定义了一个正合序列

$$
\mathrm{H} ^ {0} (\mathfrak {g}, \mathscr {L} (\mathrm{N}, \mathrm{M})) \rightarrow \mathrm{H} ^ {0} (\mathfrak {g}, \mathscr {L} (\mathrm{N}, \mathrm{N})) \rightarrow \mathrm{H} ^ {1} (\mathfrak {g}, \mathscr {L} (\mathrm{N}, \mathrm{L})).
$$

N 的恒等映射是$\mathcal{L}(\mathrm{N},\mathrm{N})$中的一个不变元，因而是$\mathrm{H}^{0}(\mathfrak{g},\mathcal{L}(\mathrm{N},\mathrm{N}))$中的一个元素；令 c 为它在$\mathrm{H}^{1}(\mathfrak{g},\mathcal{L}(\mathrm{N},\mathrm{L}))$中的像。于是，M 中存在补充 L 的子 g-模的充要条件是 c=0。（此条件意味着 u 是$\mathrm{H}^{0}(\mathfrak{g},\mathcal{L}(\mathrm{N},\mathrm{M}))$中某个元素的像，即从 g-模 N 到 g-模 M 的一个同态；此时$v(\mathrm{N})$就是所求的补子。）

**(h)** 证明$Z^{1}(\mathfrak{g},\mathfrak{g})$（其中 g 通过伴随表示视为 g-模）可与 g 的导子空间等同，且$B^{1}(\mathfrak{g},\mathfrak{g})$可与 g 的内导子空间等同。

**(i)** 令$\mathfrak{a}$和$\mathfrak{b}$为两个李 K-代数，其中$\mathfrak{b}$为交换代数，且$\mathfrak{b} \xrightarrow{\lambda} \mathfrak{g} \xrightarrow{\mu} \mathfrak{a}$是$\mathfrak{a}$通过$\mathfrak{b}$的扩张。对于所有$x \in \mathfrak{g}$，$\mathrm{ad}_{\mathfrak{a}} x$在$\mathfrak{b}$上的限制只取决于$x$模$\mathfrak{b}$的类，因此$\mathfrak{a}$上具有$\mathfrak{b}$-模结构。令$\nu$为从$\mathfrak{a}$到$\mathfrak{g}$的 K-线性映射，满足$\mu \circ \nu$是$\mathfrak{a}$的恒等映射。对于$x, y$中的$\mathfrak{a}$，记$f(x, y) = [\nu x, \nu y] - \nu([x, y])$。证明$f \in Z^2(\mathfrak{a}, \mathfrak{b})$，且$c$（即$f$在$H^2(\mathfrak{a}, \mathfrak{b})$中的类）不依赖于$\nu$的选择。对于$\mathfrak{a}$通过$\mathfrak{b}$的两个扩张，若它们定义了相同的$\mathfrak{a}$-模结构（作用于$\mathfrak{b}$），则二者等价的充要条件是相应的类$c \in H^2(\mathfrak{a}, \mathfrak{b})$相同。该扩张无本质的充要条件是$c = 0$。若 B 是$\mathfrak{a}$-模且$c \in H^2(\mathfrak{a}, \mathfrak{B})$，则存在$\mathfrak{a}$通过 B（将 B 视为交换李代数）的扩张，它在 B 上定义给定的$\mathfrak{a}$-模结构，并实现$c$这一$H^2(\mathfrak{a}, \mathfrak{B})$中的给定元素。

**(j)** 令 g 为定义在 K 上的有限维李代数，U 为其包络代数，h 为 g 的理想，β 为定义在 g 上且在 h 上限制非退化的不变双线性形式，$(y_{i})_{1 \leqslant i \leqslant n}$和$(y_{i}')_{1 \leqslant i \leqslant n}$为 h 的两组基，满足

$\beta(y_i, y_i') = \delta_{ij}, t = \sum_{i=1}^{n} y_i y_i' \in \mathbf{U}, \mathbf{M}$，$g$-模中的$\rho$是$\mathrm{C}^*(\mathfrak{g}, \mathbf{M})$的自同态，它将每个$\mathrm{C}^p(\mathfrak{g}, \mathbf{M})$映到$\mathrm{C}^{p-1}(\mathfrak{g}, \mathbf{M})$，并且当$p > 0$时由下式定义：

$$
(\wp f) (x _ {1}, \dots , x _ {p - 1}) = \sum_ {k = 1} ^ {n} (y _ {k}) _ {\mathrm{M}} f (y _ {k} ^ {\prime}, x _ {1}, \dots , x _ {p - 1}).
$$

最后，令$\Gamma$为$C^*(g, M)$的自同态，它延拓$t_M$，将每个上链$f$（次数为$>0$）映到上链$t_M \circ f$。证明$\rho d + d\rho = \Gamma$。（若对$x \in g$，写作：

$$
[ x, y _ {k} ] = \sum_ {l = 1} ^ {n} a _ {k l} y _ {l}, \quad [ x, y _ {k} ^ {\prime} ] = \sum_ {l = 1} ^ {n} a _ {k l} ^ {\prime} y _ {l} ^ {\prime},
$$

·先证明$a_{kl} = -a_{lk}^{\prime}$。)由此推出$\Gamma d = d\Gamma$。若 M 是 K 上有限维的简单模，$\beta$是相应的双线性形式，且 dim$\mathfrak{h}$不被 K 的特征整除，证明对所有 p 都有$\mathrm{H}^{p}(\mathfrak{g},\mathrm{M})=\{0\}$。~（利用命题 12，证明$\Gamma$是$\mathrm{C}^{*}(\mathfrak{g},\mathrm{M})$的自同构，因而在$\mathrm{Z}^{p}(\mathfrak{g},\mathrm{M})$和$\mathrm{B}^{p}(\mathfrak{g},\mathrm{M})$上诱导自同构。对于

$$
f \in \mathrm{Z} ^ {p} (\mathfrak {g}, \mathrm{M}), \quad \Gamma f = (d \rho + \rho d) f = d \rho f \in \mathrm{B} ^ {p} (\mathfrak {g}, \mathrm{M}),
$$

于是$Z^{p}(\mathfrak{g},\mathbf{M}) = \mathrm{B}^{p}(\mathfrak{g},\mathbf{M}).$

## 解答

以下记 $x_M$ 为 $x$ 在 $M$ 上的作用，$i_x=i(x)$。由交错性，$i_x^2=0$。

**(a)** 伴随作用与给定作用诱导的公式为
$$
(\theta(x)f)(x_1,\ldots,x_p)=x_M f(x_1,\ldots,x_p)
-\sum_{j=1}^p f(x_1,\ldots,[x,x_j],\ldots,x_p).
$$
这是李表示，因为值空间上的作用和不同槽位上的作用分别给出交换的表示。它保持交错性：两个输入相等时，无关槽位的项为零，相关两个槽位的项按变号抵消。比较在 $f$ 的首槽放入 $y$ 前后所得的两式，唯一额外项是 $f([x,y],x_1,\ldots)$，故 $[\theta(x),i_y]=i_{[x,y]}$。

**(b)** 在 $C^0$ 上，插入恒等式迫使 $(dm)(y)=y_Mm$。一般若已在 $C^{p-1}$ 定义 $d$，则对 $f\in C^p$ 只能令 $(df)(y,x_1,\ldots,x_p)=(\theta(y)f-di_yf)(x_1,\ldots,x_p)$。存在性由下式核对：
$$
\begin{aligned}
(df)(x_1,\ldots,x_{p+1})
={}&\sum_{i<j}(-1)^{i+j}
  f([x_i,x_j],x_1,\ldots,\widehat x_i,\ldots,\widehat x_j,\ldots,x_{p+1})\\
&+\sum_i(-1)^{i+1}(x_i)_M
  f(x_1,\ldots,\widehat x_i,\ldots,x_{p+1}).
\end{aligned}
$$
它多线性。当两个相邻输入相等时，包含这两者的括号项为零，不涉及这两者的项因 $f$ 交错为零，而仅涉及一个的成对项因符号相反而相消。因此它交错，特征二也适用。将第一输入设为 $y$ 时，第一槽的作用项及与第一槽配对的括号项，在把括号移至正确槽位后，给出 $\theta(y)f$；其余项是 $-di_y f$。于是该式满足恒等式并由递推唯一。

**(c)** 令 $E=d\theta(y)-\theta(y)d$，则（a）、（b）给出
$$
Ei_x+i_xE=[\theta(x),\theta(y)]+d i_{[y,x]}+i_{[y,x]}d
=\theta([x,y])+\theta([y,x])=0.
$$
对阶数零，$i_xE=0$，所以 $E=0$ 在这一阶。归纳时 $i_xEf=-Ei_xf=0$，且正阶上链若被所有插入消去便为零，故 $E=0$。

**(d)** 由（b）有 $d^2i_x-i_xd^2=d\theta(x)-\theta(x)d=0$。对上链次数作同样的归纳，得 $d^2=0$。

**(e)** 有 $B^0=0$，而 $dm=0$ 等价于 $x_Mm=0$ 对所有 $x$ 成立，因此 $H^0=M^{\mathfrak g}$。公式（b）中，系数模只通过线性运算和 $x_M$ 的作用出现。模同态 $\phi$ 与它们都交换，故 $\phi'd=d\phi'$，从而保持上循环和上边界，诱导所述同调同态。

**(f)** 每阶上链为 $\operatorname{Hom}_K(\bigwedge^n\mathfrak g,-)$。取 $N\to M$ 的线性截面可知 $p'$ 满射，逐值判断又可知 $\iota'$ 单射且其像恰为 $\ker p'$。若 $a$ 提升上循环 $z$，则 $p'(da)=dz=0$，故 $da$ 取值于 $L$，且 $d^2a=0$。更换提升会使 $da$ 改变一个 $L$-值边界。若更换代表为 $z+db$，先提升 $b$ 至 $M$，给 $a$ 加相应的边界，因 $d^2=0$ 不改变 $da$。因此定义出线性的 $\delta^n$。

验证正合性时，若一个 $M$-值上循环 $m$ 的像在 $N$ 中是 $db$，提升 $b$ 后从 $m$ 减去其边界，所得是 $L$-值上循环，故 $\ker p^n=\operatorname{im}\iota^n$。若 $\delta^n[z]=0$，则提升 $a$ 的 $da$ 是某个 $L$-值边界，减去相应的 $L$-值上链可使 $a$ 成为上循环，故 $\ker\delta^n=\operatorname{im}p^n$。若 $L$-值上循环 $l$ 在 $M$ 成为 $da$，则 $p'(a)$ 是上循环且 $\delta^{n-1}[p'(a)]=[l]$，故 $\ker\iota^n=\operatorname{im}\delta^{n-1}$。这些像包含于对应核也由同一构造直接得到。在零阶没有边界，$\iota^0$ 因而单射。

**(g)** 对 $\operatorname{Hom}_K(N,-)$ 作用于系数短正合列，逐值判断及线性截面给出新短正合列，且各箭头都是 $\mathfrak g$-同态。由（f）的正合性，$\delta^0[\mathrm{id}_N]=0$ 等价于存在 $\mathfrak g$-同态 $s:N\to M$ 且 $ps=1$。此时 $s(N)$ 是 $L$ 的稳定补子。反过来，若有稳定补子，$p$ 在其上的逆就是这样的截面。

**(h)** 在伴随模中 $df(x,y)=[x,f(y)]-[y,f(x)]-f([x,y])$，所以 $df=0$ 是导子条件。零阶边界为 $x\mapsto[x,m]$，与所有内导子组成同一空间。

**(i)** 把 $\mathfrak b$ 识别为交换理想。定义 $x\cdot b=[\nu x,b]$，因两个提升只差 $\mathfrak b$ 元素而与提升无关。Jacobi 恒等式表明它是 $\mathfrak a$ 的表示；这里应是 $\mathfrak b$ 为 $\mathfrak a$-模。定义的 $f(x,y)$ 在 $\mathfrak b$ 内，且交错。展开 $\nu x,\nu y,\nu z$ 的 Jacobi 公式，并用 $[\nu y,\nu z]=\nu[y,z]+f(y,z)$，得到
$$
\sum_{\mathrm{cyc}}\bigl(x\cdot f(y,z)+f(x,[y,z])\bigr)=0,
$$
即 $df=0$。若 $\nu'=\nu+h$ 且 $h:\mathfrak a\to\mathfrak b$，展开得 $f'=f+dh$，所以同调类与截面无关。

反过来，取给定模 $B$ 的任一二上循环 $f$，在 $\mathfrak a\oplus B$ 上置
$$
[(x,b),(y,c)]=([x,y],\,x\cdot c-y\cdot b+f(x,y)).
$$
这是李括号：三重 $\mathfrak a$ 项由 $df=0$ 消去，含一个 $B$ 的项由表示条件消去，含至少两个 $B$ 的项为零。它实现给定的作用和类，且每个扩张通过选线性截面都具有这个形式。保持两端恒等的等价必形如 $(x,b)\mapsto(x,b+h(x))$，直接代入表明它存在当且仅当两个上循环差一个边界。于是同调类分类扩张；当且仅当类为零时，存在使 $f=0$ 的截面，即扩张分裂。

**(j)** 两组基的配对为 $\beta(y_k,y'_l)=\delta_{kl}$。不变性给出 $\beta([x,y_k],y'_l)+\beta(y_k,[x,y'_l])=a_{kl}+a'_{lk}=0$，等价于
$$
\sum_k [x,y_k]\otimes y'_k+y_k\otimes[x,y'_k]=0.
\tag{5}
$$
令 $A_k$ 表示对上链值作用 $(y_k)_M$，则 $\wp=\sum_k A_k i_{y'_k}$。由（b），
$$
d\wp+\wp d
=\sum_k A_k\theta(y'_k)+\sum_k[d,A_k]i_{y'_k}.
$$
第一项作用在 $f$ 上等于 $t_M f$ 加上各槽位中的附加项 $\sum_k (y_k)_M f(\ldots,[x_i,y'_k],\ldots)$。由（b）的公式，$[d,A_k]$ 只留下作用项中的交换子 $[ (x_i)_M,(y_k)_M]=([x_i,y_k])_M$。在 $i_{y'_k}f$ 上将首槽 $y'_k$ 移回第 $i$ 槽时，移位符号与作用项的符号正好相消。所得附加项为 $\sum_k ([x_i,y_k])_M f(\ldots,y'_k,\ldots)$，与第一项的附加项按（5）相消。故 $d\wp+\wp d=\Gamma$。再用 $d^2=0$，得 $\Gamma d=d\Gamma$。

最后，当 $\beta(x,y)=\operatorname{Tr}_M(x_M y_M)$ 是 $M$ 的迹形式，$\operatorname{Tr}_M(t_M)=\dim\mathfrak h\ne0$ 于 $K$。式（5）也说明 $t$ 是中心元，所以 $t_M$ 是简单模上的非零模自同态，必可逆。其逐值作用 $\Gamma$ 及其逆与 $d$ 交换。对任何上循环 $f$，$\Gamma f=d\wp f$ 为边界，意义是在上同调上 $\Gamma$ 同时可逆且为零，故所有 $H^p$ 都为零。

---
