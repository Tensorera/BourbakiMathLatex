## 题面

**第 19 题** ¶

设 F 是环 A 的左理想的一个集合；假设 F 是拓扑化的且幂等的（习题 16 与 18）。

**(a)** 证明若 $\mathfrak{m} \in \mathcal{F}$ ，$\mathfrak{n} \in \mathcal{F}$ 且 $u \in \operatorname{Hom}_{\mathbf{A}}(\mathfrak{n}, \mathbf{A}_s)$ ，则 $\bar{u}^1(\mathfrak{m}) \in \mathcal{F}$ （考虑正合列 $0 \to \mathfrak{n} / \bar{u}^1(\mathfrak{m}) \to \mathbf{A}_s / \bar{u}^1(\mathfrak{m}) \to \mathbf{A}_s / \mathfrak{n} \to 0$ ）。对每个 A-模 M 以及所有 $v \in \operatorname{Hom}_{\mathbf{A}}(\mathfrak{m}, \mathbf{M})$ ，用 $u.v$ 表示 $\mathbf{M}_{(\mathcal{F})}$ （习题 17 (c)）中复合同态 $\bar{u}^1(\mathfrak{m}) \xrightarrow{u} \mathfrak{m} \xrightarrow{v} \mathbf{M}$ 的典范像。证明映射 $(u,v) \mapsto u.v$ 是 Z-双线性的；与之对应有一个 Z-线性映射

$$
\psi_ {m, n} \colon \operatorname{Hom} _ {A} (n, A _ {s}) \otimes_ {\mathbf {Z}} \operatorname{Hom} _ {A} (m, M) \rightarrow M _ {(\mathcal {F})}.
$$

这些映射构成一个正向系，因而它们的正向极限典范地对应于一个 Z-双线性映射

$$
\psi \colon A _ {(\mathcal {F})} \times M _ {(\mathcal {F})} \rightarrow M _ {(\mathcal {F})}.
$$

证明若 $M = A_{s}$ ，则 $\psi$ 是一个内合成规律，它使 $\mathbf{A}_{(\mathcal{F})}$ 成为一个环，而且典范映射 $A \to A_{(\mathcal{F})}$ 对这个结构是环同态。对任意左 A-模 M，$\psi$ 是一个外规律，它在 $\mathbf{M}_{(\mathcal{F})}$ 上定义一个左 $\mathbf{A}_{(\mathcal{F})}$ -模结构；对这个结构（以及典范映射 $A \to A_{(\mathcal{F})}$ ），典范映射 $M \to M_{(\mathcal{F})}$ 是 A-模同态。

**(b)** 若 $i: \mathbf{M} \to \mathbf{M}_{(\mathcal{F})}$ 是典范同态，证明

$$
\operatorname{Ker} (i) = \mathcal {F M}
$$

并且 A-模 Coker $(i) = \mathbf{M}_{(\mathcal{F})} / i(\mathbf{M})$ 是 $\mathcal{F}$ -可忽略的。

**(c)** 对每个左 A-模 M，用 $M_{F}$ 表示左 A-模 $(\mathrm{M}/\mathcal{F}\mathrm{M})_{(\mathcal{F})}$ ，用 $j_{M}$ 表示复合的典范映射

$$
\mathbf {M} \rightarrow \mathbf {M} / \mathcal {F} \mathbf {M} \rightarrow \mathbf {M} _ {\mathcal {F}};
$$

于是 $\operatorname{Ker}(j_{\mathbf{M}}) = \mathcal{F}\mathbf{M}$ ，并且 A-模 $\operatorname{Coker}(j_{\mathbf{M}}) = \mathrm{M}_{\mathcal{F}} / j_{\mathbf{M}}(\mathbf{M})$ 是 $\mathcal{F}$ -可忽略的。

设 $u: \mathrm{P} \to \mathrm{M}$ ，$h: \mathrm{P} \to \mathrm{Q}$ 是 A-模同态，使得 $\operatorname{Ker}(h)$ 与 $\operatorname{Coker}(h)$ 都是 $\mathcal{F}$ -可忽略的；证明存在唯一的 A-同态 $v: \mathrm{Q} \to \mathrm{M}_{\mathcal{F}}$ 使下图交换

$$
\begin{array}{c} \mathrm{P} \xrightarrow {u} \mathrm{M} \\ h \Big \downarrow \qquad \qquad \qquad \qquad \qquad \qquad \qquad \Big \downarrow j _ {\mathrm{M}} \\ \mathrm{Q} \xrightarrow [ v ]{} \mathrm{M} _ {\mathcal {F}} \end{array}
$$

