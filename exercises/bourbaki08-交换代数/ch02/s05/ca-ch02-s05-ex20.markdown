## 题面

**第 20 题** ¶

设 A 是一个环，P、P′ 是两个忠实的有限生成投射 A-模。证明：若 θ: End\_A(P) → End\_A(P′) 是一个 A-代数同构，则存在一个秩为 1 的投射 A-模 F 和一个 A-同构 φ: P′ → P ⊗\_A F，使得 $\theta(u) = \phi^{-1} \circ (u \otimes 1) \circ \phi$ 对所有 u ∈ End\_A(P) 成立。（对借助 θ 视为 (End\_A(P))-模的 E = P′ 应用习题 18；为证明 Hom\_B(P, P′) 是秩为 1 的投射 A-模，利用第 3 节定理 2 及《代数》第 VIII 章 § 5 习题 7 (c)。）

## 解答

令 $B=\operatorname{End}_A(P)$，通过 $\theta$ 使 $E=P'$ 成为左 $B$-模。取 $F=\operatorname{Hom}_B(P,E)$。由第 17 题 (b)，$P$ 是某个有限自由 $B$-模的直因子，故 $F$ 是某个有限直和 $E^r$ 的 $A$-直因子，因此有限投射。第 18 题给 $B$-线性同构 $\beta:P\otimes_A F\to E$。

对任一素理想，各模局部化后自由，$P,P'$ 的秩正。$\theta$ 及 End 的换基公式给两者的秩平方相同，故两秩相等。再由 $\beta$ 比较秩，$\operatorname{rg}(F)=1$ 在每处成立。令 $\phi=\beta^{-1}$。$B$-线性恰说 $u\otimes1$ 经 $\phi$ 与 $\theta(u)$ 相应，所以 $\theta(u)=\phi^{-1}(u\otimes1)\phi$。

---
