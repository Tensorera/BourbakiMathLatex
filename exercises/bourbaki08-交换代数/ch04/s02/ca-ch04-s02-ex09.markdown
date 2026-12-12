## 题面

**第 9 题**

设 A 是 Noether 环，m 是 A 的极大理想，M 是使 $\{0\}$ 在 M 中为 m-准素的 A-模。若 $\hat{A}$ 是 A 对于 m-进拓扑的 Hausdorff 完备化，证明典范映射 $M \to M \otimes_{A} \hat{A}$ 是双射（先用第 5 节命题 7 处理 M 有限生成的情形；在一般情形，把 M 看作它的有限生成子模的归纳极限）。

## 解答

若 $L\subseteq M$ 是有限生成子模，则若非零，它的伴随素理想只能为 $\mathfrak m$。因此有 $\mathfrak m^nL=0$ 对某个 $n$ 成立。由 Noether 环进完备化的离散商公式，$A/\mathfrak m^n\simeq\hat A/\mathfrak m^n\hat A$，所以
$$
L\otimes_A\hat A\simeq L\otimes_{A/\mathfrak m^n}(\hat A/\mathfrak m^n\hat A)\simeq L
$$
且逆于题定映射。零子模也如此。$M$ 是这些有限生成子模的过滤直极限，张量与之交换，将各典范同构取直极限即得。

---
