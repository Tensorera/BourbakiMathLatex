## 题面

**第 1 题**

设 A 为环，J 为 A 的理想，M 为 A-模。证明：为使 $\operatorname{prof}_{\mathrm{A}}(J;M)\geqslant2$ 成立，必要且充分的是，由 J 到 A 中的典范单射所导出的映射 $M\to\operatorname{Hom}_{\mathrm{A}}(J,M)$ 是一个同构。

## 解答

对 $0\to J\to A\to A/J\to0$ 应用 $\operatorname{Hom}_A(-,M)$。由于 $A$ 自由，得到
$$
0\to \operatorname{Hom}(A/J,M)\to M\to \operatorname{Hom}(J,M)
\to \operatorname{Ext}^1(A/J,M)\to0.
$$
所问映射为同构恰当两端群为零，即同调深度至少二。

---
