## 题面

设 X 是拓扑空间，Y 和 Z 是两个一致空间，S 是 X 的子集的一个集，T 是 Y 的子集的一个集。

a) 设 $u_0 \in \mathcal{C}(\mathbf{X}; \mathbf{Y})$ 。证明若对每个 $\mathbf{A} \in \mathfrak{S}$ ，$u_0(\mathbf{A})$ 含于 $\mathfrak{S}$ 的某个集中，则映射 $v \to v \circ u_0$ (从 $\mathcal{C}_{\mathfrak{T}}(\mathbf{Y}; \mathbf{Z})$ 到 $\mathcal{C}_{\mathfrak{S}}(\mathbf{X}; \mathbf{Z})$ 中)是连续的。

b) 设 H 是 $\mathcal{C}_{\mathfrak{S}}(\mathrm{X};\mathrm{Y})$ 的一个子空间，$v_{0}\in\mathcal{C}(\mathrm{Y};\mathrm{Z})$ 。证明若 $v_{0}$ 在 $\mathrm{H}(\mathrm{A})$ 上对所有 $A\in S$ 一致连续，则映射 $u\to v_{0}\circ u$ (从 H 到 $\mathcal{C}_{\mathfrak{S}}(\mathrm{X};\mathrm{Z})$ 中)是连续的。

c) 设 $u_0 \in \mathcal{C}(\mathbf{X}; \mathbf{Y})$ ，$v_0 \in \mathcal{C}(\mathbf{Y}; \mathbf{Z})$ 。假设对每个 $\mathbf{A} \in \mathfrak{S}$ ，存在 $\mathbf{B} \in \mathfrak{T}$ 与一个围域 $\mathbf{V}$ ( $\mathbf{Y}$ 的围域)满足条件：(i) $\mathbf{V}(u_0(\mathbf{A})) \subset \mathbf{B}$ ，(ii) $v_0$ 在 $\mathbf{B}$ 上一致连续。

则映射 $(u, v) \to v \circ u$ (从 $\mathcal{C}_{\mathfrak{S}}(\mathbf{X}; \mathbf{Y}) \times \mathcal{C}_{\mathfrak{T}}(\mathbf{Y}; \mathbf{Z})$ 到 $\mathcal{C}_{\mathfrak{S}}(\mathbf{X}; \mathbf{Z})$ 中)在 $(u_0, v_0)$ 处连续。特别地，映射 $(u, v) \to v \circ u$ (从 $\mathcal{C}_u(\mathbf{X}; \mathbf{Y}) \times \mathcal{C}_u(\mathbf{Y}; \mathbf{Z})$ 到 $\mathcal{C}_u(\mathbf{X}; \mathbf{Z})$ 中)在每一点 $(u_0, v_0)$ (使得 $v_0$ 在 $\mathbf{Y}$ 上一致连续的点)处连续。

d) 设 $v_0$ 是同胚 $x \to x^3$ (从 $\mathbf{R}$ 到其自身上)。证明映射 $u \to v_0 \circ u$ (从 $\mathcal{C}_u(\mathbf{R}; \mathbf{R})$ 到其自身)并非在每一点处连续。

## 解答

**(a)** 条件中的目标族应为 \(\mathfrak T\)，因为 \(u_0(A)\) 是 \(Y\) 的子集。若每个 \(u_0(A)\) 包含于某 \(B\in\mathfrak T\)，则 \(v,v'\) 在 \(B\) 上关于任意伴随一致接近，立刻推出 \(v\circ u_0,v'\circ u_0\) 在 \(A\) 上一致接近，故映射甚至一致连续。若仍按原书字面用 \(\mathfrak S\)，可取 \(X=Y=Z=\mathbf R,\ u_0=\mathrm{id},\ \mathfrak S=\{\mathbf R\}\)，令 \(\mathfrak T\) 为有限集族。此时所得恒等映射从逐点拓扑到一致拓扑不连续，例如 \(v_n(t)=\max(0,1-|t-n|)\) 逐点趋于零但不一致趋于零。

**(b)** 对给定 \(A\in\mathfrak S\) 以及 \(Z\) 的伴随 \(W\)，在 \(H(A)\) 上用 \(v_0\) 的一致连续性找 \(Y\) 的伴随 \(V\)。若 \(u,u'\in H\) 在 \(A\) 上处处为 \(V\)-近，其值都在 \(H(A)\)，故复合的值处处为 \(W\)-近。这再次给出一致连续性。

**(c)** 给定 \(A\) 与 \(Z\) 的伴随 \(W\)，取对称 \(W_1^2\subset W\)。取题设的 \(B,V\)，再缩小 \(V\) 使得 \(B\) 内为 \(V\)-近的两点在 \(v_0\) 下为 \(W_1\)-近。令 \(u,u_0\) 在 \(A\) 上为 \(V\)-近，令 \(v,v_0\) 在 \(B\) 上为 \(W_1\)-近。则 \(u(A),u_0(A)\subset B\)，对 \(x\in A\) 的三点
\[
 v(u(x)),\qquad v_0(u(x)),\qquad v_0(u_0(x))
\]
为两段 \(W_1\)-近，故首尾为 \(W\)-近。有限个 \(A\) 可一起处理。若取 \(\mathfrak S=\{X\},\mathfrak T=\{Y\}\)，条件只要求 \(v_0\) 在 \(Y\) 一致连续，得到题末结论。

**(d)** 在 \(u_0(t)=t\) 处令 \(u_n(t)=t+1/n\)。虽 \(u_n\) 一致趋于 \(u_0\)，其立方的差 \(3t^2/n+3t/n^2+1/n^3\) 无界，故不一致趋于 \(u_0^3\)。事实上同一论证适用于任何无界 \(u_0\)，而若 \(u_0\) 有界，可把足够邻近函数的值统一限制在一个紧区间，再用立方的一致连续性，得到该点连续。

---
