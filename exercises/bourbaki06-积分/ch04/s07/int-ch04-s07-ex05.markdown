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

---
