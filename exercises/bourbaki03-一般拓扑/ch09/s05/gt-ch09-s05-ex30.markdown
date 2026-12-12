## 题面

¶ 设 G 是群，d 是 G 上的度量，使得关于 d 在 G 上定义的拓扑，G 到自身的映射 $y \to x_{0}y$ 与 $y \to yx_{0}$ 对每个 $x_{0} \in G$ 都连续。

a) 试证：若 $\mathbf{G}$ 关于拓扑 $\mathfrak{C}$ 完备，则映射 $(x,y)\to xy$ 在 $\mathbf{G}\times\mathbf{G}$ 上连续（利用习题 23）。

b) 再假设 $\mathcal{C}$ 具有可数基。试证映射 $x \to x^{-1}$ 在 $\mathbf{G}$ 上连续，即拓扑 $\mathcal{C}$ 与 $\mathbf{G}$ 的群结构相容。[在群 $\mathbf{G} \times \mathbf{G}$（赋予拓扑 $\mathcal{C} \times \mathcal{C}$）中，考察集 $\mathbf{F}$，它由所有点 $(x, x^{-1})$（$x \in \mathbf{G}$）组成；$\mathbf{F}$ 在 $\mathbf{G} \times \mathbf{G}$ 中闭，且合成律 $(x, x^{-1})(y, y^{-1}) = (xy, y^{-1}x^{-1})$ 在 $\mathbf{F}$ 上定义了一个群结构；试证 $\mathbf{F}$ 上由 $\mathbf{G} \times \mathbf{G}$ 的拓扑诱导的拓扑与此群结构相容（利用 $a$）。然后按习题 28 $b$ 的论证方式，证明投影 $\mathrm{pr}_1$（$\mathbf{F}$ 到 $\mathbf{G}$ 上的）是双连续的。]

## 解答

设给定度量 $d$ 完备。左右平移各自的逆也是平移，故它们都是同胚。

**a)** 乘法是分别连续的。$G$ 为非空贝尔度量空间，固定第二坐标 $b$，由习题 23 b)，存在 $a$ 使乘法在 $(a,b)$ 联合连续。用恒等式 $(au)(vb)=a(uv)b$ 及平移同胚，得到乘法在 $(e,e)$ 联合连续。再对任意 $a',b'$ 用同一恒等式逆向平移，得所有点的联合连续性。

**b)** 令 $F=\{(x,x^{-1}):x\in G\}$。由 a)，它是积中闭集，因为等价于 $xy=e$。以 $(x,s)(y,t)=(xy,ts)$ 作为乘法，$F$ 为群，且取逆为坐标互换，故 $F$ 是拓扑群。积的完备相容度量限制到 $F$ 仍完备，而 $F$ 有可数基。第一投影 $p:F\to G$ 是连续双射同态；以下证其开，在此过程中只用 $G$ 的平移是同胚。

先证每个开集 $A\subset F$ 满足 $p(A)\subset\operatorname{int}\overline{p(A)}$。与习题 28 b) 相同，任一单位元开邻域 $V$ 的可数个左平移覆盖 $F$，而 $G$ 非贫，因此 $p(V)$ 的闭包内部非空。取 $y\in p(V)\cap\operatorname{int}\overline{p(V)}$，将这一内部右移 $y^{-1}$，得到单位元的开邻域，且包含于 $\overline{p(VV^{-1})}$。对 $x\in A$ 选 $V$ 使 $xVV^{-1}\subset A$，再作左平移，即得所称包含。

再证对每个非空开集 $A\subset F$，$p(A)$ 在 $O=\operatorname{int}\overline{p(A)}$ 中余贫，即 $O\setminus p(A)$ 贫。构造一棵开集树，根为 $(A,O)$，节点 $(B,U)$ 总满足 $U\subset\overline{p(B)}$。给每个节点取一族子节点 $(B',U')$，使各 $U'\subset U$ 两两不交且并在 $U$ 中稠密，$\overline{B'}\subset B$，并使第 $n$ 层 $B'$ 的直径 $\le2^{-n}$。这样的族可用佐恩引理取：任一非空开 $W\subset U$ 遇到 $p(B)$，任选原像，取小开球 $B'$ 使 $\overline{B'}\subset B\cap p^{-1}(W)$。由前一段，可选含该像点的非空开集 $U'\subset W\cap\operatorname{int}\overline{p(B')}$。故取 $U'$ 两两不交的极大族即有稠密并。

每层的 $U'$ 的并开且在 $O$ 中稠密。若 $z$ 在所有这些并中，它决定一条相容分枝；沿该分枝的闭源集嵌套、直径趋零，完备性给出共同点 $x\in A$。因 $z$ 属于每个 $\overline{p(B')}$，且相应 $B'$ 趋近 $x$，由 $p$ 连续与 $G$ 为度量 Hausdorff 空间，得到 $z=p(x)$。所以 $p(A)$ 确实包含 $O$ 中一个稠密开集的可数交。

最后给定 $x\in A$，选 $x$ 的开邻域 $B$ 使 $\bar B\subset A$，令 $C=F\setminus\bar B$。若 $\operatorname{int}\overline{p(B)}$ 与 $\operatorname{int}\overline{p(C)}$ 相交，在其非空开交集中 $p(B),p(C)$ 都余贫，由贝尔性质必相交，违反 $p$ 单射。故 $\operatorname{int}\overline{p(B)}$ 避开 $p(C)$，并包含于 $p(\bar B)\subset p(A)$。它是 $p(x)$ 的开邻域，故 $p(A)$ 开。于是 $p$ 是同胚，取逆 $x\mapsto x^{-1}$ 等于第二投影与 $p^{-1}$ 的复合，所以连续。

---
