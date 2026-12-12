## 题面

¶ 设 X、Y 是两个拓扑空间。对 X 的每个子集 A 与 Y 的每个子集 B，设 $T(A, B)$ 表示 $u \in \mathcal{C}(X; Y)$ (满足 $u(A) \subset B$ )全体所成之集。

设 $\mathfrak{U} = (\mathbf{U}_{\alpha})$ 是 $\mathbf{X}$ 的一个开覆盖。设 $\mathfrak{G}_{\mathfrak{U}}$ 表示 $\mathcal{C}(\mathbf{X};\mathbf{Y})$ 上由诸集 $T(\mathbf{F},\mathbf{V})$ 生成的拓扑，其中 $\mathbf{V}$ 跑遍 $\mathbf{Y}$ 的所有开集所成之集，而 $\mathbf{F}$ 跑遍 $\mathbf{X}$ 的含于至少一个 $\mathbf{U}_{\alpha}$ 中的闭子集全体所成之集。

a) 证明 $\mathfrak{G}_{\mathfrak{U}}$ 细于紧开拓扑（利用第 IX 章，§ 4，第 3 号，定理 3）。若 $\mathbf{X}$ 是正则的，则映射 $(u, x) \to u(x)$ (从 $\mathcal{C}(\mathbf{X}; \mathbf{Y}) \times \mathbf{X}$ 到 $\mathbf{Y}$ 中)当 $\mathcal{C}(\mathbf{X}, \mathbf{Y})$ 赋有拓扑 $\mathfrak{G}_{\mathfrak{U}}$ 时是连续的。

b) 设 $\mathfrak{C}$ 是 $\mathcal{C}(\mathbf{X};\mathbf{Y})$ 上的一个拓扑，映射 $(u,x)\to u(x)$ (从 $\mathcal{C}(\mathbf{X};\mathbf{Y})\times \mathbf{X}$ 到 $\mathbf{Y}$ 中)关于它是连续的。设 $u_0$ 是 $\mathbf{X}$ 到 $\mathbf{Y}$ 中的一个连续映射，$x_0$ 是 $\mathbf{X}$ 的一个点，$\mathbf{V}$ 是 $\mathbf{Y}$ 中包含 $u_0(x_0)$ 的一个开集。证明存在一个开邻域 $\mathbf{U}$ ( $x_0$ 在 $\mathbf{X}$ 中的开邻域)，使得 $\pmb{T}(\mathrm{U},\mathrm{V})$ 是 $u_0$ 关于 $\mathfrak{C}$ 的一个邻域。

c) 假设 X 是完全正则的。证明若在诸拓扑 $\mathcal{C}$ ( $\mathcal{C}(\mathbf{X};\mathbf{R})$ 上使 $(u,x)\to u(x)$ 连续的拓扑)中，存在一个细于所有其他拓扑的拓扑 $\mathcal{C}_0$ ，则 $\mathcal{C}_0$ 必是紧开拓扑。[设 $T(\mathrm{U},\mathrm{V})$ 是 $\mathcal{C}(\mathbf{X};\mathbf{R})$ 中关于 $\mathcal{C}_0$ 的 0 的一个邻域。设 $(\mathrm{W}_{\alpha})$ 是 $\overline{\mathbf{U}}$ 的任一开覆盖；设 $\mathfrak{B}$ 是由诸集 $\mathrm{W}_{\alpha}$ 与 $\mathbb{C}\overline{\mathbf{U}}$ 组成的 X 的覆盖。利用 a) 并用反证法，证明有限多个 $\mathrm{W}_{\alpha}$ 覆盖 $\overline{\mathbf{U}}$ 。]

d) 证明若 X 是完全正则的但不是局部紧的，则映射 $(u, x) \to u(x)$ (从 $\mathcal{C}_{c}(\mathbf{X}; \mathbf{R}) \times \mathbf{X}$ 到 R 中)并非在每一点处连续。[考察一个没有紧邻域的点 $x_{0}$ 并利用 b) 用反证法论证。]

## 解答

