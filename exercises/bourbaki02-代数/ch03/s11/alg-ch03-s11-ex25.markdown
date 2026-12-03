## 题面

设 C 是环 A 上的一个余代数。C 的一个子 A-模 S 称为余理想，如果 $c(\mathbf{S}) \subset \operatorname{Im}(\mathbf{S} \otimes \mathbf{C}) + \operatorname{Im}(\mathbf{C} \otimes \mathbf{S})$ 。若 C 是有余单位的，其余单位为 $\gamma$ ，则余理想 S 称为余零的，如果 $\gamma(x) = 0$ （对 $x \in S$ ）。

(a) 右或左余理想都是余理想。余理想的任意和仍是余理想。

(b) 若 S 是 C 的余理想，则其正交补 $S^{0}$ 是对偶代数 $C^{*}$ 的一个子代数。若 C 是有余单位的且 S 是余零的，则 $S^{0}$ 是含单位元的。

(c) 设 A 是一个域，C 是一个有余单位的余代数。证明若 $E'$ 是 $C^{*}$ 的一个含单位元的子代数（与 $C^{*}$ 有相同的单位元），则 C 中的正交 $E'^{0}$ 是一个余零余理想。

(d) 如果 S 是 C 的一个余理想，证明在 C/S 上存在且仅存在一个余代数结构，使得典范映射 $p: C \rightarrow C/S$ 是一个余代数态射。如果 C 是有余单位的且 S 是余零的，则 C/S 是有余单位的。

(e) 对于每个余代数态射 $f\colon\mathbf{C}\to\mathbf{C}^{\prime},\mathbf{S}=\operatorname{Ker}(f)$ 是 $\mathbf{C}$ 的余理想， $\mathbf{S}^{\prime}=\operatorname{Im}(f)$ 是 $\mathbf{C}^{\prime}$ 的一个子余代数，并且在典范分解

$$
\mathrm{C} \xrightarrow {p} \mathrm{C} / \mathrm{S} \xrightarrow {g} \mathrm{S} ^ {\prime} \xrightarrow {j} \mathrm{C} ^ {\prime}
$$

中 $f, g$ 是一个余代数同构。

(26) 设 C 是交换域 K 上的一个余结合、有余单位的余代数。

(a) 对于 C 的每一个向量子空间 E（它在合成律 $(u, x) \mapsto u \perp x$ 下是一个左 C\*-模），这个 C\*-模的左零化子是一个双边理想 $S'$ （在代数 $C^*$ 中）。证明若 E 在 K 上是有限维的，则 $C^*/S'$ 是有限维的。

(b) 从 (a) 推出，对每个元素 $x \in \mathbb{C}$ ， $\mathbb{C}$ 的由 $x$ 生成的子余代数是有限维的。（注意， $\mathbb{C}^*$ -模 $\mathbb{E}$ （由 $x$ 生成的）是有限维的，并且若 $\mathfrak{S}'$ 是其左零化子，则 $x \in \mathfrak{S}'^0$ ，即 $\mathfrak{S}'$ 在 $\mathbb{C}$ 中的正交。）

(27) 设 B 是交换域 K 上的一个结合含幺代数，并设 $m: B \otimes_{K} B \to B$ 是定义 B 上乘法的 K-线性映射。张量积 $B^{*} \otimes_{K} B^{*}$ （其中 $B^{*}$ 是向量空间 B 的对偶向量空间）典范地等同于 $(\mathbf{B} \otimes_{\mathbf{K}} \mathbf{B})^{*}$ 的一个向量子空间（II，§7，第 7 号，命题 16）。

