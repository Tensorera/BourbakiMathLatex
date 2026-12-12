## 题面

在 Hausdorff 拓扑向量空间 E 中，称闭凸集 A 为抛物的，如果对每个 $z \notin A$，每条以 $z$ 为起点且含于 $z + C_A$ 中的半直线都与 A 相交。

**a)** 给出 $\mathbf{R}^2$ 中一个抛物凸集 A 的例子，使 $C_A$ 不只是一条半直线。b) 设 A 是 E 中一个闭凸集，满足 $C_A \neq \{0\}$，但 A 不是抛物的。证明：若 $z \notin A$ 使 $z + C_A$ 含有一条以 $z$ 为端点且不与 A 相交的半直线 D，则 $A \cup \{z\}$ 的凸包与以 $z$ 为顶点、由 A 生成的尖锥在 E 中都不是闭的。

进一步，若 $\mathbf{D}'$ 是以 $z$ 为起点且与 $\mathbf{D}$ 相反的闭半直线（于是 $\mathbf{D} = 2z - \mathbf{D}'$），则 $\mathbf{D}' + \mathbf{A}$ 在 $\mathbf{E}$ 中不是闭的，且存在一个平面 $\mathbf{P}$（包含 $\mathbf{D}$）与一个闭凸集 $\mathbf{B} \subset \mathbf{P}$，使 $\mathbf{B} \cap \mathbf{A} = \varnothing$，但 $\mathbf{B}$ 与 $\mathbf{P} \cap \mathbf{A}$ 的距离（关于 $\mathbf{P}$ 上任一范数）为零。

**c)** 在 E 中，设 A 是局部紧且抛物的闭凸集；证明：若 $\mathbf{B} \subset \mathbf{E}$ 是闭的且凸的，则 $\mathbf{A} - \mathbf{B}$ 是闭的（与习题 16 同法）。

**d)** 设 A、$A'$ 是 E 中两个局部紧且抛物的闭凸子集；证明：$A \cup A'$ 的凸包在 E 中是闭的（与习题 16 同法）。在 $\mathbf{R}^2$ 中给出一个例子，其中 $\mathbf{A}$ 是抛物的，$\mathbf{A}'$ 非抛物，而 $\mathbf{A} \cup \mathbf{A}'$ 的凸包在 $\mathbf{R}^2$ 中不是闭的。

**e)** 在 E 中，设 A 是局部紧且抛物的闭凸集；证明：对所有 $z \notin \mathbf{A}$，以 $z$ 为顶点、由 A 生成的尖凸锥在 E 中是闭的（利用 $d$）。

$f$ ) 设 $\mathbf{E}_1, \mathbf{E}_2$ 是两个 Hausdorff 拓扑空间，$\mathbf{A}_1$（相应地 $\mathbf{A}_2$）是 $\mathbf{E}_1$（相应地 $\mathbf{E}_2$）中的一个闭凸集，且是抛物的。证明：集 $\mathbf{A}_1 \times \mathbf{A}_2$ 在 $\mathbf{E}_1 \times \mathbf{E}_2$ 中是抛物的。

\* **g)** 证明：无穷维的桶型空间不包含既局部紧又非紧的抛物闭凸集。

$h$ ) 设 $\mathrm{E}_0 = l^2 (\mathbf{N})$；在 $\dot{\mathrm{E}}_0$ 中，设 $\mathbf{K}$ 是这样的点 $x = (\xi_n)$ 所成之集：$|\xi_n| \leqslant 1 / (n + 1)$ 对一切 $n$ 成立；$\mathbf{K}$ 是紧的。以 0 为顶点、由 $\mathbf{K}$ 生成的锥 E 是 $\mathrm{E}_0$ 的一个向量子空间，且 $\mathbf{K}$ 在 E 中是吸收的。设 $p$ 为 $\mathbf{K}$ 在 E 中的度规；它是一个下半连续函数。在赋范乘积空间 $\mathrm{E} \times \mathbf{R}$ 中，证明：由点 $(x, \zeta)$（$\zeta \geqslant (p(x))^2$）所成的集 A 是闭的、凸的、抛物的且局部紧的。证明：$\mathrm{A} + (-\mathrm{A})$ 与 $\mathrm{A} \cup (-\mathrm{A})$ 的凸包都不是局部紧的。 *