（先化为 h 是单射的情形；然后，把 P 等同于 Q 的一个子模，注意对 $x \in Q$ ，存在 $m \in F$ 使 $mx \in P$ ，并把 x 映为复合同态在 $M_{F}$ 中的典范像

$$
\mathfrak {m} \xrightarrow {x} \mathfrak {m} x \to \mathrm{P} \xrightarrow {u} \mathrm{M} \to \mathrm{M} / \mathcal {F} \mathrm{M.})
$$

**(d)** 对每个 A-模同态 $u: M \rightarrow N$ ，证明存在唯一的同态 $u_{F}: M_{F} \rightarrow N_{F}$ 使下图交换

$$
\begin{array}{c c c} \mathrm{M} & \stackrel {{u}} {{\longrightarrow}} \mathrm{N} \\ j _ {\mathrm{M}} \Big \downarrow & & \Big \downarrow j _ {\mathrm{N}} \\ \mathrm{M} _ {\mathcal {F}} & \stackrel {{u _ {\mathcal {F}}}} {{\longrightarrow}} \mathrm{N} _ {\mathcal {F}} \end{array}
$$

（利用 (a)、(b) 与 (c)）。证明若

$$
0 \longrightarrow \mathrm{M} \stackrel {u} {\longrightarrow} \mathrm{N} \stackrel {v} {\longrightarrow} \mathrm{P}
$$

是 A-模的一个正合列，则序列

$$
0 \longrightarrow \mathrm{M} _ {\mathcal {F}} \stackrel {u \mathcal {F}} {\longrightarrow} \mathrm{N} _ {\mathcal {F}} \stackrel {v \mathcal {F}} {\longrightarrow} \mathrm{P} _ {\mathcal {F}}
$$

是正合的（注意映射 $\mathbf{M} / \mathcal{F}\mathbf{M}\to \mathrm{N} / \mathcal{F}\mathrm{N}$ ——由 $u$ 取商得到——是单射的）。

证明映射 $j_{\mathbf{M}_{\mathcal{F}}}$ 与 $(j_{\mathbf{M}})_{\mathcal{F}}$ 重合且都是同构（因而 $\mathcal{FM}_{\mathcal{F}} = 0$ ）。若 $\mathbf{N}'$ 是 $\mathbf{M}_{\mathcal{F}}$ 的一个子 A-模，则 $(\overline{j_{\mathbf{M}}^{-1}(\mathbf{N}')})_{\mathcal{F}}$ 典范地等同于 $\mathbf{N}_{\mathcal{F}}'$ （注意，若记 $\mathbf{N} = j_{\mathbf{M}}^{-1}(\mathbf{N}')$ ，则 $\mathbf{N}' / j_{\mathbf{M}}(\mathbf{N})$ 是 $\mathcal{F}$ -可忽略的）。

**(e)** 设 M 是一个左 A-模，$\phi: \mathbf{A} \times \mathbf{M} \to \mathbf{M}$ 是 Z-双线性映射 $(a, m) \mapsto am$ 。证明存在唯一的 Z-双线性映射 $\phi_{\mathcal{F}}: \mathbf{A}_{\mathcal{F}} \times \mathbf{M}_{\mathcal{F}} \to \mathbf{M}_{\mathcal{F}}$ 使下图交换

$$
\begin{array}{c} \mathbf {A} \times \mathbf {M} \xrightarrow {\phi} \mathbf {M} \\ j _ {\mathbf {A}} \times j _ {\mathbf {M}} \Big \downarrow \qquad \qquad \qquad \qquad \Big \downarrow j _ {\mathbf {M}} \\ \mathbf {A} _ {\mathcal {F}} \times \mathbf {M} _ {\mathcal {F}} \xrightarrow [ \phi_ {\mathcal {F}} ]{} \mathbf {M} _ {\mathcal {F}} \end{array}
$$

同样在 $A_{F}$ 上定义一个环结构，并在 $M_{F}$ 上定义一个左 $A_{F}$ -模结构。若 $u: M \to N$ 是 A-模同态，则 $u_{F}: M_{F} \to N_{F}$ 是 $A_{F}$ -模同态。为使对每个 A-模 M，映射 $u \mapsto u_{F}$ （从 $\operatorname{Hom}_{\mathbf{A}}(\mathbf{M}, \mathbf{N})$ 到 $\operatorname{Hom}_{\mathbf{A}_{F}}(\mathbf{M}_{F}, \mathbf{N}_{F})$ 的）是双射的，充分必要条件是 $j_{N}$ 是双射的。

