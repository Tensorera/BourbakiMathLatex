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

---
