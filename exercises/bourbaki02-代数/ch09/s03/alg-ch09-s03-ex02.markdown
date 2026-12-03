## 题面

设 $\Phi$ 是体 A 上有限维向量空间 E 上的 $\varepsilon$-埃尔米特半双线性型。

a) 证明：对 E 的每个向量子空间 M，有 $(\mathbf{M}^{\mathbf{0}})^{\mathbf{0}} = \mathbf{M} + \mathbf{E}^{\mathbf{0}}$ 且 $\dim M^{\mathbf{0}} + \dim M = \dim E + \dim (M \cap E^{\mathbf{0}})$。

b) 若 $M_{1}$、$M_{2}$ 是 E 的两个向量子空间，证明有 dim $(\mathbf{M}_{1} \cap \mathbf{M}_{2}^{0}) + \dim (\mathbf{M}_{2} + \mathbf{M}_{1}^{0}) = \dim \mathbf{E} + \dim (\mathbf{M}_{1} \cap \mathbf{E}^{0})$（考察 E 到 $E/E^{0}$ 的典范映射）。

## 解答

记 $R=E^0$。$\varepsilon$-Hermite 条件使左右根空间一致，商 $E/R$ 的诱导型非退化。

**a)** $M^0/R$ 是 $(M+R)/R$ 在商空间中的正交补。有限维非退化空间中，子空间的正交补余维等于其维数，且双正交等于原子空间（由伴随同构或 §1 习题 9 a)）。拉回即得 $M^{00}=M+R$。维数关系为 $\dim M^0-\dim R=\dim(E/R)-\dim((M+R)/R)$，整理得到题式。

**b)** 记 $T=M_2+M_1^0$，则 $R\subset T$，且
$$
T^0=M_2^0\cap(M_1+R)=(M_2^0\cap M_1)+R,
$$
因为 $R\subset M_2^0$。对 $T$ 应用 a)，得到 $\dim T+\dim T^0=\dim E+\dim R$。用上式展开 $\dim T^0$ 并消去 $\dim R$，即得所求。

---
