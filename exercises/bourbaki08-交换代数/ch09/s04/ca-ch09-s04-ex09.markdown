## 题面

**第 9 题**

设 A 是一个诺特整环，K 是其分式域，E 是 K 的有限扩张，且 $\overline{\mathbf{A}}$ 是 A 在 E 中的整闭包。

**a)** 若 A 是带有完备化 $\hat{\mathbf{A}}$ 的局部环，则 $(\hat{\mathbf{A}} \otimes_{\mathbf{A}} \overline{\mathbf{A}})_{\mathrm{red}}$ 是有限 $\hat{\mathbf{A}}$-代数 $^{1}$（将情形化归到 $\mathbf{K} = \mathbf{E}$ 的情形。利用 III，§ 3，第 4 号，定理 3 的推论 2，证明 A 的非零元素在 $\hat{\mathbf{A}}_{\mathrm{red}}$ 中都不是零因子。然后证明存在一个 $\hat{\mathbf{A}}_{\mathrm{red}}$-单射同态，从 $(\hat{\mathbf{A}} \otimes_{\mathbf{A}} \overline{\mathbf{A}})_{\mathrm{red}}$ 到 $\hat{\mathbf{A}}_{\mathrm{red}}$ 的总分式环中。结论。）

**b)** 对于 A 的每个素理想 p，$\kappa(p)$-代数 $(\overline{A} \otimes_A \kappa(p))_{\text{red}}$ 是有限的。（将情形化归到 A 是以 p 为极大理想的局部环的情形。然后注意到 $(\overline{A} \otimes_A \kappa(p))_{\text{red}}$ 是 $(\overline{A} \otimes_A \hat{A})_{\text{red}} \otimes \kappa(p).)$ 的一个商。）

## 解答

**a)** 可先把 $E$ 换成一个在 $E$ 中有限于 $A$ 且分式域为 $E$ 的子代数 $D$ 的分式域，并以 $D$ 为基环。同一个整闭包仍适用。$D$ 半局部，$\widehat A\otimes_A D$ 为其半局部完备化，等于各极大理想处的完备化的有限积，并在 $\widehat A$ 上有限。分别对这些局部化应用已知 $E=K$ 情形，再取积，就足以得到一般情形。

现设 $E=K$，写 $S=A\setminus0$、$R=\widehat A_{\rm red}$。平坦性使 $S$ 在 $\widehat A$ 中由非零因子构成；它们避开极小素理想，故在 $R$ 中仍为非零因子。又平坦性给出 $\widehat A\otimes_A\overline A\hookrightarrow S^{-1}\widehat A$。合成到 $S^{-1}R$ 后，核恰为源的幂零元理想：如果元素的像落入局部化的幂零元理想，它在 $S^{-1}\widehat A$ 中幂零，原单射便说明它已幂零。故约化后的环嵌入 $S^{-1}R$，也嵌入 $R$ 的总分式环，且它在 $R$ 上整。$R$ 是既约完备 Noether 局部环，故其总分式环中的整闭包有限（对有限个极小素商用 §4 定理 2）。所求环为这一有限模的子模，故也有限。

**b)** 先局部化于 $\mathfrak p$，整闭包可与局部化交换。完备化不改变剩余域。再对 $\widehat A\otimes_A\overline A$ 取剩余纤维并约化，其结果是先约化该张量环、再取纤维所得环的商，因为幂零元都映为幂零元。由 a)，这个商在 $\kappa(\mathfrak p)$ 上有限。

---
