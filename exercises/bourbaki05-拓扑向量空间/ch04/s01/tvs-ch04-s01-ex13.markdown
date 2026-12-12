## 题面

设 $\mathbf{F}$ 与 $\mathbf{G}$ 是 $\mathbf{R}$ 上处于分离对偶中的两个向量空间。

**a)** 设 A 是 F 中的一个凸集，不含原点，且对于拓扑 $\sigma(\mathbf{F}, \mathbf{G})$ 紧；设 C 是以 0 为顶点且由 A 生成的凸锥。证明 G 中的极锥 $C^{\circ}$ 对于拓扑 $\tau(\mathbf{G}, \mathbf{F})$ 有一个内点：

**b)** 反之，设 C 是一个以 0 为顶点的真凸锥，对于 $\sigma(F, G)$ 闭，且对于拓扑 $\tau(F, G)$ 有一个内点。证明在 G 中存在一个超平面 H，它对于 $\sigma(G, F)$ 闭、不含原点，使得 $H \cap C^{\circ}$ 对于 $\sigma(G, F)$ 紧，且 $(H \cap C^{\circ}) \cup \{0\}$ 生成 $C^{\circ}$。

## 解答

记极锥为 $C^\circ=\{y:\langle x,y\rangle\le0\ \forall x\in C\}$。

**(a)** 若 $A$ 非空，由点与紧凸集的严格分离，取 $y_0\in G$、$\eta>0$ 使 $\langle a,y_0\rangle\le-\eta$ 对所有 $a\in A$ 成立。$\operatorname{conv}(A\cup-A)$ 是弱紧绝对凸集，因为它是 $[0,1]\times A\times A$ 按 $(t,a,b)\mapsto ta-(1-t)b$ 的像。因此在 $A$ 上一致收敛定义的半范数对 Mackey 拓扑连续。当 $\sup_A|\langle a,y-y_0\rangle|<\eta$，有 $y\in C^\circ$，故 $y_0$ 是内点。若 $A=\varnothing$，极锥为全空间。

**(b)** 取 Mackey 内点 $x_0\in C$，及绝对凸 Mackey 零邻域 $U$ 使 $x_0+U\subset C$。对 $y\in C^\circ$ 有 $\sup_{u\in U}|\langle u,y\rangle|\le-\langle x_0,y\rangle$，后者对非零 $y$ 必严格为正。于是取弱闭仿射超平面 $H=\{y:\langle x_0,y\rangle=-1\}$。每条非零极锥射线恰交 $H$ 一点，且 $H\cap C^\circ$ 是 $U^\circ$ 的弱闭子集。Alaoglu 定理使 $U^\circ$ 弱紧，故交集弱紧。

---
