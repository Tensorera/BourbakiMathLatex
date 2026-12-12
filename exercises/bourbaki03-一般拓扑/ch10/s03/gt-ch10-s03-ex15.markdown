## 题面

a) 设 X 是一致空间，S 是 X 的子集的一个集，$\Gamma$ 是 X 的所有同胚所成的群，$u_{0} \in \Gamma$ 。假设对每个 $A \in S$ 存在 $B \in S$ 与 X 的一个围域 V，使得：$\alpha) u_{0}^{-1}$ 在 $\mathrm{V}(\mathrm{A})$ 上一致连续；$\beta)$ 关系式 $u \in \Gamma$ 与 $(u(x_{0}), u(x)) \in \mathrm{V}$ (对所有 $x \in B$ )合起来蕴含 $A \subset u(B)$ 。在这些条件下，证明 $u \to u^{-1}$ (定义在 $\Gamma$ 上)在 $u_{0}$ 处关于 $\Gamma$ 上的 S 收敛拓扑是连续的。

b) 证明条件 $\beta)$ 可以换成如下的条件：$\beta'$ 存在一个连通集 $\mathbf{C} \subset \mathbf{X}$ ，使得 $\mathbf{V}(\mathbf{A}) \subset \mathbf{C}$ 且 $\mathbf{V}(\mathbf{C})$ 含于 $u_0(\mathbf{B})$ 的内部。[用反证法证明 $\beta') \Longrightarrow \beta)$ 。]

## 解答

**(a)** 将 \(\beta\) 中的接近条件读为 \((u_0(x),u(x))\in V\) 对 \(x\in B\) 成立。固定 \(A\in\mathfrak S\)，把 \(V\) 缩为对称伴随。给定目标伴随 \(W\)，由 \(u_0^{-1}\) 在 \(V(A)\) 一致连续取足够小的对称伴随 \(V'\subset V\)，使该限制把 \(V'\)-近的两点送成 \(W\)-近。令 \(u,u_0\) 在 \(B\) 上为 \(V'\)-近。由 \(\beta\)，任意 \(a\in A\) 的 \(b=u^{-1}(a)\) 落在 \(B\)。于是 \(a=u(b)\) 和 \(u_0(b)\) 同在 \(V(A)\) 且为 \(V'\)-近。故 \(u^{-1}(a)=u_0^{-1}(u_0(b))\) 与 \(u_0^{-1}(a)\) 为 \(W\)-近，一致于 \(a\in A\)。这证明取逆在 \(u_0\) 连续。

**(b)** 可把 \(V\) 缩小成闭对称伴随，\(\beta'\) 仍成立。若 \(u,u_0\) 在 \(B\) 上为 \(V\)-近，由闭性和连续性，在 \(\overline B\) 上亦然。若某 \(z\in C\) 落在 \(\partial u(B)=u(\partial B)\)，写 \(z=u(b)\)，\(b\in\partial B\)。则 \(u_0(b)\in V(C)\subset\operatorname{int}u_0(B)\)，矛盾。故 \(C\) 避开 \(u(B)\) 的边界。若 \(A\ne\varnothing\)，取 \(a\in A\)，由 \(a\in C\subset\operatorname{int}u_0(B)\) 知 \(b=u_0^{-1}(a)\in\operatorname{int}B\)。于是 \(u(b)\in V(A)\subset C\)，故 \(C\) 与 \(\operatorname{int}u(B)\) 相交。一个连通集若避开边界且交内部，必全含在内部，所以 \(A\subset C\subset u(B)\)，得到 \(\beta\)。空集 \(A\) 无需论证。

---