## 解答

**a)** 取 $f(x)=|x|-\log(1+|x|)$，令 $A=\{(x,y):y\ge f(x)\}$。左右导数在零处接合为 $0$，且导数单调，故 $f$ 凸。它是 $1$-Lipschitz，且 $f(x)/|x|\to1$，由此 $C_A=\{(u,v):v\ge|u|\}$。确实 $v\ge |u|$ 时沿该方向仍在上图；若 $u\ne0$ 且 $v<|u|$，从 $(0,0)$ 出发最终会落在图下，若 $u=0,v<0$ 则立即落在图下。每个非零 $(u,v)\in C_A$ 都使 $y+tv-f(x+tu)$ 终为正：当 $u=0$ 时因 $v>0$，当 $u\ne0$ 时因 $v\ge |u|$ 且 $\log(1+|x+tu|)\to\infty$。所以 $A$ 抛物，且 $C_A$ 有二维内部。

**b)** 平移使 $z=0$，令 $D=\mathbf R_+v$，$v\ne0$。若 $a\in A$，则 $a+nv\in A$，故 $(a+nv)/n$（$n\ge1$）在 $\operatorname{conv}(A\cup\{0\})$ 及生成锥中且趋于 $v$。但 $v$ 在两集之外，因为 $A$ 与它的正射线不交。所以两集都不闭。

原书及题面接着声称 $D'+A$ 必不闭，这在一般情形不成立。取 $A=\{(x,y):y\ge1\}$、$z=0$、$v=(1,0)$，则 $D'+A=A$，仍闭。事实上 $D'+A=A+\mathbf R v$，为沿 $v$ 方向商映射下 $A$ 的像的全原像；它闭当且仅当该像闭。

所要求的平面与零距离集合仍能构造。整线 $\mathbf R v$ 皆不遇 $A$，否则从负向的交点沿 $v$ 走到 $0$ 即矛盾。取 $a\in A$，在 $P=\operatorname{span}(a,v)$ 中写坐标 $s a+t v$。$P\cap A$ 的点均有 $s>0$，因为它包含 $a$，与 $s=0$ 不相交，且凸。置 $m=\inf\{s: s a+t v\in A\}$，令
$$
B=\{s a+t v:t>0,\ s\le m-1/t\}.
$$
这是闭凸集（函数 $m-1/t$ 凹，且在 $t\downarrow0$ 时趋于 $-\infty$），与 $A$ 不交。取 $A$ 中 $s$ 逐渐趋于 $m$ 的点，再沿 $v$ 把各自的 $t$ 增至任意大的正数。与同一 $t$ 下的 $B$ 中点 $(m-1/t)a+t v$ 的矢量差是 $(s-m+1/t)a$，可任意小。

**c)** 若 $C_A\cap C_B=\{0\}$，用第 16 题交换 $A,B$ 后再取负。若 $0\ne v\in C_A\cap C_B$、$B$ 非空，则任取 $c\in E,b\in B$。从 $c+b$ 出发的 $v$ 射线上有一点 $c+b+tv\in A$（若起点已在 $A$ 可取 $t=0$）。而 $b+tv\in B$，故 $A-B=E$。

**d)** 若 $0\ne v\in C_A\cap(-C_{A'})$，从任意点朝 $v$ 与 $-v$ 分别走能到达 $A$、$A'$，因此凸包为 $E$。否则取 $a\in A,a'\in A'$，设 $t_i x_i+(1-t_i)x'_i\to z$，其中 $t_i\in[0,1],x_i\in A,x'_i\in A'$。取子网使 $t_i\to t$。令 $u_i=t_i(x_i-a)\in A-a$、$u'_i=(1-t_i)(x'_i-a')\in A'-a'$，则 $u_i+u'_i$ 收敛。第 16 题中的归一化论证给出 $u_i$ 的收敛子网：取使 $(A-a)\cap\overline U$ 紧的零邻域 $U$；若 $u_i$ 不经常落在任何 $n\overline U$ 中，则沿逃离 $n\overline U$ 的子网归一化，得到非零 $v\in C_A$。因 $u_i+u'_i$ 收敛，用相同因子归一化 $u'_i$ 得 $-v\in C_{A'}$，矛盾。若经常落在某 $n\overline U$，由其中交集紧可取所需子网，且此时 $u'_i$ 也收敛。

设两极限为 $u,u'$。若 $0<t<1$，直接除以系数并用闭性得 $z\in\operatorname{conv}(A\cup A')$。若 $t=0$，对每个 $s\ge0$ 有 $s u_i\in A-a$ 最终成立，故 $u\in C_A$；同时 $z=u+b$，其中 $b=a'+u'\in A'$。若 $u\ne0$，$b+u$ 或在 $A$，或由抛物性知存在从 $b+u$ 沿 $u$ 到 $A$ 的一点，于是 $b+u$ 是该点和 $b$ 的凸组合。$u=0$ 的结论直接，$t=1$ 时交换两集同理。空集情形显然。

