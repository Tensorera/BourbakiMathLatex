## 题面

设 G、H 是连通实李群，且 $f: G \to H$ 是李群的满射态射。记 $Z_{G}$ 为 G 的中心，$Z_{H}$ 为 H 的中心。

**a)** 证明以下断言等价：(i) 映射 f 使 G 成为 H 的覆叠；(ii) $\operatorname{Ker}(f)$ 是离散的；(iii) f 通过取李代数诱导的态射 $\mathrm{L}(f)\colon\mathrm{L}(\mathrm{G})\to\mathrm{L}(\mathrm{H})$ 是同构。

**b)** 证明此时 $f(\mathrm{Z}_{\mathrm{G}})=\mathrm{Z}_{\mathrm{H}}$，且 $f^{-1}(\mathrm{Z}_{\mathrm{H}})=\mathrm{Z}_{\mathrm{G}}$。

## 解答

**a)** 若 $f$ 为覆叠，单位元纤维离散，得 (ii)。李群同态的核为闭李子群，其李代数是 $df_e$ 的核（可由 $f(\exp X)=\exp(df_eX)$ 验证）。满射李群同态的微分满射：群同态各点秩恒定，若秩小于靶维数，由常秩定理和源的可数坐标覆盖，像是零测的低维局部子流形的可数并，不可能覆盖靶。故 (ii) 与 (iii) 等价。若 (iii)，逆函数定理给 $e$ 的邻域 $U$ 双射微分同胚到靶中的开邻域 $V$。$f^{-1}(V)$ 是诸 $kU$（$k\in\ker f$）的不交并：每个 $x$ 取唯一 $u\in U$ 与之同像，则 $xu^{-1}\in\ker f$，唯一性给不交。各 $kU$ 同胚地映到 $V$，平移即在各点有覆叠平凡化。这得 (i)。

**b)** 满射给 $f(Z_G)\subset Z_H$。若 $f(x)\in Z_H$，则对 $y\in G$，交换子 $xyx^{-1}y^{-1}$ 落在离散核中。它随 $y$ 连续，$G$ 连通，所以恒为在 $y=e$ 处的值 $e$。故 $x\in Z_G$，即 $f^{-1}(Z_H)=Z_G$。再次用满射得到 $f(Z_G)=Z_H$。

---
