## 题面

设 X 为拓扑空间，$(\mathrm{G}_{\alpha})_{\alpha\in\mathbb{A}}$ 为 X 上等价关系图像的一个族，其指标集 A 是有向的；设 $R_{\alpha}$ 为关系 $(x,y)\in\mathbf{G}_{\alpha}$，$\varphi_{\alpha}$ 为典范映射 $X\to X/R_{\alpha}$。设关系 $R_{\beta}$ 蕴含 $R_{\alpha}$（只要 $\alpha\leqslant\beta$），并设 $\varphi_{\alpha\beta}$ 为典范映射 $X/R_{\beta}\to X/R_{\alpha}$；于是 $(X/R_{\alpha},\varphi_{\alpha\beta})$ 是拓扑空间的一个逆系统。设 $Y=\varprojlim X/R_{\alpha}$。

a) 设 $g: \mathbf{X} \to \mathbf{Y}$ 为连续映射 $\varprojlim \varphi_{\alpha}$。证明：$g(x)$ 在 $\mathbf{Y}$ 中稠密，且对每个 $x \in \mathbf{X}$，$\overrightarrow{g}(g(x))$ 是 $x$ 关于其图像为 $\bigcap_{n} G_{\alpha}$ 的等价关系的类。

b) 设所有 $R_{\alpha}$ 都是闭等价关系，且对每个 $x \in X$ 与 x 的每个邻域 V，存在指标 $\alpha$，使得 x 关于 $R_{\alpha}$ 的类含于 V。证明：在这些条件下，g 是 X 到 $g(\mathbf{X})$ 上的开映射。

c) 证明：若模 $R_{\alpha}$ 的各类对每个 $\alpha \in A$ 都是闭的且拟紧的，则 g 是满射。

## 解答

**(a)** 逆极限中的非空基本开集只需限制一个坐标，因为有限多个限制能提到共同上界。取该开集内一点，用 $\varphi_\alpha$ 满射提升其 $\alpha$ 坐标，便得 $g(\mathbf X)$ 与此开集相交。两个点在 $g$ 下同像，恰当所有 $\varphi_\alpha$ 同像，即属于交等价关系的同一类。

**(b)** 若 $x\in V$ 且 $V$ 开，取 $\alpha$ 使其类含于 $V$。由 $\varphi_\alpha$ 闭，
$W=(X/R_\alpha)\setminus\varphi_\alpha(X\setminus V)$ 是含 $\varphi_\alpha(x)$ 的开集。逆极限中该坐标落在 $W$ 的柱，其与 $g(X)$ 的交含 $g(x)$ 且包含于 $g(V)$。逐点证明相对开性。

**(c)** 给定 $y=(y_\alpha)\in Y$，各 $C_\alpha=\varphi_\alpha^{-1}(y_\alpha)$ 非空闭拟紧。相容性给 $\beta\ge\alpha\Rightarrow C_\beta\subset C_\alpha$，从而有有限交性质。固定一个 $C_{\alpha_0}$，在其中应用拟紧性，得共同点 $x$，即 $g(x)=y$。

---
