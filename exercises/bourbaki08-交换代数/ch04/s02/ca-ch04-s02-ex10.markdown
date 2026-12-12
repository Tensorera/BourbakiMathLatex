## 题面

**第 10 题**

设 A 是 Noether 环，M 是 A-模。证明下列性质等价：

$(\alpha)$ $\mathbf{M}$ 的每个有限生成子模都是有限长度的。

(β) M 是有限长度 A-模的归纳极限。

(γ) 每个元素 $\mathfrak{p} \in \operatorname{Ass}(\mathbf{M})$ 都是 A 的极大理想。

(δ) 每个元素 $\mathfrak{p} \in \operatorname{Supp}(\mathbf{M})$ 都是 A 的极大理想。

## 解答

$(\alpha)$ 给 $(\beta)$，取所有有限生成子模的过滤并。反过来，有限个生成元可从某一阶段同时提升，因而所生成的子模包含在该阶段有限长度模的像中，也有限长度。$(\alpha)$ 给 $(\gamma)$，因为 $A/\mathfrak p$ 作为循环子模若有限长度，其整环商必为域，故 $\mathfrak p$ 极大。由第 1 节的支撑判据，$\operatorname{Supp}M$ 是 $\operatorname{Ass}M$ 的所有专化，故 $(\gamma)$ 与 $(\delta)$ 等价。最后在 $(\delta)$ 下，任一有限生成子模的支撑仍只含极大理想，取第 1 节定理 1 的素滤过，则所有素因子均为简单模，故它有限长度，得到 $(\alpha)$。

---