**(a)** 对豪斯多夫 \(X\)，给定紧集 \(K\)，其有限子覆盖可在紧豪斯多夫空间 \(K\) 内缩为有限个闭集 \(F_i\)，仍覆盖 \(K\) 且各 \(F_i\subset U_{\alpha_i}\)。这些 \(F_i\) 在 \(X\) 中也闭，故对目标开集 \(V\)，\(T(K,V)=\bigcap_iT(F_i,V)\) 开。这证明比紧开拓扑细。若 \(X\) 正则，对 \((u_0,x_0)\) 与含 \(u_0(x_0)\) 的开集 \(V\)，由正则性取闭邻域 \(F\) 满足 \(F\subset u_0^{-1}(V)\cap U_\alpha\)，其中 \(x_0\in U_\alpha\)。则 \(T(F,V)\times\operatorname{int}F\) 是所需评价邻域。

若任意非豪斯多夫 \(X\) 也允许，第一句一般失败。令 \(X=Y=\{0,1\}\) 取开集 \(\varnothing,\{1\},X\)，覆盖只取 \(X\)。对恒等映射 \(u\)，任何包含 \(u\) 的 \(\mathfrak G_\mathfrak U\) 子基本邻域也包含恒零映射，因为在非空闭集上的约束必允许值 \(0\)。但紧开集 \(T(\{1\},\{1\})\) 包含恒等而不含恒零。

**(b)** 评价连续给出 \(u_0\) 的一个 \(\mathfrak C\)-邻域 \(N\) 和 \(x_0\) 的开邻域 \(U\)，使所有 \((u,x)\in N\times U\) 的像属于 \(V\)。于是 \(N\subset T(U,V)\)，即所求。

**(c)** 若存在最粗的 \(\mathfrak C_0\)，对任意 \(x_0\) 取 (b) 给出的 \(U\ni x_0\)，使 \(T(U,(-1,1))\) 是零函数的邻域。对 \(\overline U\) 的任意开覆盖 \((W_\alpha)\)，把它们取为 \(X\) 的开集，并添上 \(X\setminus\overline U\)，得 \(X\) 的覆盖 \(\mathfrak B\)。由 (a) 的评价论证，\(\mathfrak G_{\mathfrak B}\) 是一个允许拓扑，故也把 \(T(U,(-1,1))\) 视作零邻域。于是其中包含一个零函数的基本邻域，由有限个 \(T(F_i,V_i)\) 相交得出，且每个闭 \(F_i\) 落在某个 \(W_\alpha\) 或 \(X\setminus\overline U\) 中。若这有限个 \(W_\alpha\) 没覆盖 \(\overline U\)，可在 \(\overline U\) 选不属闭集 \(\bigcup_iF_i\) 的点，再由稠密性在 \(U\) 中选这样的点 \(z\)。完全正则性给出一个在 \(\bigcup_iF_i\) 上为零、在 \(z\) 为 \(2\) 的连续函数，属于基本邻域却不属于 \(T(U,(-1,1))\)，矛盾。所以 \(\overline U\) 紧，\(X\) 局部紧。

局部紧时紧开拓扑使评价连续，故 \(\mathfrak C_0\) 不比它细。反向对任意使评价连续的拓扑，对于紧 \(K\) 与开 \(V\)，评价在 \(\{u_0\}\times K\) 附近连续和 \(K\) 紧给出 \(u_0\) 的一个邻域完全落在 \(T(K,V)\)，所以它必比紧开拓扑细。故二者相等。

**(d)** 若在 \((0,x_0)\) 连续，(b) 使 \(T(U,(-1,1))\) 包含一个紧开基本零邻域，其涉及紧集的有限并记为 \(K\)。若 \(U\) 未包含在 \(K\) 中，完全正则性取一个在 \(K\) 为零、在 \(U\setminus K\) 的某点为 \(2\) 的函数，矛盾。于是 \(K\) 是 \(x_0\) 的紧邻域。对没有紧邻域的 \(x_0\)，评价不连续。

---
