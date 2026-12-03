## 题面

设 A 是一个交换环，P 是一个忠实的、投射的且有限生成的 A-模。

a) 证明 A-代数 $\mathrm{S} = \operatorname{End}_{\mathrm{A}}(\mathrm{P})$ 是一个 Azumaya 代数。

b) 证明左 S-模 P 是投射的。

c) 设 $P'$ 是第二个忠实的、投射的且有限生成的 A-模。证明 A-模 $P \otimes_{A} P'$ 是忠实的、投射的且有限生成的，且代数 $\text{End}_{\text{A}}(\text{P} \otimes_{\text{A}} \text{P}')$ 可典范地与代数 $\text{End}_{\text{A}}(\text{P}) \otimes_{\text{A}} \text{End}_{\text{A}}(\text{P}')$ 等同。

## 解答

**(a)** 对有限生成投射模，$S=\operatorname{End}_A(P)\simeq P\otimes_A P^*$ 作为 $A$ 模有限生成投射。由于 $P$ 忠实且有限生成，它在各极大理想纤维都非零。$S$ 的相应纤维是该非零空间的全矩阵环，所以中央单，其非零性也说明 $S$ 忠实。第 8 题 (iv) 遂说明 $S$ 为 Azumaya。

**(b)** $P$ 的迹理想（各 $f(p)$ 所生成，$f\in P^*$、$p\in P$）在每个极大理想局部化后为整个环，因为 $P$ 在该处为正秩自由模。因此迹理想等于 $A$，可取有限组 $f_i,p_i$ 使 $\sum_i f_i(p_i)=1$。映射
$$
S^r\longrightarrow P,\quad (T_i)\longmapsto\sum_iT_i(p_i)
$$
有一个左 $S$ 线性截面，将 $p$ 送到秩一算子 $x\mapsto p f_i(x)$ 所成的元组。复合在 $p$ 上为 $\sum_i p f_i(p_i)=p$。故 $P$ 是有限自由左 $S$ 模的直和因子，因而投射。

**(c)** 两个有限生成投射模的张量积仍有限生成投射，且其极大理想纤维是两个非零空间的张量积，故忠实。由有限投射模的对偶公式 $(P\otimes_A P')^*\simeq P^*\otimes_A(P')^*$ 以及 $\operatorname{End}_A(P)\simeq P\otimes_A P^*$，重排张量因子即给出所需的 $A$ 线性同构。它在纯张量上令 $u\otimes u'$ 作用为 $p\otimes p'\mapsto u(p)\otimes u'(p')$，因此保持乘法，是代数同构。

---