**(f)** 取 A 为交换域 K 上的多项式环 K[X, Y] ，F 为 A 的包含理想 m = (X) + (Y) 的某个幂的理想组成的（拓扑化且幂等的）集合。若 M = A/AX 且 u: A → M 是典范映射，证明 $u_{F}: A_{F} \to M_{F}$ 不是满射的。（证明 $A_{F}$ 等同于 A，而 $M_{F}$ 等同于 K[ $\overline{Y}$ , 1/ $\overline{Y}$ ] ，其中 $\overline{Y}$ 是 Y 在 M 中的类，于是 X $\overline{Y}$ = 0 且 X(1/ $\overline{Y}$ ) = 0。）

**(g)** 若令 $\mathcal{F}^1\mathrm{M} = \mathrm{M}_{\mathcal{F}} / j_{\mathrm{M}}(\mathrm{M})$ ，证明对 A-模的每个正合列 $0\to \mathrm{M}\to \mathrm{N}\to \mathrm{P}\to 0$ ，有一个正合列

$$
0 \rightarrow \mathcal {F} M \rightarrow \mathcal {F} N \rightarrow \mathcal {F} P \rightarrow \mathcal {F} ^ {1} M \rightarrow \mathcal {F} ^ {1} N \rightarrow \mathcal {F} ^ {1} P
$$

（利用蛇形图）。

**(h)** 设 $\mathcal{F}'$ 是由左理想 $l'$ （ $\mathbf{A}_{\mathcal{F}}$ 中满足 $(\mathbf{A}_{\mathcal{F}})_s / l'$ 是 $\mathcal{F}$ -可忽略 A-模的）组成的集合：证明 $\mathcal{F}'$ 是 $\mathbf{A}_{\mathcal{F}}$ 的包含 $j_{\mathbf{A}}(\mathfrak{m})$ （其中 $\mathfrak{m} \in \mathcal{F}$ ）的左理想组成的集合（注意，利用 (d) 的正合列，有 $\mathfrak{m}_{\mathcal{F}} = \mathbf{A}_{\mathcal{F}}$ （对所有 $\mathfrak{m} \in \mathcal{F}$ ）；因而 $A_{\mathcal{F}}/j_{A}(m)$ 是 F-可忽略的）。对每个 $A_{F}$ -模 $M'$ ，有 $FM' = F'M'$ （ $M'$ 借助 $j_{A}$ 被看作 A-模），$F'$ 是拓扑化的且幂等的，并且 $M'_{F'}$ 典范地等同于 $M'_{F}$ 。

## 解答

以下记 $t(M)=\mathcal F M$、$H(M)=M_{(\mathcal F)}$、$Q=A_{\mathcal F}$。按练习 18，幂等性恰说明 $\mathcal F$-可忽略模对扩张封闭。因此 $t(M/t(M))=0$：商中可忽略子模的原像也是可忽略的，已包含于 $t(M)$。

**(a)** 对所给 $u$，$\mathfrak n/u^{-1}(\mathfrak m)$ 嵌入 $A/\mathfrak m$，故可忽略。题给短正合列的两端可忽略，故 $A/u^{-1}(\mathfrak m)$ 可忽略，即 $u^{-1}(\mathfrak m)\in\mathcal F$。这样每次复合都定义于足够小的开左理想上。若替换代表，只需缩到定义域和相应逆像的有限交上；因此结果不改变。对 $u_1+u_2$ 作复合时，在两个逆像的交上可用线性性拆开；对 $v_1+v_2$ 亦然，得双线性及其与限制的相容性。三重复合在共同定义的左理想上满足结合律，恒等映射代表单位。因乘法定义为 $u\cdot v=v\circ u$，来自 $a\in A$ 的代表是右乘 $a$，故乘法顺序与 $A$ 一致。由同样的结合律得到 $H(M)$ 的左 $H(A_s)$-模结构。把 $m\in M$ 代表成 $a\mapsto am$，可见 $i:M\to H(M)$ 为 $A$-线性。

**(b)** $i(m)=0$ 当且仅当 $a\mapsto am$ 在某个 $\mathcal F$-理想上为零，得到 $\ker i=t(M)$。若 $x=[f]$，$f:\mathfrak m\to M$，则对每个 $a\in\mathfrak m$，
$$
a x=[b\mapsto f(ba)]=i(f(a)).
$$
因此 $\mathfrak m$ 湮灭 $x$ 模 $i(M)$ 的类，这就给出余核可忽略。

