## 题面

**第 9 题**

令 A 为环，p 为 A 的素理想，M 为有限生成 A-模。证明有：

$$
\dim_ {\mathbf {A} _ {\mathfrak {p}}} (\mathbf {M} _ {\mathfrak {p}}) + \dim_ {\mathbf {A} / \mathfrak {p}} (\mathbf {M} / \mathfrak {p} \mathbf {M}) \leqslant \dim_ {\mathbf {A}} (\mathbf {M}).
$$

## 解答

设 $S=\operatorname{Supp}_A M=V(\operatorname{Ann}M)$。由局部化，$\operatorname{Supp}_{A_{\mathfrak p}} M_{\mathfrak p}$ 对应 $S$ 中包含于 $\mathfrak p$ 的素理想；由有限生成性和局部 Nakayama 引理，$\operatorname{Supp}_{A/\mathfrak p}(M/\mathfrak pM)$ 对应 $S$ 中包含 $\mathfrak p$ 的素理想。若 $M_{\mathfrak p}=0$，第一项为空支撑，按零模约定不产生正下界。否则 $\mathfrak p\in S$，取在它以下及以上的任意有限素链。可分别在末端及首端加入 $\mathfrak p$（如果尚未包含），然后在 $\mathfrak p$ 接合成为 $S$ 中的一条链，长度至少为原二链的长度之和。取所有链的长度的上确界即得，包括无穷情形。

---
