## 题面

**第 10 题**

设 A 为 Noether 环，M, P, T 为 A-模；假设 M 是有限生成的，T 的内射维数有限，且模 $\operatorname{Ext}_{\mathrm{A}}^{i}(\mathrm{M},\mathrm{P})$ 与 $\operatorname{Ext}_{\mathrm{A}}^{i}(\mathrm{P},\mathrm{T})$ 对 i > 0 均为零。证明典范同态 $\mathrm{M}\otimes_{\mathrm{A}}\mathrm{Hom}_{\mathrm{A}}(\mathrm{P},\mathrm{T})\to\mathrm{Hom}_{\mathrm{A}}(\mathrm{Hom}_{\mathrm{A}}(\mathrm{M},\mathrm{P}),\mathrm{T})$（它把 $m\otimes h$ 映为同态 $u\mapsto h(u(m))$）是同构（按命题 6 的证明方式论证，把 J 换成 T 的一个内射分解）。

## 解答

取 $M$ 的有限秩自由分解 $F$，及 $T$ 的有界内射分解 $I$。有限自由性给逐项自然识别
$$
F_i\otimes_A\operatorname{Hom}_A(P,I^j)
\simeq \operatorname{Hom}_A(\operatorname{Hom}_A(F_i,P),I^j),
$$
它送 $m\otimes h$ 到 $u\mapsto h(u(m))$，取总复形时采用通常的 Hom 符号。每条总次数只有有限个 $I$ 项。因 $\operatorname{Ext}^{>0}(P,T)=0$，$\operatorname{Hom}(P,I)$ 代表 $\operatorname{Hom}(P,T)$，所以左总复形零次同调为 $M\otimes\operatorname{Hom}(P,T)$。因 $\operatorname{Ext}^{>0}(M,P)=0$，$\operatorname{Hom}(F,P)$ 代表 $\operatorname{Hom}(M,P)$，而 $I$ 有界内射，故右总复形零次同调为 $\operatorname{Hom}(\operatorname{Hom}(M,P),T)$。上述逐项识别诱导的正是题给映射，故为同构。

---
