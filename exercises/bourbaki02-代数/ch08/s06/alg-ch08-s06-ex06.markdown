## 题面

设 $\mathrm{A}$ 与 $\mathrm{B}$ 是环。设给定了

- 对每个 A-模 M，一个 B-模 $\mathrm{F(M)}$，以及

- 一个 B-线性同态 $\mathrm{F}(u): \mathrm{F}(\mathrm{M}) \to \mathrm{F}(\mathrm{N})$（对每个 A-模同态 $u: \mathrm{M} \to \mathrm{N}$），

使得下列性质成立：

(i) 对每个 A-模 M，我们有 $\mathrm{F}(1_{\mathrm{M}}) = 1_{\mathrm{F(M)}}$。

(ii) 对 $u \in \mathrm{Hom}_{\mathrm{A}}(\mathrm{M}, \mathrm{N})$ 与 $v \in \mathrm{Hom}_{\mathrm{A}}(\mathrm{N}, \mathrm{P})$，我们有 $\mathrm{F}(v \circ u) = \mathrm{F}(v) \circ \mathrm{F}(u)$。

(iii) 对 $u, v \in \mathrm{Hom}_{\mathrm{A}}(\mathrm{M}, \mathrm{N})$，我们有 $\mathrm{F}(u + v) = \mathrm{F}(u) + \mathrm{F}(v)$。

a) 证明对每个 A-模 M，映射 $u \mapsto \mathrm{F}(u)$（从 $\operatorname{End}_{\mathrm{A}}(\mathrm{M})$ 到 $\operatorname{End}_{\mathrm{B}}(\mathrm{F}(\mathrm{M}))$）是一个环同态。由此导出 $\mathrm{F}(\mathrm{A}_{s})$ 上的一个 (B,A)-双模结构。

b) 设 M 是一个 A-模；对 $m \in M$，用 $h_{m} : A_{s} \to M$ 表示同态 $a \mapsto am$。证明存在唯一的 B-线性同态 $\theta_{M}$，从 $\mathrm{F(A_{s})} \otimes_{\mathrm{A}} \mathrm{M}$ 到 $\mathrm{F(M)}$，使得 $\theta_{\mathrm{M}}(x \otimes m) = \mathrm{F}(h_{m})(x)$（对每个 $x \in \mathrm{F(A_{s})}$ 与 $m \in M$）。我们有 $\mathrm{F}(u) \circ \theta_{\mathrm{M}} = \theta_{\mathrm{N}} \circ (1_{\mathrm{F(A_{s})}} \otimes u)$（对每个 A-模同态 $u : M \to N$）。

## 解答

**a)** 性质 (i)–(iii) 分别说明保持单位、乘法和加法，给出所需环同态。记 $\rho_a:A_s\to A_s$ 为 $r\mapsto ra$，在 $P=F(A_s)$ 上令 $x\cdot a=F(\rho_a)(x)$。由 $\rho_b\circ\rho_a=\rho_{ab}$ 可知右作用满足结合律，且这些映射均为 $B$-线性，因此给出 $(B,A)$-双模。

**b)** $(x,m)\mapsto F(h_m)(x)$ 是双加的，由 $h_{am}=h_m\circ\rho_a$ 可知在 $A$ 上平衡，且在第一个参数上为 $B$-线性。张量积泛性质给出唯一的 $\theta_M$。对 $u:M\to N$，$h_{u(m)}=u\circ h_m$，在单张量上应用此式即得自然性等式。

---
