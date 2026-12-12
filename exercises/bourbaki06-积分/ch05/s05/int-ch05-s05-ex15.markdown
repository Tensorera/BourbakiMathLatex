## 题面

设 H 为空间 $\mathcal{L}^1 (\mathrm{T},\mu)$ 的一个有界子集，$\widetilde{\mathrm{H}}$ 为它在 Banach 空间 $\mathrm{L}^1 (\mathrm{T},\mu)$ 中的典范像。证明下列条件等价：

$\alpha)$ 下列两个条件成立：

$\alpha_{1})$ 对每个 $\varepsilon > 0$，存在紧集 $L \subset T$，使 $\int_{T - L} |f| d\mu \leqslant \varepsilon$ 对一切 $f \in H$ 成立；

$\alpha_{2})$ 对每个 $\varepsilon > 0$，存在 $\eta > 0$，使对 T 的每个满足 $\mu^{*}(\mathrm{U}) \leqslant \eta$ 的开集 U，有 $\int_{\mathrm{U}} |f| d\mu \leqslant \varepsilon$，对一切 $f \in \mathrm{H}$。

$\beta)$ 条件 $\alpha_{1}$ ) 与下列条件 $\beta_{2}$ ) 都成立：

$\beta_{2})$ 对每个紧集 $\mathbf{K} \subset \mathbf{T}$ 及每个 $\varepsilon > 0$，存在开邻域 $\mathbf{U}$（含 $\mathbf{K}$），使 $\int_{\mathbf{U} - \mathbf{K}} |f| d\mu \leqslant \varepsilon$ 对一切 $f \in \mathbf{H}$ 成立。

$\gamma)$ 对每个函数序列 $(g_n)$（属于 $\mathcal{L}^{\infty}$，一致有界且依测度收敛于一个函数 $g$），有 $\lim_{n\to \infty}\int fg_n d\mu = \int fg d\mu$，对 $f$ 跑遍 H 一致地成立。

$\delta)$ 对每个由 T 上连续且在无穷远点趋于 0 的函数组成的一致有界序列 $(h_n)$，若 $\lim_{n\to \infty}h_n(t) = 0$ 对每个 $t\in \mathbb{T}$ 成立，则 $\lim_{n\to \infty}\int fh_n d\mu = 0$ 对 $f$ 跑遍 H 一致地成立。

$\zeta)$ 对 T 的两两不相交开集的每个无穷序列 $(\mathbf{U}_n)$，有 $\lim_{n\to \infty}\int_{\mathbf{U}_n}f d\mu = 0$，对 $f$ 跑遍 H 一致地成立。

（为证 $\zeta$ ) 蕴含 $\beta$ ) 且 $\beta$ ) 蕴含 $\alpha$ )，按习题 13 $b$ ) 的方式使用“滑峰法”。然后证明 $\alpha$ ) 蕴含 $\gamma$ )，$\gamma$ 蕴含 $\delta$ )，以及 $\delta$ ) 蕴含 $\zeta$。）

若再假设：对每个 $t \in \mathbf{T}$（满足 $\mu(\{t\}) \neq 0$），$f(t)$ 所成的集在 $\mathbf{R}$ 中有界（当 $f$ 跑遍 $\mathbf{H}$），试证上述条件与下列条件等价：

$\theta)$ H 是 $\mathbf{L}^1$ 关于弱化拓扑 $\sigma (\mathbf{L}^{1},\mathbf{L}^{\infty})$ 的一个相对紧子集

（为证 $\theta$ ) 蕴含 $\beta$ )，用反证法，并利用 Šmulian 定理（TVS, IV, §5, No. 3, 定理 2）与“滑峰法”。为证 $\alpha$ ) 蕴含 $\theta$ )，先证 H 在 $\mathcal{L}^1$ 中有界，然后应用 Eberlein 定理（TVS, IV, §5, No. 3, 定理 1），并利用习题 14。）

## 解答

以下写 \(\nu_f=|f|\cdot\mu\)，并设 \(M=\sup_{f\in H}\int|f|\,d\mu<\infty\)。凡对开集的小测度估计，由外正则性都能在先把阈值缩小后延及任意同样小外测度的集合。

**\(\zeta\Rightarrow\beta\)。** 若 \(\alpha_1\) 失败，存在 \(\epsilon>0\) 使每个紧集外都有某个 \(f\in H\) 的变差大于 \(\epsilon\)。每一步在前面选取的相对紧开集闭包之外，取这样一个 \(f_n\) 及一个紧集，位于 \(f_n\) 的正部或负部，且其积分绝对值至少为 \(\epsilon/3\)。再由 \(\nu_{f_n}\) 外正则取稍大的相对紧开集 \(U_n\)，使新增部分的变差小，且 \(|\int_{U_n}f_n|\ge\epsilon/4\)。这些 \(U_n\) 两两不交，违反 \(\zeta\)。故 \(\alpha_1\) 成立。

若 \(\beta_2\) 在某紧 \(K\) 失败，每当已取了有限个闭包不交 \(K\) 的 \(U_i\)，就在 \(K\) 的一个避开所有这些闭包的开邻域 \(V\) 内取 \(f_n\) 使 \(\nu_{f_n}(V\setminus K)>\epsilon\)。同样在 \(V\setminus K\) 构造一个新的 \(U_n\) 使 \(|\int_{U_n}f_n|\ge\epsilon/4\)，再次违反 \(\zeta\)。故 \(\beta_2\) 成立。

