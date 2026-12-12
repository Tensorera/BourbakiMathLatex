## 题面

设 X 是局部紧空间，它带有一个与其拓扑相容的一致结构，并且存在一致邻域 V 具有如下性质：$V(x)$ 对所有 $x \in X$ 都在 X 中相对紧。a) 证明 X 关于这个一致结构是完备的。

b) 设 $\mathbf{U}$ 是 $\mathbf{X}$ 的对称一致邻域，使 $\dot{\mathbf{U}}\subset\mathbf{V}$。证明若 $\mathbf{A}$ 在 $\mathbf{X}$ 中相对紧，则 $\mathbf{U}(\mathbf{A})$ 亦然。

c) 证明 X 是仿紧的[利用 b)、习题 7 及第一章 § 9 第 10 目定理 5]。

d) 设 W 是 X 的闭对称一致邻域，使 $\dot{W} \subset V$。证明若 A 在 X 中闭，则 $\mathbf{W}(\mathbf{A})$ 亦然（利用习题 8）。

## 解答

**(a)** 取一个 Cauchy 滤子中的非空 $V$-小集 $S$。选 $x\in S$，则 $S\subseteq V(x)$，有紧闭包。限制到此紧闭包可得该滤子的聚点，而有聚点的 Cauchy 滤子收敛，所以 $X$ 完备。

**(b)** 这里用 $U^2\subseteq V$ 的条件。$A$ 的紧闭包可用有限个 $U(x_i)$ 覆盖（取其内部）。因此
$$
U(A)\subseteq\bigcup_i U^2(x_i)\subseteq\bigcup_i V(x_i),
$$
为有限个相对紧集的并的子集，故相对紧。

**(c)** 固定一个这样的对称 $U$。由习题 7(d)，$U$-链的各等价类是既开又闭的子空间。其每个类从某个 $x$ 出发写作 $\bigcup_{n\ge1}U^n(x)$，由 (b) 归纳各项相对紧，闭包仍在该类内。因此每个类是 $\sigma$-紧局部紧空间，故仿紧。$X$ 为这些开闭子空间的不交和，所以仿紧。

**(d)** 对任意 $x$，若 $y\in W(x)\cap W(A)$ 且 $(a,y)\in W$，则 $a\in W^2(x)\subseteq V(x)$。故在 $x$ 的邻域 $W(x)$ 内，$W(A)$ 和 $W(A\cap\overline{V(x)})$ 相同。因 $A$ 闭，括号中为紧集；由习题 8，后一膨胀闭。于是 $W(A)$ 在每点的某个邻域中相对闭，故在 $X$ 中闭。

---
