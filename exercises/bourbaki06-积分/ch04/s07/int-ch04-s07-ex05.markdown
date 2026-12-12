## 题面

采用习题 4 e) 的记号，设 $\mathcal{A}'$ 表示赋范空间 $\mathcal{A}$ 的对偶，并赋以由 $\mathcal{A}$ 的序结构导出的序结构（第二章，§2）。另一方面，用 C 表示由 $X \times \{1\}$ 在空间 $E \times R$ 中生成的以 0 为顶点的凸锥。

**a)** 试证下列性质等价：

**(i)** 每个点 $x \in X$ 都是唯一的、质量为 1 的极大测度 $\beta_x$ 在 $X$ 上的重心。

**(ii)** 由 C 生成的向量空间 F，对于以 C 为其 $\geqslant0$ 元素所成之集的序结构而言是一个格（换言之，X 是一个单形（TVS, II, §2 习题 41））。

**(iii)** 对每个函数 $f \in \mathcal{P}$ ，$S(f)$ 既是凹的又是凸的。

**(iv)** 若 $\mu$ 与 $\nu$ 是两个极大测度，且 $\mu(h) = \nu(h)$ 对一切 $h \in \mathcal{A}$ 成立，则 $\mu = \nu$ 。

**(v)** 向量空间 $\mathcal{A}'$ 是一个 Riesz 空间。

**(vi)** 若 $f$ 与 $g$ 是 $\mathcal{P}$ 中两个函数，则 $S(f + g) = S(f) + S(g)$ 。

（首先证明 (i) 蕴含下述性质：

**(vii)** 映射 $x \mapsto \beta_{x}$ 只以一种方式延拓为 F 到 $\mathcal{M}(X)$ 中由极大测度生成的子空间上的双射线性映射，且此映射把 C 变换为极大测度所成的锥。

然后利用习题 2 e) 由 (vii) 推出 (ii)。为从 (ii) 推出 (iii)，利用 Riesz 空间 F 中的分解引理及习题 4 f)。为从 (iii) 推出 (iv)，利用下述事实：若 $g \in \mathcal{C}(X; \mathbf{R})$ 既凹又凸，则 $h \in A$ 中使 $h(x) > g(x)$ 对一切 $x \in X$ 成立者所成之集是一个递减有向集（TVS, II, §5 命题 6），且以 g 为其下包络；然后应用习题 4 e)。为从 (iv) 推出 (v)，注意借助习题 4 e)，$A'$ 可等同于 $\mathcal{M}(X)$ 中由极大测度生成的子空间。为从 (v) 推出 (vi)，应用 Riesz 空间 $A'$ 中的分解引理及习题 4 f)。最后，为从 (vi) 推出 (i)，考虑映射 $f \mapsto S(f)(x)$ ，其中 $f \in P$ ，$x \in X$ ，并利用习题 4 e)。

**b)** 当 a) 的条件满足时，试证：对每个函数 $f \in \mathcal{C}(X; \mathbf{R})$ ，映射 $x \mapsto \beta_x(f)$ 属于 X 上两个上半连续函数之差所成的有界函数集在 X 上一致收敛拓扑下的闭包（利用 P 在 $\mathcal{C}(X; \mathbf{R})$ 中完全这一事实）；因而该映射对 X 上每个测度可测。*对 X 上每个正测度 $\mu$ ，唯一使 $\nu \succ \mu$ 的极大测度由 $\nu = \int \beta_x d\mu(x)$ 给出（参看第五章）。*

**c)** 当 $a$ ) 的条件满足且 X 此外还是可度量化时，试证：对每个 $x \in X$ ，$\beta_x$ 是唯一的正测度 $\mu$ ，质量为 1、重心为 $x$ ，且使 $\mu(X - L) = 0$ ，其中 $L$ 是极值点所成之集 $\mathrm{Ch}_{\mathcal{A}}(X)$ （按定理 1 的方式论证）。

**d)** 当 a) 的条件满足时，试证下列性质等价：

$\alpha)$ 集 $\mathrm{L} = \mathrm{Ch}_{\mathcal{A}}(\mathrm{X})$ 是闭的，换言之 $\check{\mathrm{S}}_{\mathcal{A}}(\mathrm{X}) = \mathrm{Ch}_{\mathcal{A}}(\mathrm{X})$ 。

