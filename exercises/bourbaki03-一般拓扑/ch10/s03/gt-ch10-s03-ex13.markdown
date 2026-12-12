## 题面

¶ 设 X、Y、Z 是三个豪斯多夫拓扑空间。

a) 证明对所有 $u_0 \in \mathcal{C}(\mathbf{X}; \mathbf{Y})$ 与所有 $v_0 \in \mathcal{C}(\mathbf{Y}; \mathbf{Z})$ ，映射 $v \to v \circ u_0$ (从 $\mathcal{C}_c(\mathbf{Y}; \mathbf{Z})$ 到 $\mathcal{C}_c(\mathbf{X}; \mathbf{Z})$ 中)与映射 $u \to v_0 \circ u$ (从 $\mathcal{C}_c(\mathbf{X}; \mathbf{Y})$ 到 $\mathcal{C}_c(\mathbf{X}; \mathbf{Z})$ 中)都是连续的。

b) 假设 Y（相应地 Z）的每个点都有可数基本邻域系，且 X 有可数稠密子集。设 H 是 $\mathcal{C}_{c}(\mathbf{X};\mathbf{Y})$ 的一个紧子集。证明映射 $(u,v)\to v\circ u$ (从 $\mathbf{H}\times\mathcal{C}_{c}(\mathbf{Y};\mathbf{Z})$ 到 $\mathcal{C}_{c}(\mathbf{X};\mathbf{Z})$ 中)是连续的。[先利用习题 7 与习题 9 a) 证明：若 K 是 X 的任一紧子集，则 $\mathbf{H}(\mathbf{K})$ 是 Y 的一个紧子集。]

c) 证明映射 $(u, v) \to v \circ u$ (从 $\mathcal{C}_c(\mathbf{Q}; \mathbf{Q}) \times \mathcal{C}_c(\mathbf{Q}; \mathbf{Q})$ 到 $\mathcal{C}_c(\mathbf{Q}; \mathbf{Q})$ 中)在任何点处都不连续。

## 解答

**(a)** 对紧开子基本集 \(T(K,W)\)，前一映射的原像是 \(T(u_0(K),W)\)，后一映射的原像是 \(T(K,v_0^{-1}(W))\)。紧性及开性分别由连续性保持，故两者连续。

**(b)** 对任一紧 \(K\subset X\)，限制 \(H\to\mathcal C_c(K;Y)\) 连续，而紧域 \(K\) 上的评价联合连续。由此 \(H(K)\) 是紧集 \(H\times K\) 的连续像，故紧，且这里不需要附加的可数性。记 \(L=H(K)\)。若 \((v_0\circ u_0)(K)\subset W\) 且 \(W\) 开，则在紧豪斯多夫空间 \(L\) 内，取紧集 \(A\) 和相对开集 \(O\) 使
\[
 u_0(K)\subset O\subset A\subset L\cap v_0^{-1}(W).
\]
可将 \(O\) 写为 \(O'\cap L\)，其中 \(O'\) 在 \(Y\) 中开。若 \(u\in H\cap T(K,O')\) 且 \(v\in T(A,W)\)，则 \(u(K)\subset A\) 且 \(v(u(K))\subset W\)。由紧开子基本集得复合连续。

**(c)** 固定任意 \((u_0,v_0)\) 和 \(x_0\in\mathbf Q\)，取含 \(v_0(u_0(x_0))\) 但不等于 \(\mathbf Q\) 的开集 \(W\)。给定 \(u_0,v_0\) 的任意有限紧开约束，记 \(v\) 的约束所涉及紧集的并为 \(L\)。\(\mathbf Q\) 的任一紧集都无内点，因为若包含有理开区间，则其在实数中的闭性将迫使其包含其中的无理点。因此可取 \(y\notin L\) 充分靠近 \(u_0(x_0)\)，使它落在所有 \(u\) 约束中那些涉及 \(x_0\) 的目标开集内。取 \(x_0\) 的开闭邻域 \(D\)，避开所有不含 \(x_0\) 的约束紧集。令 \(u\) 在 \(D\) 上恒等于 \(y\)，其他点仍为 \(u_0\)，则 \(u\) 连续且满足全部原约束。再取 \(y\) 的开闭邻域 \(E\) 与 \(L\) 不交，令 \(v\) 在 \(E\) 上恒等于 \(W\) 外某点，其余仍为 \(v_0\)。有理数空间的开闭邻域可用无理端点的区间取得。这样 \(v\) 也满足原约束，却有 \(v(u(x_0))\notin W\)。所以复合在 \((u_0,v_0)\) 不连续。

---
