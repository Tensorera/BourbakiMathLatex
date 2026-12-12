## 题面

设 $\mathbf{G}, \mathbf{G}'$ 是两个拓扑群。试证每个连续同态 $f$（$\mathbf{G}$ 到 $\mathbf{G}'$ 上的）在下列两种情形的每一种中都是严格态射：

a) G 局部紧且 $\sigma$ 紧，而 $\mathbf{G}'$ 非贫[证明 G 中存在相对紧的开集 U，使 $f(\overline{\mathbf{U}})$ 的内部非空；由此推出，对 G 的单位元的每个紧邻域 V，$f(\mathbf{V})$ 的内部非空，然后应用第 III 章 § 2 习题 18]。

b) G 完备，G 的拓扑具有可数基，且 $G'$ 非贫。[利用如下事实：对 G 的单位元 e 的每个邻域 U，G 都是形如 $x_{n}U$ 的集的序列之并，证明对 G 的每个开集 A，存在开集 $A'$（在 $G'$ 中），它包含 $f(A)$ 且使 $f(A)$ 在 $A'$ 中稠密。然后考虑 e 在 G 中的对称邻域的基本系 $(\mathbf{U}_{n})$，使 $\overline{U}_{n+1}^{2} \subset U_{n}$，并证明 $f(\mathbf{U}_{p})$ 包含开集 $U_{p+1}'$；为此，取任一点 $a' \in U_{p+1}'$，然后用归纳法构造 G 中点的序列 $(b_{n})$，使 $b_{n} \in U_{p+n}$ 且 $f(b_{1}b_{2}\ldots b_{n})$ 趋于 $a'$；注意，若 $x' \in U_{k}'$，则存在 $y \in \mathbf{U}_k$ 使 $f(y) \in x' \mathrm{U}_{k+1}'$。]关于 $\mathbf{G}$ 具有可数基的假设是本质的，如下例所示：$\mathbf{G}'$ 是带实直线拓扑的群 $\mathbf{R}$，$\mathbf{G}$ 是带离散拓扑的群 $\mathbf{R}$，而 $f: \mathbf{G} \to \mathbf{G}'$ 是恒同映射。

## 解答

本书允许拓扑群非 Hausdorff，因此原陈述若没有分离性补充，两种情形都有反例：在同一可数无限群上，取 $G$ 离散、$G'$ 为不可分拓扑，恒等同态连续且满而不开。$G$ 同时满足两种相应条件；$G'$ 非贫，因为其唯一无处稠密集是空集。下面证明 $G'$ 为 Hausdorff 时的严格态射结论；对满同态，只需证明它开。

**a)** 给定 $G$ 的单位元邻域 $U$，局部紧性给出紧邻域 $V$，使 $VV^{-1}\subset U$。$G$ 为 $\sigma$ 紧，故 Lindelöf；可数个左平移 $x_n V$ 覆盖 $G$。$G'=\bigcup_n f(x_n)f(V)$，各成员闭，因为 $f(V)$ 紧且 $G'$ Hausdorff。由非贫性，$f(V)$ 的内部非空。若 $y$ 是该内部中的一点，则 $\operatorname{int}(f(V))y^{-1}$ 是 $G'$ 的单位元开邻域，包含于 $f(VV^{-1})\subset f(U)$。所以 $f$ 开。

**b)** $G$ 有可数基，故对任一单位元开邻域 $U$，可数个左平移覆盖 $G$。这说明 $\overline{f(U)}$ 有非空内部（否则这些像的闭包将使 $G'$ 贫）。若 $W$ 是单位元开邻域，取 $V$ 使 $VV^{-1}\subset W$，并取 $y\in f(V)\cap\operatorname{int}\overline{f(V)}$。右平移该内部以 $y^{-1}$ 得含单位元的开集并包含于 $\overline{f(W)}$。于是对任一开集 $A$，$f(A)\subset A':=\operatorname{int}\overline{f(A)}$：对 $a\in A$，选单位元邻域 $W$ 使 $aW\subset A$，再平移刚得的邻域。且 $f(A)$ 在 $A'$ 中稠密。

取递减对称开单位元邻域基 $(U_j)$，使 $\overline{U_{j+1}}\ \overline{U_{j+1}}\subset U_j$，令 $U'_j=\operatorname{int}\overline{f(U_j)}$。这些是对称开单位元邻域，且组成 $G'$ 的邻域基：给定开邻域 $O$，先取闭邻域包含于 $O$，再用连续性使 $f(U_j)$ 包含其中。固定 $p$ 与 $a'\in U'_{p+1}$。令 $P_0=e,r_0=a'$，若 $r_{n-1}=f(P_{n-1})^{-1}a'\in U'_{p+n}$，利用 $f(U_{p+n})$ 在 $U'_{p+n}$ 稠密，选 $b_n\in U_{p+n}$ 使 $f(b_n)\in r_{n-1}U'_{p+n+1}$，因为这个开集包含 $r_{n-1}$。置 $P_n=P_{n-1}b_n$，则 $r_n=f(P_n)^{-1}a'\in U'_{p+n+1}$。从而 $f(P_n)\to a'$。

任意 $n>m$ 时 $P_m^{-1}P_n=b_{m+1}\cdots b_n\in U_{p+m}$，从末端往前用 $U_{j+1}^2\subset U_j$ 即证。故 $(P_n)$ 对左一致结构柯西，由 $G$ 完备而趋于 $P$。取 $m=1$ 的尾积，知 $P\in b_1\overline{U_{p+1}}\subset U_p$。Hausdorff 性及连续性给出 $f(P)=a'$。这证明 $f(U_p)$ 含开邻域 $U'_{p+1}$，所以 $f$ 开。

最后，离散实数群到通常实数群的恒等同态连续且满，源完备、靶非贫，但像的单点不开。源不可数离散，不具有可数基，故说明 b) 中该条件不能省。

---
