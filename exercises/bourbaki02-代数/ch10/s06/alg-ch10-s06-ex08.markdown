## 题面

设F为自由群，R为F的正规子群，且G = F/R。证明群H₂(G, Z)同构于((F, F) ∩ R)/(F, R)（利用第179页练习3）。

## 解答

置 $S=\mathbb Z[F]$、$T=\mathbb Z[R]$、$B=\mathbb Z[G]$，以 $J$ 表示 $S\to B$ 的核，以 $I_F,I_R,I_G$ 表示增广理想。$S$ 在左 $T$ 上自由，按陪集分解可见 $J=I_R S$，且乘法给 $I_R\otimes_T S\simeq J$。故
$$
J/JI_F\simeq I_R/I_R^2\simeq R_{\rm ab}.
$$
此同构把 $r$ 的类送到 $r-1$，$F$ 的左作用是共轭，因为 $f(r-1)=(frf^{-1}-1)f$，右乘 $f$ 在模 $JI_F$ 后等同于恒等。

用 $0\to J\to S\to B\to0$ 计算 Tor 给出 $\operatorname{Tor}_1^S(B,\mathbb Z)=J/JI_F$；而用 $0\to I_F\to S\to\mathbb Z\to0$ 的自由分解则给出
$$
0\to\operatorname{Tor}_1^S(B,\mathbb Z)\longrightarrow B\otimes_S I_F
\longrightarrow I_G\to0.
$$
这两个识别下，$r-1$ 的像是 $1\otimes(r-1)$。例如在双分解比较中从 $J\otimes_S S\to S\otimes_S S$ 的元素 $r-1$ 计算边界，另一方向的提升正是同一元素在 $S\otimes_S I_F$ 中的代表。

$B\otimes_S I_F$ 是自由左 $B$-模。用 $\mathbb Z\otimes_B-$ 的长列，及增广理想的移位同构，得
$$
H_2(G,\mathbb Z)=\operatorname{Tor}_1^B(\mathbb Z,I_G)
\simeq\ker\bigl(\mathbb Z\otimes_B R_{\rm ab}
\longrightarrow \mathbb Z\otimes_S I_F\bigr).
$$
在共轭余不变元 $\mathbb Z\otimes_B R_{\rm ab}=R/[F,R]$ 及 $\mathbb Z\otimes_S I_F=F_{\rm ab}$ 的识别下，该映射由 $R\subseteq F$ 诱导，所以其核为 $(R\cap[F,F])/[F,R]$。

---
