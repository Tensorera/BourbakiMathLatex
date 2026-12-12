## 题面

**第 2 题**

设 A 为正则局部环，I 为 A 的理想，B 为环 A/I；假设 B 是 Macaulay 环。设 (L,p) 为 A-模 B 的极小投射分解；其长度为 $c = \text{ht}(I)$。

**a)** 设 $\mathrm{L}^*$ 为复形 $\operatorname{Homgr}_{\mathrm{A}}(\mathrm{L},\mathrm{A})$；证明有 $\mathrm{H}^{i}(\mathrm{L}^{*}) = 0$ 对 $i\neq c$ 成立，且 B-模 $\mathrm{H}^c (\mathrm{L}^*)$ 是对偶化的。

**b)** 证明下列条件等价：

**(i)** A 是 Gorenstein 环；

**(ii)** 复形 L 与 $L^{*}(-d)$ 同构；

**(iii)** $L_{c}$ 是秩为 1 的自由模。

## 解答

**a)** 以同调次数写 $L_i$，以余同调次数写 $L^i{}^*=\operatorname{Hom}_A(L_i,A)$。正则局部环 $A$ 是 Gorenstein，$B$ 是 Cohen–Macaulay，且余维为 $c$。对偶化模的 Ext 消失定理给
$$
H^i(L^*)=\operatorname{Ext}_A^i(B,A)=0\quad(i\ne c),
\qquad H^c(L^*)=\omega_B.
$$
后一断言也可从换环谱序列看出：$\operatorname{Ext}_B^j(k,\omega_B)\simeq\operatorname{Ext}_A^{j+c}(k,A)$，右侧恰在 $j=\dim B$ 时为一维。

**b)** (i) 应为「$B$ 是 Gorenstein」，复形移位应以长度 $c$ 为准。把 $L^*$ 的第 $c-i$ 项放到同调次数 $i$，适当加微分符号后得到 $\omega_B$ 的极小自由分解。因极小分解在同构意义下唯一，它与 $L$ 同构当且仅当 $\omega_B\simeq B$，亦即 $B$ Gorenstein。又 $\omega_B$ 的极小生成元数就是 $\operatorname{rank}_A L_c$。对偶化模忠实，故它循环当且仅当它同构于 $B$。这证得修正后的三项等价。原 (i) 由题设恒成立，但例如 $A=k[[x,y]]$、$B=A/(x,y)^2$ 的底座为二维，故此例 $\operatorname{rank} L_c=2$。

---