反例取 $A=\{0\}$、$A'=\{(x,y):y\ge1\}$。前者抛物，后者见 b) 不抛物；凸包是 $\{(x,y):y>0\}\cup\{0\}$，不闭。

**e)** 由 d)，$K=\operatorname{conv}(A\cup\{z\})$ 闭。若 $z+t_i(a_i-z)\to x$，$t_i\ge0$，在扩充区间 $[0,\infty]$ 中取子网使 $t_i$ 有极限。若极限为 $+\infty$，则 $a_i\to z$，与 $A$ 闭且 $z\notin A$ 矛盾。若极限为正实数，则除以 $t_i$ 得 $x$ 在锥中。若为零，则最终 $z+t_i(a_i-z)\in K$，所以 $x\in K$，也在锥中。

**f)** 原文也误将向量空间写成拓扑空间，并且即使采用向量空间，该断言一般仍假。取 $E_1=E_2=\mathbf R^2$、$A_1=A_2=\{(s,t):t\ge s^2\}$。各因子的渐近锥正是非负竖直射线，任何从任一点出发的正竖直射线都能到达该上图，故各自抛物。取第一分量起点在 $A_1$ 外、方向分量为零，第二分量方向为正竖直；所得乘积渐近锥中的射线从未进入乘积。一般，只要每个起点分量在对应集合外时其方向分量非零，因子抛物性及渐近锥性质就保证乘积射线最终进入。

**g)** 若有局部紧非紧的抛物闭凸集 $A$，由第 15 题 b) 取 $0\ne v\in C_A$。固定 $a\in A$，取其紧凸邻域 $K=A\cap(a+U)$，其中 $U$ 是闭凸零邻域（桶型空间按通常定义为局部凸）。对任意 $x\in E$，抛物性给出 $t\ge0$ 使 $a+x+tv\in A$，且 $a+tv\in A$。将两点以 $a$ 为中心缩小到 $K$，得到某个正倍的 $x$ 在 $K-K$，所以 $K-K$ 为紧、凸、均衡且吸收的桶。它是零邻域，故 $E$ 局部紧，从而有限维，矛盾。

**h)** $K$ 闭且坐标有界，其 $\ell^2$ 尾部范数由 $\sum_{n>N}(n+1)^{-2}$ 一致控制，故全有界且紧。$E=\bigcup_{m\ge1}mK$ 为向量空间，$p(x)=\sup_n(n+1)|x_n|$ 是有限范数，且各下水平集 $tK$ 闭，因此下半连续。$p^2$ 凸，故 $A$ 是闭凸集。再将 $A$ 截于高程 $\zeta\le M$，得到 $\sqrt M K\times[0,M]$ 的闭子集，因而紧；每一点取更大的 $M$ 得局部紧。

若 $(y,\eta)\in C_A$，从 $(0,0)$ 出发必须有 $t\eta\ge t^2p(y)^2$ 对所有 $t>0$ 成立，故 $y=0,\eta\ge0$；反向显然。每个正竖直方向最终越过给定 $x$ 处的有限值 $p(x)^2$，所以 $A$ 抛物。最后每个 $(x,\zeta)$ 都可写成 $(x,M)-(0,M-\zeta)$，其中 $M$ 充分大，故 $A+(-A)=E\times\mathbf R$。其一半包含于 $\operatorname{conv}(A\cup(-A))$，故此凸包也为全空间。$E$ 含所有有限支撑序列，因而这个赋范空间无穷维，不局部紧。

---
