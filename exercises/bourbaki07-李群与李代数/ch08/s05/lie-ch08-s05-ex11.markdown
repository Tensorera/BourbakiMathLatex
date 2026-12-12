## 题面

**第 11 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

按第2节的记号，假设 $k$ 是非离散且局部紧的，因而同构于 $\mathbf{R}$、$\mathbf{C}$ 或 $\mathbf{Q}_p$ 的有限扩张（《交换代数》，第VI章§9第3节）。对所有 $n \geq 1$，商 $k^* / k^{*n}$ 是有限的（超度量情形参见~《交换代数》第VI章§9的习题3）。推出商 $T_Q / \text{Im}(T_P)$ 和 $\text{Aut}(\mathfrak{g}) / \text{Aut}_e(\mathfrak{g})$ 是有限的。

当 $k = \mathbf{R}$ 时，证明 $\mathrm{T_Q / Im(T_P)}$ 同构于 $\mathbf{F}_{2}$-向量空间 $(\mathrm{Q} \cap 2\mathrm{P}) / 2\mathrm{Q}$ 的对偶。当 $k = \mathbf{C}$ 时，有 $\mathrm{T_Q = Im(T_P)}$；这是李群 $\operatorname{Aut}(\mathfrak{g})$ 中李代数为 $\mathfrak{h}$ 的整子群。

## 解答

取 Smith 标准形 $Q=\bigoplus_i\mathbf Z d_i p_i\subset P=\bigoplus_i\mathbf Z p_i$。限制映射的余群是 $\prod_i k^\times/(k^\times)^{d_i}$。实数域情形每个因子至多二阶，复数域情形各因子都平凡。非阿基米德情形，离散赋值部分的余群是 $\mathbf Z/d_i\mathbf Z$。单位群紧，且在充分小的主单位群上 $p$ 进对数把取 $d_i$ 次幂化为乘 $d_i$，其像包含零的开邻域。故单位部分的余群也有限。由 §5 命题 6 和 §7 习题 26(d)，整个自同构余群还只多出有限的图自同构商。

对 $\mathbf R$ 取符号，限制映射剩下 $P/2P$ 与 $Q/2Q$ 的对偶之间的映射，正数部分由实对数保证满射。其余群为 $Q/2Q\to P/2P$ 的核的对偶，即题中的对偶。对 $\mathbf C$，$f(T_Q)$ 是连通复环面，其切空间由 $(d\chi)(\alpha)=\alpha(H)$ 与 $\operatorname{ad}\mathfrak h$ 识别。连通整子群由李代数唯一确定。

---