$\beta)$ 对每个函数 $f \in \mathcal{P}$ ，$\mathrm{S}(f)$ 在 $\overline{\mathrm{L}}$ 上的限制连续。

$\gamma)$ 对每个函数 $f \in \mathcal{P}$ ，函数 $S(f)$ 在 $X$ 上连续。

$\delta)$ 映射 $x \mapsto \beta_x$ （X 到 $\mathcal{M}_+(X)$ 中，赋以淡拓扑）连续。

（为证 $\alpha$ ) 蕴含 $\beta$ ) ，注意在 L 中 $\beta_x = \varepsilon_x$ 。为证 $\beta$ 蕴含 $\gamma$ ) ，利用 S(f) 是 $\mathcal{A}$ 中函数的递减有向集的下包络这一事实（TVS, II, §5 命题 6）、Dini 定理以及习题 3 $d$ ) 应用于 $\mathcal{A}$ 中的函数。为证 $\gamma$ 蕴含 $\delta$ ，利用习题 4 $e$ )。最后，为证 $\delta$ 蕴含 $\alpha$ ，利用习题 4 $a$ 。）

## 解答

**a)** 记 $r(\mu)$ 为测度在 $\mathcal A$ 上的限制。若 $\mu$ 为质量 $m>0$ 的正测度，它由 $(m b_{\mu/m},m)\in C$ 决定。反过来，每个 $(mx,m)\in C$ 由测度 $m\varepsilon_x$ 给出；不同的点和质量可由连续仿射函数区分。任意 $\mathcal A'$ 中的泛函可由 Hahn–Banach 延拓到 $C(X)$，再由有符号测度表示，故 $F$ 自然与 $\mathcal A'$ 线性同构。若该泛函为正，则其范数等于它在 $1$ 上的值。保范延拓有同一性质，因而仍为正（对 $0\le u\le1$，用 $|L(1-u)|\le L(1)$）。故此同构恰把 $C$ 对应于正泛函锥。特别地 (ii) 与 (v) 等价。

(i) 与 (iv) 等价，因为极大正测度由其质量及重心区分时，恰是其在 $\mathcal A$ 上的值将它区分。零质量的正测度只能为零。若 (i) 成立，极大测度锥由习题 2(e) 的有限最大值封闭版本对加法、缩放封闭；故在 $C$ 上取 $(mx,m)\mapsto m\beta_x$ 是 $r$ 的逆，且加法、齐次性成立，遂唯一线性延拓为 (vii)。极大正测度锥对通常的测度格运算封闭，因而其生成的向量空间为 Riesz 空间：对可写成 $\mu-\nu$ 的元素，其正负部均受 $\mu+\nu$ 控制而极大。由锥同构得 (i) 蕴含 (ii)。

设 (ii) 成立，取 $x=tx_1+(1-t)x_2$，$0<t<1$。对重心为 $x$ 的任意有限离散测度 $\sum_j a_j\varepsilon_{y_j}$，在 $F$ 中有
$$
\sum_j a_j(y_j,1)=t(x_1,1)+(1-t)(x_2,1).
$$
Riesz 分解引理将每个 $a_j(y_j,1)$ 分解为两个正元素，其第一、第二部分之和分别为右方两项。可将这些部分写成 $a_{ji}(y_{ji},1)$。于是 $f$ 凸蕴含 $a_j f(y_j)\le\sum_i a_{ji} f(y_{ji})$，而每组 $(a_{ji},y_{ji})$ 归一化后分别表示 $x_1,x_2$。由习题 4(f) 取上确界，得到
$$
S(f)(x)\le tS(f)(x_1)+(1-t)S(f)(x_2).
$$
$S(f)$ 作为仿射函数的下包络本来就是凹的，故 (iii) 成立。

若 (iii) 成立，$S(f)$ 是有界、上半连续的仿射函数。若两个极大测度的质量及重心相同，则由习题 1(a) 它们在 $S(f)$ 上的积分相同；由习题 2(d) 的正确版本，极大测度在 $S(f)$ 与 $f$ 上的积分相同。因此它们在 $\mathcal P$ 上相等，由稠密性知测度相等，即 (iv)。

