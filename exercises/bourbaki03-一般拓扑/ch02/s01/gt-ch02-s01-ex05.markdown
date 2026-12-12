## 题面

¶ a) 设 X 是一致空间，U 是它的一致结构；对 X 的每个一致邻域 V，设 $\tilde{V}$ 是 $\mathfrak{P}(X) \times \mathfrak{P}(X)$ 的子集，由 X 的子集的所有满足 $M \subset V(N)$ 且 $N \subset V(M)$ 的对 (M, N) 组成。证明诸集合 $\tilde{V}$ 构成某个一致结构 $\tilde{U}$（$\mathfrak{P}(X)$ 上的）的一致邻域基本系。

b) 在集 $\mathfrak{P}_{0}(\mathbf{X})$（由 $\mathbf{X}$ 的非空子集组成）上，证明由拓扑 $\mathfrak{C}(\tilde{\mathcal{U}})$（它由 $\tilde{\mathcal{U}}$ 诱导）所诱导的拓扑比拓扑 $\mathfrak{C}_{\Phi}$ 细（第一章 § 2 习题 7）。

c) 若 X 至少有两点且 U 是 Hausdorff 的，证明 $\mathfrak{G}(\tilde{\mathcal{U}})$ 在 $\mathfrak{P}_{0}(\mathbf{X})$ 上诱导的拓扑决不比 $G_{\Omega}$ 粗。$\mathfrak{G}(\tilde{\mathcal{U}})$ 在由 X 的非空闭子集组成的集 $\mathfrak{F}(\mathbf{X})$ 上诱导的拓扑比 $G_{\Omega}$ 在这个集上诱导的拓扑细，当且仅当对 X 的每个闭子集 A，当 V 取遍 X 的一致邻域时诸集合 V(A) 构成 A 的一个基本邻域系。

*d) 证明在第一章 § 11 习题 18 定义的商集 X/R 上，商拓扑以及由 $\mathfrak{C}_{\Omega}$、$\mathfrak{C}_{\Phi}$ 与 $\mathfrak{C}(\tilde{\mathcal{U}})$（其中 $\mathcal{U}$ 是 $\mathbf{R}^2$ 上的通常一致结构）定义的拓扑，这四个拓扑互不相同。*

## 解答

**(a)** 各 $\widetilde V$ 含对角线，且交换两个集合保持条件，故对称。取 $W\subseteq V_1\cap V_2$ 得 $\widetilde W\subseteq\widetilde V_1\cap\widetilde V_2$。若 $W^2\subseteq V$ 且 $(M,N),(N,P)\in\widetilde W$，则
$$
M\subseteq W(N)\subseteq W^2(P)\subseteq V(P)
$$
且反向同样，故 $(M,P)\in\widetilde V$。因此构成一致结构的基本邻近集系。

**(b)** $\mathcal C_\Phi$ 的开子基为 $\{M:M\cap G\ne\varnothing\}$，其中 $G$ 为 $X$ 的开集。若 $x\in M\cap G$，取对称邻近集 $V$ 使 $V(x)\subseteq G$。任何 $\widetilde V$-接近 $M$ 的 $N$ 都在 $V(x)$ 中有一点，故也交 $G$。这证明所需的细化。

**(c)** $\mathcal C_\Omega$ 的开集对取非空子集向下封闭。取 $x\ne y$，选对称 $V$ 使 $y\notin V(x)$；在 $\mathcal C(\widetilde{\mathcal U})$ 中，$\{x,y\}$ 有邻域不含 $\{x\}$。所以该拓扑不可能比 $\mathcal C_\Omega$ 粗。

在非空闭子集上，若 $V(A)$ 构成 $A$ 的邻域基，则 $A\subset G$ 且 $G$ 开时可选 $V(A)\subset G$，从而 $A$ 的 $\widetilde V$-邻域中各集合都包含于 $G$。这说明一致拓扑比 $\mathcal C_\Omega$ 细。反向，若已细化，对任一含 $A$ 的开集 $G$，可选对称 $V$，使任何 $\widetilde V$-接近 $A$ 的非空闭集均含于 $G$。若 $x\in V(A)$，则 $A\cup\{x\}$ 是闭集（由 Hausdorff 性），且与 $A$ $\widetilde V$-接近，故 $x\in G$。因此 $V(A)\subset G$。各 $V(A)$ 本来都是 $A$ 的邻域，于是得到等价结论。空集的情形自动成立。

**(d)** 依第一章 §11 习题 18，记等价类为 $L_b=\{(x,b):x\in\mathbf R\}$（$b>0$）及 $H_a=\{(a,y):y\le0\}$（$a\in\mathbf R$）。题称四个拓扑互异不成立：$\mathcal C_\Phi$ 与 $\mathcal C(\widetilde{\mathcal U})$ 在此恰好相同。确实，用开圆盘距离构造邻近集时，同族两条直线的 Hausdorff 距离为 $|b-b'|$，同族两条半直线的为 $|a-a'|$，而不同族之间该距离为无穷（半直线向下无界，直线的水平坐标也无界）。所以一致拓扑是 $(0,\infty)$ 和 $\mathbf R$ 通常拓扑的不交和。对于 $\mathcal C_\Phi$，开集命中 $L_b$ 的参数是其上半平面部分的纵坐标投影，命中 $H_a$ 的参数是其下半开平面部分的横坐标投影。两者均开；第二个投影即使只在 $y=0$ 处初次相交也成立，因为开集还在其下方包含点。反向任一参数开集都可用对应半平面内的开带实现，且不命中另一族。所以这一拓扑也是同一个不交和。

相比之下，$\mathcal C_\Omega$ 是离散拓扑：每条 $L_b$ 可用位于上半平面的窄开带单独隔离，每条 $H_a$ 可用宽度趋零的开带（例如 $|x-a|<e^y,\ y<1$）单独隔离。商拓扑则是连通的，因为它是连通平面的连续商。因此此例一共得到三个不同拓扑。

---
