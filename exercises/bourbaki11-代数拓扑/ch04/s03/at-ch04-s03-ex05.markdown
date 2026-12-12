## 题面

设 G 是连通的可解圈拓扑群，设 $(\widetilde{\mathrm{G}}, p)$ 是 G 的万有覆叠；在 $\widetilde{G}$ 上赋予拓扑群结构，使 p 成为群同态。记 Z 为 G 的中心，e 为其单位元，$\widetilde{Z}$ 为 $\widetilde{G}$ 的中心，$\widetilde{e}$ 为其单位元。

**a)** 设 $f$ 是群 G 的连续自同构。证明，存在唯一的连续映射 $\widetilde{f} \colon \widetilde{\mathrm{G}} \to \widetilde{\mathrm{G}}$，使得 $\widetilde{f}(\widetilde{e}) = \widetilde{e}$ 且 $p \circ \widetilde{f} = f \circ p$。证明 $\widetilde{f}$ 是群自同构。证明映射 $\varphi \colon f \mapsto \widetilde{f}$ 是从 $\operatorname{Aut}(\mathbf{G})$ 到 $\operatorname{Aut}(\widetilde{\mathbf{G}})$ 的单射群同态。

**b)** 记 $\operatorname{Out}(\mathbf{G})$ 为群 $\operatorname{Aut}(\mathbf{G})$ 对内自同构子群的商；类似地定义 $\operatorname{Out}(\widetilde{\mathbf{G}})$。证明同态 $\varphi$ 通过取商所诱导的同态 $\psi\colon\operatorname{Out}(\mathbf{G})\to\operatorname{Out}(\widetilde{\mathbf{G}})$ 是单射群同态。

## 解答

**a)** 以连续自同构表示拓扑群的双连续群自同构。$\widetilde G$ 道路单连通，所以 $f\circ p$ 有唯一将 $\widetilde e$ 送到 $\widetilde e$ 的提升 $\widetilde f$。乘积空间 $\widetilde G\times\widetilde G$ 连通。其中两个映射 $(u,v)\mapsto\widetilde f(uv)$ 与 $(u,v)\mapsto\widetilde f(u)\widetilde f(v)$ 都提升同一映射 $(u,v)\mapsto f(p(u)p(v))$，且在 $(\widetilde e,\widetilde e)$ 取同值，故相等。因此 $\widetilde f$ 为群同态。提升 $f^{-1}$，再用基点保持提升的唯一性，得到它的连续逆。复合同样由提升唯一性得到 $\widetilde{fg}=\widetilde f\widetilde g$。若两提升相同，则由 $p$ 满射有原自同构相同，故单射。

**b)** 若 $f=\operatorname{Int}(s)$，任取 $p(\tilde s)=s$，则 $\operatorname{Int}(\tilde s)$ 是该自同构的基点保持提升。故 $\varphi$ 将内自同构送为内自同构，能通过商群。反过来若 $\widetilde f=\operatorname{Int}(u)$，则由满射 $p$ 得 $f=\operatorname{Int}(p(u))$，所以商同态的核平凡。

---