**\(\beta\Rightarrow\alpha\)。** 若 \(\alpha_2\) 失败，取开集 \(O_n\) 与 \(f_n\in H\)，使 \(\mu(O_n)\le 2^{-n}\) 且 \(\nu_{f_n}(O_n)\) 有固定正下界。用 \(\alpha_1\) 取一个紧集 \(L\)，使限制到 \(L\) 后下界仍为某个 \(\epsilon>0\)。记 \(\eta_n=1_L\cdot\nu_{f_n}\)。这族在紧 \(L\) 上总质量有界，故沿子网淡收敛到有限正测度 \(\eta\)，由 Banach–Alaoglu 应用于 \(C(L)'\)。

对任意紧 \(K\subset L\)，淡收敛给出 \(\limsup\eta_n(K)\le\eta(K)\)，通过从上逼近紧集的示性函数得到。反向给定误差 \(a>0\)，由 \(\beta_2\) 取开 \(U\supset K\) 使 \(\eta_n((U\cap L)\setminus K)\le a\)。对开集有 \(\eta(U\cap L)\le\liminf\eta_n(U\cap L)\)，故 \(\eta(K)\le\liminf\eta_n(K)+a\)。让 \(a\to0\)，得在每个紧集上的收敛。于是 \(\eta\) 对 \(\mu|_L\) 绝对连续，因为 \(\mu\)-零测紧集上的各质量均为零。总质量收敛，加上紧集上的收敛，给出 \(L\) 的每个相对开集上的收敛（取闭补集）。固定 \(m\)，相对开集 \(L\cap\bigcup_{n\ge m}O_n\) 包含所有子网的最终峰，故其 \(\eta\)-质量至少为 \(\epsilon\)。但这些开集的 \(\mu\)-质量趋于零，违反 \(\eta\) 的绝对连续性。故 \(\alpha_2\) 成立。

**\(\alpha\Rightarrow\gamma\)。** 设 \(|g_n|,|g|\le C\) 局部几乎处处，可由一致有界和依测度收敛保证极限同样有界。先用 \(\alpha_1\) 使紧 \(L\) 外的积分误差一致小。对任意 \(\delta>0\)，在 \(L\) 上，\(\{|g_n-g|>\delta\}\) 的测度趋零，故由 \(\alpha_2\) 其积分误差一致小，余处误差至多 \(\delta M\)。依次取小尾界、小 \(\delta\) 与大 \(n\)，得到所需一致收敛。这里依测度收敛只需在紧集上。

**\(\gamma\Rightarrow\delta\Rightarrow\zeta\)。** 一致有界且逐点趋零的连续函数在每个紧集上依测度趋零，故 \(\gamma\) 立即给出 \(\delta\)。若 \(\zeta\) 失败，可取两两不交开集 \(U_n\) 的一个子列和相应 \(f_n\in H\)，使 \(|\int_{U_n}f_n|\) 有固定正下界。用有限测度 \(\nu_{f_n}\) 的正则性，取 \(0\le h_n\le1\) 连续紧支撑于 \(U_n\)，使 \(\int f_n h_n\) 逼近 \(\int_{U_n}f_n\) 到其下界的一半以内。由于支撑两两不交，\(h_n\) 逐点趋零，违反 \(\delta\)。

**关于 \(\theta\)。** 若 \(H\) 相对弱紧，任何从中选取的序列都有弱收敛子列，按 Eberlein–Šmulian 定理。若对某个两两不交的可测集列 \(U_n\) 存在 \(f_n\) 使 \(\nu_{f_n}(U_n)\ge\epsilon\)，令 \(s_n=\operatorname{sgn}(f_n)\) 于 \(U_n\)，用有界线性映射
\[
 L^1\longrightarrow\ell^1,\qquad
 f\longmapsto\bigl(\int_{U_n} f s_n\,d\mu\bigr)_n .
\]
弱收敛子列在 \(\ell^1\) 的像弱收敛，并由 Schur 性质范数收敛，因此它在自身不断增大的第 \(n\) 坐标的值必趋零，与选取矛盾。故有 \(\zeta\)，从而得前述等价条件。原子上的附加有界在本题的 \(L^1\) 有界性下已自动成立，因为 \(\mu(\{t\})|f(t)|\le M\)。

反之设 \(\alpha\)。把 \(H\) 嵌入 \(L^1\) 的双对偶 \((L^\infty)'\)，取它的弱星闭包，因有界而弱星紧。任一点 \(\Theta\) 继承小外测度集上 \(|\Theta(h)|\) 的一致控制（\(|h|\le1_A\)，来自 \(\alpha_2\)），以及紧集外任意 \(|h|\le1_{T\setminus K}\) 时的尾控制（来自 \(\alpha_1\)）。在任意紧 \(K\) 上，\(\Theta(1_A)\) 对 \(A\subset K\) 可测定义有限可加符号测度，变差由 \(\|\Theta\|\) 控制。小集控制使它对递减至空的序列连续，因 \(\mu(K)<\infty\)，故可数可加并且以 \(\mu|_K\) 为基。取 Radon–Nikodym 密度得在 \(K\) 上代表 \(\Theta\)，对所有有界函数可用简单函数一致逼近。选择递增紧集列 \(K_m\) 使尾界趋零，各密度在重叠处相容，拼成 \(\bigcup_mK_m\) 上的 \(g\)，其他处置零。由于各限制变差不超过 \(\|\Theta\|\)，\(g\in L^1\)。由尾控制有 \(\Theta(h)=\int hg\,d\mu\) 对所有 \(h\in L^\infty\) 成立。于是弱星闭包整个落在原 \(L^1\) 中，在它上面的弱星拓扑恰是所需弱拓扑，从而 \(H\) 相对弱紧。

---