**(c)** 将 (b) 应用于 $L=M/t(M)$，得题给 $j_M$ 的核和余核。目标 $M_{\mathcal F}$ 没有非零可忽略元素：若 $x=[f]$，$f:\mathfrak m\to L$，被某个 $\mathfrak n\in\mathcal F$ 湮灭，则对 $a\in\mathfrak m\cap\mathfrak n$ 有 $i(f(a))=0$，而 $i:L\to H(L)$ 单射，故 $[f]=0$。

证明稍强的延拓性质。设 $X=M_{\mathcal F}$，任取 $f:\mathfrak n\to X$（$\mathfrak n\in\mathcal F$），则存在唯一 $x\in X$ 使 $f(a)=a x$ 对 $\mathfrak n$ 成立。事实上令 $\mathfrak n_0=f^{-1}(i(L))$，因 $X/i(L)$ 可忽略，$\mathfrak n/\mathfrak n_0$ 可忽略；再由幂等性有 $\mathfrak n_0\in\mathcal F$。把 $f|_{\mathfrak n_0}$ 看作到 $L$ 的映射，其类 $x$ 在 $\mathfrak n_0$ 上满足等式。对 $a\in\mathfrak n$，$(\mathfrak n_0:a)\in\mathcal F$ 湮灭 $f(a)-a x$，故差为零。唯一性也由 $X$ 无非零可忽略元素得到。

现在只要 $h:P\to P'$ 的核和余核均可忽略，任意 $P\to X$ 都唯一延过 $h$。它消去 $\ker h$，故可先把 $P$ 等同于其像。对每个 $y\in P'$，在开左理想 $\mathfrak m_y=\{a:ay\in P\}$ 上指定 $a\mapsto f(ay)$，按上段取唯一的对应值 $v(y)\in X$。对加法在相关理想之交上验证，对数乘 $b$ 在 $(\mathfrak m_y:b)$ 上验证，即见 $v$ 为 $A$-线性。取 $f=j_Mu$ 即得题给方图；此构造与题中复合取类的构造相同。

**(d)** 对 $h=j_M$ 用 (c) 的延拓性质，得到自然且唯一的 $u_{\mathcal F}$。若 $0\to M\to N\to P$ 正合，则 $M/t(M)$ 嵌入 $N/t(N)$。令 $E=\ker(N/t(N)\to P/t(P))$。$E/(M/t(M))$ 嵌入 $t(P)$，故可忽略。这两个模 $E,M/t(M)$ 无可忽略子模，它们的包含在经过 $H$ 后为同构：两个 $j$ 和该包含均具有可忽略核及余核，由 (c) 的唯一延拓性构造两个互逆箭头。再用练习 17(c) 的左正合性于 $0\to E\to N/t(N)\to P/t(P)$，即得题列正合。

(c) 也说明 $j_X:X\to X_{\mathcal F}$ 为同构，其中 $X=M_{\mathcal F}$：恒等 $X\to X$ 对 $j_X$ 唯一延拓得到逆映射，再用唯一性检验另一边。自然性和 (c) 的唯一性给 $j_X=(j_M)_{\mathcal F}$。若 $N'\subseteq X$，设 $N=j_M^{-1}(N')$，则 $N\to N'$ 的核可忽略，而余核嵌入 $X/j_M(M)$，也可忽略。因此 $N_{\mathcal F}\simeq N'_{\mathcal F}$，且在 $X$ 中为自然的同一子模。