(a) 证明对于元素 $w \in \mathbf{B}^*$ ，以下条件等价：（1） ${}^t m(w) \in \mathbf{B}^* \otimes \mathbf{B}^*$ ；(2) 元素 $x \lrcorner w$ （其中 $x$ 遍历 $\mathbf{B}$ ）组成的集合是 $\mathbf{B}^*$ 的一个有限维子空间；(3) 元素 $w \lfloor x$ （其中 $x$ 遍历 $\mathbf{B}$ ）组成的集合是 $\mathbf{B}^*$ 的一个有限维子空间；(4) 元素 $x \lrcorner w \lfloor y$ （其中 $x$ 和 $y$ 遍历 $\mathbf{B}$ ）组成的集合包含在 $\mathbf{B}^*$ 的一个有限维子空间中。

(b) 设 $\mathbf{B}' \subset \mathbf{B}^*$ 为 $w \in \mathbf{B}^*$ 中满足

(a) 中的等价条件者的集合。证明 ${}^t m(\mathbf{B}') \subset \mathbf{B}' \otimes_{\mathbb{K}} \mathbf{B}'$ 。（对于 $w \in \mathbf{B}'$ ，记 ${}^t m(w) = \sum_i u_i \otimes v_i$ ，其中例如 $u_i$ 在 $\mathbf{B}^*$ 中线性无关；然后证明 $v_i \in \mathbf{B}'$ （对所有 $i$ ），利用 $\mathbf{B}$ 的结合性并通过反证法论证。）$\mathbf{B}'$ 因此是包含在 $\mathbf{B}^*$ 中的最大余代数，对其而言 ${}^t m$ 是余积。$\mathbf{B}'$ 称为代数 $\mathbf{B}$ 的对偶余代数。当 $\mathbf{B}$ 是有限维的时， $\mathbf{B}' = \mathbf{B}^*$ 。

(c) 证明：如果 $\mathbf{B}$ 是 $\mathbf{K}$ 上无限维的交换域，则 $\mathbf{B}' = \{0\}$ 。（注意，元素 $x \perp w$ （对固定的 $w \in \mathbf{B}^*$ ，$x$ 遍历 $\mathbf{B}$ ）组成的集合的正交补是 $\mathbf{B}$ 的一个理想。）

(d) 设 $\mathbf{B}_1, \mathbf{B}_2$ 是两个 K-代数，且 $f: \mathbf{B}_1 \to \mathbf{B}_2$ 是代数的一个 K-同态。证明 $^t f(\mathbf{B}_2') \subset \mathbf{B}_1'$ ，并且 $^t f$ 限制在 $\mathbf{B}_2'$ 上是从 $\mathbf{B}_2'$ 到 $\mathbf{B}_1'$ 中的余代数同态。

(e) 若 $\mathbf{C}$ 是 $\mathbf{K}$ 上的一个余结合、有余单位的余代数，则典范单射 $\mathbf{C} \to \mathbf{C}^{**}$ （向量空间 $\mathbf{C}$ 到其二对偶中的）把 $\mathbf{C}$ 映到 $(\mathbf{C}^*)'$ ——代数 $\mathbf{C}^*$ （对偶于 $\mathbf{C}$ ）的对偶余代数——的一个子空间上，并且是从 $\mathbf{C}$ 到 $(\mathbf{C}^*)'$ 中的余代数同态。

## 解答

**(25a–b)** 记 $T_S=\operatorname{im}(S\otimes C)+\operatorname{im}(C\otimes S)$，两个像都取在 $C\otimes_A C$ 中。任一单侧余理想的余积落在其中一个像中，故落在 $T_S$ 中。若 $S=\sum_i S_i$，则 $c(S)=\sum_i c(S_i)\subset T_S$，故任意和仍是余理想。对 $u,v\in S^0$，配对 $u\otimes v$ 在 $T_S$ 上为零，因此对于 $x\in S$，
$$
(uv)(x)=(u\otimes v)(c(x))=0.
$$
这表明 $S^0$ 是子代数。若 $S$ 余零，则卷积单位元 $\gamma$ 属于 $S^0$。

**(25c)** 令 $S=E'^0$，$p:C\to V=C/S$ 为商映射。$E'$ 通过 $p$ 视为 $V^*$ 的一个分离 $V$ 中各点的子空间。对任意有限维子空间 $W\subset V$，$E'$ 在 $W$ 上的限制等于 $W^*$，因为这些限制的公共零空间为零。因此 $u\otimes v$（$u,v\in E'$）分离 $V\otimes V$ 中各点，理由是任一个张量的两边因子都可以取在某个有限维子空间内。对 $x\in S$，这些配对在 $(p\otimes p)c(x)$ 上的值是 $(uv)(x)=0$，故 $(p\otimes p)c(x)=0$。下面的核公式给出 $c(x)\in T_S$。又 $\gamma\in E'$，故 $S$ 余零。

**(25d)** 双线性映射 $C\times C\to M$ 在 $S\times C$ 和 $C\times S$ 上都为零，当且仅当它经过 $(C/S)\times(C/S)$。由张量积的泛性质得
$$
(C\otimes C)/T_S \simeq (C/S)\otimes(C/S).
$$
因此 $\ker(p\otimes p)=T_S$。余理想条件保证 $\bar c(px)=(p\otimes p)c(x)$ 良定义，且 $p$ 的满射性给出唯一性。若 $\gamma(S)=0$，令 $\bar\gamma(px)=\gamma(x)$，在 $c$ 的余单位等式上施加 $p$ 就得到 $\bar c$ 的余单位等式。余结合性、余交换性在原余代数具有相应性质时也随商映射下降。

**(25e)** 由 $c'(f(x))=(f\otimes f)c(x)$，像 $S'$ 满足子余代数的像条件。当 $A$ 是域时，包含映射 $j:S'\to C'$ 给出的 $j\otimes j$ 是单射。对 $x\in\ker f$，由 $(j\otimes j)(g\otimes g)(p\otimes p)c(x)=0$ 和模同构 $g$ 可知 $(p\otimes p)c(x)=0$。于是 $S$ 是余理想，且 $c'|_{S'}$ 在 $S'\otimes S'$ 中的唯一提升满足 $c_{S'}g=(g\otimes g)\bar c$，从而 $g$ 为余代数同构。这个证明同样适用于 $j\otimes j$ 单射的情形。

一般交换环上，对核的断言有反例。取 $A=\mathbb Z$，$C=(\mathbb Z/2)x\oplus(\mathbb Z/2)y$，赋予余积 $c(x)=0,\ c(y)=x\otimes x$；取 $C'=(\mathbb Z/4)t$，赋予零余积。令 $f(x)=2t,\ f(y)=0$。因为 $(2t)\otimes(2t)=0$，$f$ 保持余积。其核为 $(\mathbb Z/2)y$，但 $c(y)=x\otimes x$ 在 $C\otimes C$ 的直和分解中有非零的 $x\otimes x$ 分量，故不属于 $T_{\ker f}$。

**(26a)** 记 $u\lrcorner x$ 为题中的左作用。若 $c(x)=\sum_i y_i\otimes z_i$，则 $u\lrcorner x=\sum_i u(z_i)y_i$。余结合律保证这是左作用，故表示 $C^*\to\operatorname{End}_K(E)$ 是代数同态。左零化子 $S'$ 是其核，故为双边理想。表示诱导 $C^*/S'\hookrightarrow\operatorname{End}_K(E)$，所以 $E$ 有限维时 $C^*/S'$ 有限维。

**(26b)** 取 $E=C^*\lrcorner x$。这是包含 $x=\gamma\lrcorner x$ 的子模，并且由上式包含在 $\operatorname{span}\{y_i\}$ 中。令 $S'$ 为其左零化子。若 $u\in S'$，则 $u\lrcorner x=0$，施加 $\gamma$ 得 $u(x)=0$，所以 $x\in S'^0$。由第 24 题，$S'^0$ 是子余代数。又 $S'^0$ 通过求值注入 $(C^*/S')^*$，所以它有限维。由 $x$ 生成的子余代数包含于 $S'^0$，因而有限维。

**(27a)** 记 $L_xw(t)=w(tx)$、$R_yw(t)=w(yt)$，即题中的两种缩并。结合律给出 $L_xR_y=R_yL_x$。转置 $m^{\mathrm t}(w)$ 对应双线性型 $(s,t)\mapsto w(st)$。若它是有限和 $\sum_i u_i\otimes v_i$，则 $L_tw=\sum_i v_i(t)u_i$ 和 $R_sw=\sum_i u_i(s)v_i$ 的空间均有限维。反过来，若 $L_tw$ 的空间有限维，取其基 $u_i$ 并写 $L_tw=\sum_i v_i(t)u_i$，各 $v_i$ 因 $t\mapsto L_tw$ 线性而属于 $B^*$，从而得到 (1)。对 $R_sw$ 写同样的坐标展开也得到 (1)。

在 (4) 中固定 $x=1$ 或 $y=1$ 分别得到 (3) 和 (2)。反之，设 $L_{x_i}w$ 构成左缩并空间的基，令 $V=\{R_yw:y\in B\}$。每个 $L_xR_yw$ 都落在 $\sum_i L_{x_i}V$ 中，因为可以先展开 $L_xw$，再施加 $R_y$ 并交换两种缩并。这个和有限维，故得 (4)。

**(27b)** 由 (1)，$B'$ 是向量子空间。结合律使 $L_xw$ 的所有左缩并仍属于 $w$ 的左缩并空间，右缩并有同样的性质，所以 $B'$ 对两种缩并稳定。设 $m^{\mathrm t}(w)=\sum_{i=1}^r u_i\otimes v_i$，取项数最少的表示。两族 $(u_i)$、$(v_i)$ 分别线性无关，否则可消去至少一项。线性无关保证存在 $s_i\in B$ 使 $u_j(s_i)=\delta_{ij}$，故 $v_i=R_{s_i}w\in B'$。同理有 $u_i=L_{t_i}w\in B'$。因此 $m^{\mathrm t}(B')\subset B'\otimes B'$。

两种迭代余积与三重张量的求值分别为 $w((xy)z)$ 和 $w(x(yz))$，故余积余结合。余单位为 $w\mapsto w(1)$。任何以 $m^{\mathrm t}$ 为余积的子空间都必须由满足 (1) 的元素组成，故 $B'$ 最大。有限维时 $(B\otimes B)^*=B^*\otimes B^*$，所以 $B'=B^*$。

**(27c)** 若 $B$ 是域且 $w\ne0$，则 $x\mapsto L_xw$ 是单射。确实，$x\ne0$ 时乘以 $x$ 是满射，故 $L_xw$ 非零。因此 $B$ 无限维时，这个缩并空间也无限维，由 (a) 得 $B'=\{0\}$。

**(27d)** 若 $m_2^{\mathrm t}(w)=\sum_i u_i\otimes v_i$ 且 $w\in B_2'$，则 $f$ 的乘法相容性给出
$$
m_1^{\mathrm t}(f^{\mathrm t}w)=\sum_i f^{\mathrm t}u_i\otimes f^{\mathrm t}v_i .
$$
先由右侧是有限张量和得到 $f^{\mathrm t}w\in B_1'$。再由 (b) 可取 $u_i,v_i\in B_2'$，此等式于是正是余积的相容性。若 $f(1)=1$，转置也保持余单位。

**(27e)** 记典范求值映射为 $\iota$。若 $c(x)=\sum_i y_i\otimes z_i$，对 $u,v\in C^*$ 有
$$
m^{\mathrm t}(\iota(x))(u,v)=(uv)(x)
=\sum_i u(y_i)v(z_i)
=\left(\sum_i\iota(y_i)\otimes\iota(z_i)\right)(u,v).
$$
所以 $\iota(x)\in(C^*)'$，此式也表明 $\iota$ 保持余积。由于 $C^*$ 的单位元是 $\gamma$，对偶余单位在 $\iota(x)$ 上取值 $\gamma(x)$。最后，$C^*$ 分离 $C$ 中各点，故 $\iota$ 为单射。

---
