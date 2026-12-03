## 题面

设 (Mᵢ)ᵢ∈F 是一族 A-模。

a) 证明 $\mathrm{di}_{\mathbf{A}}(\prod \mathbf{M}_i) = \sup \mathrm{di}_{\mathbf{A}}(\mathbf{M}_i)$ 。

b) 若 A 是诺特的，证明 $\mathrm{di}_{\mathbf{A}}(\bigoplus \mathbf{M}_i) = \sup \mathrm{di}_{\mathbf{A}}(\mathbf{M}_i)$ 。

c) 若 $\mathrm{di}_{\mathbf{A}}(\bigoplus_{i\in E}\mathbf{M}_{i}) = \sup_{i\notin E}\mathrm{di}_{\mathbf{A}}(\mathbf{M}_{i})$ 对每个 A-模族 $(\mathbf{M}_i)_{i\in E}$ 成立，则 A 是诺特的（利用第 170 页习题 21）。

## 解答

**a)** 内射模的任意积内射，因一个延拓问题可逐坐标求解。模的积也正合。若所有 $M_i$ 的内射维数至多 $n$，把它们的长 $n$ 分解取积即得上界。各 $M_i$ 是积的直和项，故由 Ext 判据得反向界。

**b)** 在左诺特环上，内射模直和内射。事实上从左理想 $L$ 到直和的映射，在 $L$ 的有限生成元上的值都落于一个有限子和，故可在该子和内延拓到 $A$。由 Baer 判据得断言。将分解取直和，并用每个 $M_i$ 都是直和项，即得等式。

**c)** 右端指标按所给模族应读为 $i\in E$。若等式对所有族成立，则内射模直和内射。若有严格递增左理想列 $L_i$，令 $L=\bigcup_i L_i$，将每个 $A/L_i$ 嵌入一内射模 $J_i$。商映射的族给出 $L\to\bigoplus_i J_i$，因为对固定 $x\in L$，其像最终为零。若能延拓到 $A$，延拓对 $1$ 的值只涉及有限个坐标，所以在每个充分大的坐标上，整个 $L$ 的像都为零。该坐标上的核却是 $L_i\subsetneq L$，矛盾。

---
