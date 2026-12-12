## 题面

**第 27 题**

设 A 是诺特整闭局部环。此外假设 A 是 Nagata 环。设 x 是 A 的分式域 K 中不属于 A 的元素。设 B 是环 A[x]，且 p 是包含 x 的 B 的极大理想。置 I = xA ∩ A。

**a)** 设 X 是一个不定元，令 Q 为将 X 映到 x 的 A[X] 到 B 的同态的核。则 Q 由形如 aX - b 的多项式生成，其中 a 和 b 是 A 中满足 ax = b 的元素，并且 I = xA ∩ A 由这些多项式的常数项 b 生成。此外，A 到 B 的包含映射诱导出从 A/I 到 B/xB 的同构。

**b)** A 的理想 I 是除子理想。

**c)** $\operatorname{Ass}_{\mathbf{B}}(\mathbf{B}/x\mathbf{B})$ 不含嵌入素理想。

**d)** 设 q 是 $B_{p}$ 的素理想，且与 $B_{p}/xB_{p}$ 相关联。则 $q \cap A$ 与 A/I 相关联，且环 $A_{q \cap A}$ 和 $(\mathbf{B}_{\mathfrak{p}})_{q}$ 是离散赋值环。

**e)** $B_{p}/q$ 是 Nagata 环。（注意 $\mathrm{B}/(\mathrm{q} \cap \mathrm{B})$ 同构于 $\mathrm{A}/(\mathrm{q} \cap \mathrm{A})$。）

**f)** $B_{p}/q$ 的完备化是约化的。

**g)** $B_{p}$ 的完备化是约化的，且 $B_{p}$ 的整闭包是有限 $B_{p}$-代数。（使用习题 24。）

## 解答

**a)** 设 $K=\operatorname{Frac}A$。任意 $F\in Q$ 可在 $K[X]$ 中写为 $(X-x)G$。对每个高度 $1$ 赋值 $v_q$，令多项式的值为各系数值的最小值。Gauss 公式给出 $v_q(F)=\min(0,v_q(x))+v_q(G)$。因 $F\in A[X]$，$G$ 的每个系数 $c$ 同时满足 $v_q(c)\ge0$ 和 $v_q(cx)\ge0$。取所有 $q$，由正规 Noether 整环的 Krull 交式，$c,cx\in A$。于是 $Q$ 由题述一次项生成。把 $X$ 置零，所得常数项理想恰为所有 $cx\in A$（$c\in A$）所生成的 $I=A\cap xA$，且得 $A/I\simeq B/xB$。

**b)** $I$ 已是两个主分式理想的交，因而为除子理想。

**c)** 更具体地，$I=\bigcap_{v_q(x)>0}q^{(v_q(x))}$，由 Krull 赋值逐项验证，且交有限。每一项为高度 $1$ 素理想的准素理想，所以 $\operatorname{Ass}_A(A/I)$ 只含高度 $1$ 素理想。于是通过 a) 的同构，$\operatorname{Ass}_B(B/xB)$ 不含嵌入素理想。

**d)** 相关素理想局部化的公式与 a) 给出 $q\cap A\in\operatorname{Ass}_A(A/I)$。它是某个高度 $1$ 素理想 $r$，且 $v_r(x)>0$。于是 $x\in A_r$，故 $(A\setminus r)^{-1}B=A_r$，在题述关联素理想处再局部化仍是同一个域的离散赋值环 $A_r$。因而题述两个局部环均为 DVR。

**e)** $q$ 含 $x$，通过 a) 的商同构，$B/(q\cap B)\simeq A/r$。再局部化得到 $B_{\mathfrak p}/q$；Nagata 性由取商和局部化保持。

**f)** $B_{\mathfrak p}/q$ 既约且 Nagata，所以由 §4 第 4 号定理 3 的推论，其完备化既约。

**g)** 记 $R=B_{\mathfrak p}$。其 $x$ 是非零因子，c) 给出所需关联素理想条件，d) 给出正则性。由 f) 及 $\widehat{R/q}=\widehat R/q\widehat R$，$\kappa(q)\otimes_R\widehat R$ 是既约环的局部化，故既约。应用习题 24 中非零因子的情形可知 $\widehat R$ 既约。§4 第 2 号关于既约完备化的推论给出 $R$ 的整闭包有限。

---
