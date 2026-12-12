## 题面

**第 17 题** ¶

设 A 是一个环，P 是一个忠实的有限生成投射 A-模。

**(a)** 证明 A-代数 $\mathbf{B} = \operatorname{End}_{\mathbf{A}}(\mathbf{P})$ 是一个 Azumaya 代数。（首先注意 A-模 B 同构于 $\mathbf{P} \otimes_{\mathbf{A}} \mathbf{P}^*$ ，因而是有限表示的，然后利用 §2 第 7 节命题 19。）

**(b)** 证明 P 是一个左投射 B-模（利用定理 1 (d) 及 §3 习题 8 (c)）。

**(c)** 设 $\mathbf{P}'$ 是另一个忠实的有限生成投射 A-模。证明 $\mathbf{P} \otimes_{\mathbf{A}} \mathbf{P}'$ 是一个忠实的有限生成投射 A-模，且 $\operatorname{End}_{\mathbf{A}}(\mathbf{P} \otimes_{\mathbf{A}} \mathbf{P}')$ 典范地等同于 $\operatorname{End}_{\mathbf{A}}(\mathbf{P}) \otimes_{\mathbf{A}} \operatorname{End}_{\mathbf{A}}(\mathbf{P}')$ （利用定理 1 (e)、§ 2 第 7 节命题 18 与 19，以及 § 3 第 3 节定理 1）。考察 $\mathbf{P}'$ 的秩为 1 的情形。

## 解答

**(a)** 由有限投射对偶公式，$B=\operatorname{End}_A(P)\simeq P\otimes_A P^*$ 为有限投射模。$P$ 忠实且有限生成，故其支撑为全谱，各局部自由秩均正。因此 $B$ 各局部秩为正平方数，作为平坦模也忠实平坦。每个极大理想处的纤维是正阶全矩阵代数，单中心。由第 14 题，$B$ 是 Azumaya。

**(b)** $P$ 的配对值 $f(x)$（$x\in P,f\in P^*$）生成单位理想，因为任一极大理想处 $P$ 自由正秩，局部配对可取值 $1$。故可选有限组 $(x_i,f_i)$ 使 $\sum_i f_i(x_i)=1$。映射 $B^r\to P$ 将 $(T_i)$ 送到 $\sum_i T_i(x_i)$，有 $B$-线性截面 $x\mapsto(x\otimes f_i)_i$，其中 $x\otimes f_i$ 是算子 $y\mapsto f_i(y)x$。复合恰返回 $x$，所以 $P$ 是有限生成投射左 $B$-模。

**(c)** 两个有限投射模的张量有限投射，且局部秩为两个正秩的积，故忠实。对偶公式 $(P\otimes P')^*\simeq P^*\otimes (P')^*$ 及有限投射的 End 公式表明，自然映射
$$
\operatorname{End}_A(P)\otimes_A\operatorname{End}_A(P')
  \longrightarrow\operatorname{End}_A(P\otimes_A P')
$$
是同构；它保乘法可在纯张量上看出。若 $P'$ 秩一，其 End 典范为 $A$（第 9 题），所以 $u\mapsto u\otimes1$ 给 $\operatorname{End}_A(P)\simeq\operatorname{End}_A(P\otimes P')$。

---