若 (i) 成立，在 $x$ 的重心纤维中，每个测度都可向上延至极大测度，且向上的测度有相同重心，所以只能延至 $\beta_x$。由习题 4(e)，对 $f\in\mathcal P$ 即有 $S(f)(x)=\beta_x(f)$，从而得 (vi)。最后若 (vi) 成立，对任意有限族 $f_1,\ldots,f_n\in\mathcal P$，在 $x$ 的紧重心纤维内令 $\lambda$ 最大化 $\sum_i f_i$ 的积分。由 (vi) 可知其同时达到每个 $S(f_i)(x)$，因为各项都不超过该上界且其和等于各上界之和。这些闭最大值集有有限交性质，故有一个 $\lambda$ 对所有 $f\in\mathcal P$ 同时达到最大值。它支配纤维中所有测度，因而是唯一的极大测度。这证完全部等价。

**b)** 对凸连续 $f$，$\beta_x(f)=S(f)(x)$ 为有界上半连续函数。对 $\mathcal P-\mathcal P$ 的元素即是两个这样的函数之差。该线性空间在 $C(X)$ 中稠密，又 $|\beta_x(f)-\beta_x(g)|\le\|f-g\|_\infty$，所以一般 $f$ 的结果由一致逼近而得，特别地为 Borel 函数。公式 $\nu(f)=\int\beta_x(f)\,d\mu(x)$ 给出 $C(X)$ 上的正线性泛函，从而给出一个正测度。它在 $\mathcal A$ 上等于 $\mu$，且由 $\beta_x(f)\ge f(x)$ 对凸 $f$ 成立知 $\nu\succ\mu$。此外，对每个 $f\in\mathcal P$，
$$
\nu(f)=\mu(S(f))=\nu(S(f)).
$$
末式来自 $\nu,\mu$ 质量和重心相同，以及 (iii) 和习题 1(a) 对仿射上半连续函数的积分公式。由习题 2(d) 的有限最大值封闭版本，$\nu$ 极大。a) 的 (iv) 给出唯一性。这也证明了带星号的公式。

**c)** 在给定的相容度量下，非极值点集为紧集
$$
\{(y+z)/2:y,z\in X,\ d(y,z)\ge1/n\}\quad(n\ge1)
$$
之并，因为非平凡线段的每个内点可以选为其两个不同点的中点。这些紧集均为 $G_\delta$，故由习题 4(d)，$\beta_x$ 集中在 $L$。反之若概率测度 $\lambda$ 集中在 $L$，则 $S(f)=f$ 于 $L$（$L$ 上的重心纤维仅一点），故 $\lambda(S(f))=\lambda(f)$ 对凸 $f$ 成立。此测度极大；若它以 $x$ 为重心，由 a) 必为 $\beta_x$。

**d)** 若 $L$ 闭，$S(f)$ 在 $\overline L=L$ 上等于 $f$，故 $\alpha\Rightarrow\beta$。设 $\beta$，则由稠密性 $S(f)|_{\overline L}=f|_{\overline L}$。若 $x_i\to x$ 而 $\lambda$ 是 $\beta_{x_i}$ 的任意淡聚点，习题 4(b) 保证 $\lambda$ 支于闭集 $\overline L$。它以 $x$ 为重心，并且 $\lambda(S(f))=\lambda(f)$ 对凸连续 $f$ 成立，由极大性判据和唯一性得 $\lambda=\beta_x$。由概率测度空间的紧性，这证明 $\beta_{x_i}\to\beta_x$，故 $\beta$ 蕴含 $\delta$，也蕴含 $\gamma$。若 $\gamma$ 成立，$x\mapsto\beta_x(f)$ 对 $f\in\mathcal P$ 连续，再用 $\mathcal P-\mathcal P$ 的一致稠密性即得 $\delta$。若 $\delta$ 成立，$\{x:\beta_x=\varepsilon_x\}$ 是两个连续映射的等值闭集，由习题 4(a) 它恰为 $L$，故得 $\alpha$。

---
