## 题面

**第 2 题** \*

设 A 为整闭 Noether 整环，E、F 为两个有限生成 A-模。假设 E 是无扭的，$\mathrm{Hom}_{\mathrm{A}}(\mathrm{E},\mathrm{F})$ 是自反的，且 $\mathrm{Ext}_{\mathrm{A}}^{1}(\mathrm{E},\mathrm{F}) = 0$。证明 F 是自反的。（先证明 F 是无扭的；若 $\mathrm{T} = \mathrm{F}^{**}/c_{\mathrm{F}}(\mathrm{F})$，利用正合列以两种方式计算 $\mathrm{Ass}(\mathrm{Hom}_{\mathrm{A}}(\mathrm{E},\mathrm{T}))$：

$$
0 \rightarrow \operatorname{Hom} (\mathrm{E}, \mathrm{F}) \rightarrow \operatorname{Hom} (\mathrm{E}, \mathrm{F} ^ {* *}) \rightarrow \operatorname{Hom} (\mathrm{E}, \mathrm{T}) \rightarrow 0
$$

以及第 IV 章 § 1 第 4 节的命题 10。） *

## 解答

结论需要 $E\ne0$。若 $E=0$，两条 Hom 和 Ext 的条件总成立，而例如取 $A=k[X]$、$F=A/(X)$ 即得反例。以下假设 $E\ne0$，其秩于是为正。

对任一有限生成模 $G$，有 $\operatorname{Ass}\operatorname{Hom}_A(E,G)=\operatorname{Ass}G$。包含于右侧可由将 $\operatorname{Hom}_A(E,G)$ 嵌入某个有限直和 $G^n$ 得到。反向，若 $A/\mathfrak p$ 嵌入 $G$，则 $\operatorname{Hom}_A(E,A/\mathfrak p)$ 局部化到 $\mathfrak p$ 后非零：$E_{\mathfrak p}/\mathfrak p E_{\mathfrak p}\ne0$，可映到剩余域。这个 Hom 模是 $A/\mathfrak p$ 上无挠的，因此 $\mathfrak p$ 是它的伴随素理想。这说明若 $F$ 有非零挠子模，则 $\operatorname{Hom}_A(E,F)$ 也有挠，与假设矛盾。故 $F$ 无挠。

令 $T=F^{**}/F$。在高度一素理想处，$F$ 已经自由，故 $T$ 只有余维至少二的支集。由 $\operatorname{Ext}^1_A(E,F)=0$ 得到题给的短正合列。前两个 Hom 模均自反。对第二个，这是因为 $\operatorname{Hom}_A(E,F^{**})$ 在泛域上的线性映射中，恰是其高度一局部化的交：一个映射若局部都把 $E_{\mathfrak p}$ 映入 $(F^{**})_{\mathfrak p}$，就把 $E$ 映入这些局部格的交 $F^{**}$。在高度至少二的 $\mathfrak p$ 处，非零自反模的深度至少二。由深度引理，商 $\operatorname{Hom}_A(E,T)_{\mathfrak p}$ 若非零则深度至少一，故这样的 $\mathfrak p$ 不能是伴随素理想。商的支集又在余维至少二处，因此它没有伴随素理想，只能为零。上面的伴随素理想等式给出 $T=0$，即 $F$ 自反。

---
