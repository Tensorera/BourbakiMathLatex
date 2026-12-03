## 题面

设 A 是一个环，G 是一个用加法记号表示的交换群。映射 $T: A \to G$ 称为迹型的，若它是一个加群同态并且对 A 中的所有 a, b 有 $T(ab) = T(ba)$。

a) 设 $T : A \to G$ 是一个迹型映射，P 是一个投射的且有限生成的右 A-模。证明存在唯一的迹型映射 $\mathrm{T}_{\mathrm{P}} : \mathrm{End}_{\mathrm{A}}(\mathrm{P} \oplus \mathrm{A}_{d}) \to \mathrm{G}$，它在 $\mathrm{A} = \mathrm{End}_{\mathrm{A}}(\mathrm{A}_{d})$ 上的限制为 T。

b) 设 A 与 B 是森田等价的环，G 是一个交换群。构造从 A 到 G 的迹型映射与从 B 到 G 的迹型映射之间的一个双射对应。

## 解答

先证明一个满幂等元公式。若 $e$ 是环 $R$ 的满幂等元，写 $1=\sum_i x_i y_i$，其中 $x_i\in Re,y_i\in eR$。对 $eRe$ 上的迹型映射 $T$，定义
$$
\widetilde T(r)=\sum_i T(y_i r x_i).
$$
插入一次 $1=\sum_j x_jy_j$ 并使用 $T(ab)=T(ba)$ 可得
$$
\widetilde T(rs)=\sum_{i,j}T((y_i r x_j)(y_j s x_i))
=\sum_{i,j}T((y_j s x_i)(y_i r x_j))=\widetilde T(sr).
$$
若 $r\in eRe$，则在角环中交换因子给出 $\sum_i T((y_i e)r(e x_i))=T(r)$。若已有一个迹型延拓，由 $\widetilde T(r)=\sum_i\widetilde T(r x_i y_i)$ 交换因子也必须得到上述公式，所以延拓唯一。

**a)** 令 $R=\operatorname{End}_A(P\oplus A_d)$，$e$ 为正则模分量的幂等元。$P$ 投射且有限生成，故恒等映射通过有限个 $A_d$ 因子的直和分解，说明 $e$ 为满幂等元。$eRe$ 由左乘识别为 $A$。应用公式即为所求。

**b)** 对森田等价选择右 $A$-模的投射有限生成生成模 $P$，使 $\operatorname{End}_A(P)\simeq B$。在 $R=\operatorname{End}_A(P\oplus A_d)$ 中，两分量的幂等元都满。一个用 $P$ 的投射有限生成性，另一个用其生成性。上面的公式给出 $R$ 上迹型映射分别向这两个角环的限制双射。取其中一个的逆再复合另一个即给出所求双射。

---