**(e)** 标准乘法与作用如下构造。对 $x\in M_{\mathcal F}$，把 $A\to M_{\mathcal F}$、$a\mapsto ax$ 沿 $j_A$ 唯一延拓为 $A$-线性映射 $\lambda_x:Q\to M_{\mathcal F}$。定义 $q x=\lambda_x(q)$。线性性、单位律由唯一性得出。当 $M=A$ 时这给 $Q$ 的乘法；对 $q'\in Q$，右乘 $q'$ 是 $A$-线性的。$\lambda_x$ 与右乘 $q'$ 复合，在 $j_A(A)$ 上的值为 $a(q'x)$，所以等于 $\lambda_{q'x}$。因此 $(q q')x=q(q'x)$，同时给出环及模的结合律。若 $u$ 为 $A$-线性，则 $u_{\mathcal F}$ 与上述延拓相容，故为 $Q$-线性。

这种作用由上述 $A$-线性延拓要求唯一确定。题面若只要求 $\mathbb Z$-双线性与方图交换，唯一性不成立：取 $A=M=\mathbb Q[X]$，$\mathcal F$ 由 $(X^n)$ 生成，则 $Q=M_{\mathcal F}=\mathbb Q[X,X^{-1}]$。将标准乘法加上 $q,x$ 两者的 $X^{-1}$ 系数之积所成的常数，仍为 $\mathbb Z$-双线性且满足该方图，却改变了 $(X^{-1},X^{-1})$ 的值。

对同态集，若 $j_N$ 为同构，由 (c) 的唯一延拓可将任意 $M\to N$ 与 $M_{\mathcal F}\to N_{\mathcal F}$ 一一对应，后一映射由构造为 $Q$-线性。反之取 $M=A$，两 Hom 集分别通过在单位求值识别为 $N,N_{\mathcal F}$，题给映射即对应 $j_N$，所以若对所有 $M$ 双射，则 $j_N$ 双射。

**(f)** $t(A)=t(M)=0$，因为相应变元的幂是非零因子：$A$ 用 $X$，$M=K[\bar Y]$ 用 $\bar Y$。在整环 $A$ 中，一个非零理想到 $A$ 的线性映射是乘以分式域中的某个 $r$（由 $b f(a)=a f(b)$ 得到）；若定义域是 $\mathfrak m^n$，则 $rX^n,rY^n\in A$。$X,Y$ 在唯一分解环中互素，故 $r\in A$，所以 $Q=A$。对 $f:\mathfrak m^n\to M$，凡含 $X$ 的 $n$ 次生成单项式 $u$，有 $\bar Y^n f(u)=f(Y^n u)=u f(Y^n)=0$，故 $f(u)=0$。任意 $f(Y^n)\in M$ 都可实现（通过 $\mathfrak m^n\to(\bar Y^n)\subset M$），对应分式 $f(Y^n)/\bar Y^n$，并与限制相容。取直极限给 $M_{\mathcal F}=K[\bar Y,\bar Y^{-1}]$。$u_{\mathcal F}$ 仍把 $A$ 的元素送到其多项式模 $X$ 的像，所以 $\bar Y^{-1}$ 不在像内。

**(g)** 将 $0\to M\to N\to P\to0$ 置于由 $j_M,j_N,j_P$ 到 $0\to M_{\mathcal F}\to N_{\mathcal F}\to P_{\mathcal F}$ 的交换图中。下行在前两处正合；蛇形引理给出从三核经连接映射到三个余核、在所有所示中间项正合的列。按 (c) 辨认这些核和余核即得题式。

**(h)** 若 $Q/\mathfrak l'$ 可忽略，则 $1+\mathfrak l'$ 的 $A$-零化子即 $j_A^{-1}(\mathfrak l')$ 属于 $\mathcal F$。反之，若 $\mathfrak l'$ 含 $j_A(\mathfrak m)$，其中 $\mathfrak m\in\mathcal F$，由 (c) 知 $Q/j_A(A)$ 可忽略，而 $j_A(A)/j_A(\mathfrak m)$ 是 $A/\mathfrak m$ 的商也可忽略。扩张封闭性给 $Q/j_A(\mathfrak m)$ 可忽略，继而 $Q/\mathfrak l'$ 也可忽略。对任意 $Q$-模元素，用这个判准对其 $Q$-零化子应用，即得 $t_{\mathcal F}(M')=t_{\mathcal F'}(M')$。由于对应的可忽略模类在 $Q$-模中对子模、商、有限直和及扩张封闭，按练习 18(a) 的循环模论证，$\mathcal F'$ 拓扑化且幂等。

最后，$j_{M'}:M'\to M'_{\mathcal F}$ 对原有的 $Q$-作用也线性。对 $q\in Q$，选 $\mathfrak m\in\mathcal F$ 使 $\mathfrak m q\subset j_A(A)$，则范围内 $j_{M'}(q x)-qj_{M'}(x)$ 被 $\mathfrak m$ 湮灭，故为零。相同论证也适用于任意从 $Q$-模到无可忽略元素的 $Q$-模的 $A$-线性映射。因此 (c) 的延拓性质在 $Q$-模及 $\mathcal F'$ 下仍成立，且 $j_{M'}$ 的核、余核由刚证的可忽略性判准也相同。由这种泛性质的唯一性，$M'_{\mathcal F'}$ 典范同构于 $M'_{\mathcal F}$。

---
