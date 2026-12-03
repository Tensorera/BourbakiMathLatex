## 题面

**第 4 题**

置身于第 4 节第 2 号定理 1 的情形，记 C 为分次 H-模的同构类集合，其中各分量作为 $\mathbf{H}_0$-模具有有限长度，并记相应的 Grothendieck 群为 $\mathrm{K}(\mathbb{C})$。

**a)** 对于每个上述 H-模 M，证明存在有限长度的 $H_{0}$-分次模 $M_{0}$ 以及满射分次同态 $p:H\otimes_{H_{0}}M_{0}\to M$。由此推出每个上述 H-模 M 都有一个由 H-模组成的分次分解（A, X，第~56页）：

$$
\dots \rightarrow \mathrm{H} \otimes_ {\mathrm{H} _ {0}} \mathrm{M} _ {1} \rightarrow \mathrm{H} \otimes_ {\mathrm{H} _ {0}} \mathrm{M} _ {0} \rightarrow \mathrm{M} \rightarrow 0
$$

其中对所有 $i$，$M_{i}$ 都是有限长度的 $H_{0}$-分次模。

**b)** 使用 H-模 $\mathbf{H}_0$ 的 Koszul 分解（A, X，第~152页），证明对于每个分次 H-模 M，$\mathrm{Tor}_j^{\mathrm{H}}(\mathrm{H}_0,\mathrm{M})$ 都自然带有一个分次；且 $\mathrm{Tor}_j^{\mathrm{H}}(\mathrm{H}_0,\mathrm{M}) = 0$ 对 $j > \mathrm{Card}(\mathrm{I})$ 成立；并且 $\mathrm{Tor}_j^{\mathrm{H}}(\mathrm{H}_0,\mathrm{P}\otimes_{\mathrm{H}_0}\mathrm{H})$ 是具有有限长度的 $\mathbf{H}_0$-模（对每个 $j$），其中 P 是具有有限长度的 $\mathbf{H}_0$-模。

**c)** 证明对于每个 $j$，当 M 为 C 型时，$\mathrm{Tor}_{j}^{\mathrm{H}}(\mathrm{H}_{0}, \mathrm{M})$ 是具有有限长度的 $\mathrm{H}_{0}$-分次模。（可对 $j$ 作归纳来证明。若 $j = 0$，使用 a) 和 b)。一般情形下，使用正合序列 $0 \to \mathbf{N} \to \mathbf{H} \otimes_{\mathrm{H}_{0}} \mathbf{M}_{0} \to \mathbf{M} \to 0$、归纳假设和 b)。）

**d)** 对于每个 C 型 H-模 M，置

$$
e (\mathbf {M}) = \sum_ {p \in \mathbf {Z}} \sum_ {j = 0} ^ {\infty} (- 1) ^ {j} [ \operatorname{Tor} _ {j} ^ {\mathrm{H}} (\mathrm{H} _ {0}, \mathbf {M}) _ {p} ] \mathrm{T} ^ {p},
$$

从而得到 $\mathbf{K}(\mathcal{C}_{0})[\mathrm{T},\mathrm{T}^{-1}]$ 中的一个元素，其中 $\mathbf{K}(\mathcal{C}_{0})$ 是有限长度 $\mathrm{H}_{0}$-模的 Grothendieck 群。证明 $\mathbf{M}\mapsto e(\mathbf{M})$ 在分次 H-模的正合序列上可加，从而 $\mathbf{M}\mapsto e(\mathbf{M})$ 确定一个群同态

$$
e: \mathrm{K} (\mathfrak {C}) \to \mathrm{K} (\mathfrak {C} _ {0}) [ \mathrm{T}, \mathrm{T} ^ {- 1} ].
$$

对于每个有限长度的 $H_{0}$-分次模 P，置

$$
\tau (\mathrm{P}) = [ \mathrm{H} \otimes_ {\mathrm{H} _ {0}} \mathrm{P} ] \in \mathrm{K} (\mathbb {C}).
$$

证明 $\mathbf{P} \mapsto \tau(\mathbf{P})$ 在正合序列上可加，从而 $\mathbf{P} \mapsto \tau(\mathbf{P})$ 确定相应 Grothendieck 群之间的一个同态

$$
\tau : \mathrm{K} (\mathbb {C} _ {0}) [ \mathrm{T}, \mathrm{T} ^ {- 1} ] \rightarrow \mathrm{K} (\mathbb {C}).
$$

证明 $e$ 与 $\tau$ 互为逆群同构。（首先证明 $e \circ \tau$ 是恒等映射。为证明这一断言，只需证明 $\tau$ 是满射；也就是说，只需证明对于每个 C 型 H-模 M，[M] 属于 $\tau$ 的像。注意到 M 有一个有限滤过，其相邻商被 $H_0$ 的某个极大理想湮没；并且一个被 $H_0$ 的极大理想 m 湮没的 C 型 H-模 M 有一个由有限生成自由 H/mH-模组成的有限分次分解（A, X，第~56页）。）

**e)** 令 M 为 C 型 H-模。证明在 K(C) 中有

$$
[ \mathbf {M} ] = \sum_ {i \geqslant 0} (- 1) ^ {i} [ \mathrm{H} \otimes_ {\mathrm{H} _ {0}} \operatorname{Tor} _ {i} ^ {\mathrm{H}} (\mathrm{H} _ {0}, \mathbf {M}) ].
$$

**f)** 令 $\Gamma$ 为交换群，$\Phi : K(\mathbb{C}) \to \Gamma$ 为群同态。对于每个有限长度的 $H_0$ -模 P，置

$$
\psi (\mathrm{P}) = \Phi ([ \mathrm{H} \otimes_ {\mathrm{H} _ {0}} \mathrm{P} ]).
$$

证明对于每个 C 型 H-模 M，有

$$
\Phi ([ \mathbf {M} ]) = \sum_ {j \geqslant 0} (- 1) ^ {j} \psi (\operatorname{Tor} _ {j} ^ {\mathrm{H}} (\mathrm{H} _ {0}, \mathbf {M})).
$$

特别地，采用第 4 节第 2 号备注 4 的记号，证明有

$$
\mathrm{Q} _ {\mathbf {M}} = \sum_ {j = 0} ^ {r} (- 1) ^ {j} \mathrm{P} _ {\mathrm{T} _ {j}},
$$

并从而有

$$
c _ {\mathbf {M}} = \sum_ {j = 0} ^ {r} (- 1) ^ {j} \mathrm{long} _ {\mathrm{H} _ {0}} (\mathrm{Tor} _ {j} ^ {\mathrm{H}} (\mathrm{H} _ {0}, \mathbf {M})).
$$

**g)** 使用前面的结果，给出第 4 节第 1 号定理 1 的一个新证明。

**h)** 令 Γ 为交换群。用从 Specmax(H₀) × Z 到 Γ 的映射描述所有定义在 C 型 H-模上、取值于 Γ 的可加映射 M ↦ Φ(M)。

**i)** 假设 H₀ 是域。令 A 为环。描述所有可加映射 $M\mapsto C(M)$，其取值于 $A$，并满足 $C(M)\cdot C(N) = \sum_j(-1)^j C(\operatorname{Tor}_{j}^{\mathrm{H}}(M,N))$，其中 M 和 N 为任意一对有限生成分次 H-模。

## 解答

---
