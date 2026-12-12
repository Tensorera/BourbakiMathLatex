## 题面

**第 7 题**

设 K 是域，$(v_{\iota})_{\iota \in I}$ 是 K 上满足第 3 节的条件 $(\mathrm{AK}_{\mathrm{I}})$ 与 $(\mathrm{AK}_{\mathrm{II}})$ 且满足下述条件的离散赋值族：对每个整数 r、每个由有理整数组成的族 $(n_{h})_{1 \leqslant h \leqslant r}$ 以及由 I 的互异元素组成的每个族 $(\iota_{h})_{1 \leqslant h \leqslant r}$ ，存在 $x \in K$ ，使 $v_{\iota_{h}}(x) = n_{h}$ 对 $1 \leqslant h \leqslant r$ 成立，且 $v_{\iota}(x) \geqslant 0$ 对 $\iota$ （异于诸 $\iota_{h}$ ）成立。证明诸 $v_{\iota}$ 的赋值环之交是一个 Krull 整环 A，其分式域是 K，且 $(v_{\iota})_{\iota \in I}$ 是 A 的本性赋值族。（先证 K 是 A 的分式域，从而 A 是 Krull 整环；再证对一切 $\iota \in I$ ，A 中由使 $v_{\iota}(x) > 0$ 的 x 组成的素理想必然高为 1，用反证法论证并利用第 4 节命题 6 的推论 2。）

## 解答

令 $V_\iota$ 为各赋值环、$A=\bigcap_\iota V_\iota$。对 $x\in K^\times$，只有有限多个 $\iota$ 使 $v_\iota(x)<0$。用给定近似条件选 $a$，在这些指标上取值 $-v_\iota(x)$，其余取非负值。于是 $a,ax\in A$，所以 $\operatorname{Frac}A=K$。三个 Krull 条件现已满足，故 $A$ 为 Krull 环。

固定 $\iota$，令 $\mathfrak p_\iota=\{a\in A:v_\iota(a)>0\}$，其中含 $0$。它是非零素理想，非零性由在 $\iota$ 上取值 $1$ 的近似元得到。显然 $A_{\mathfrak p_\iota}\subseteq V_\iota$。若 $x\in V_\iota\setminus0$，再次补偿各负值，同时额外要求 $v_\iota(a)=0$。则 $a\in A\setminus\mathfrak p_\iota$、$ax\in A$，故 $x\in A_{\mathfrak p_\iota}$。因此局部环恰为 $V_\iota$，是离散赋值环，$\mathfrak p_\iota$ 高为一，$v_\iota$ 本性。反过来此表示中的赋值已经包含全部本性赋值（第 4 节命题 6 推论 2）。

---
