## 题面

**第 24 题**

设 A 是半局部诺特环，$\hat{\mathbf{A}}$ 是其完备化，$x$ 是 A 的根基中的非零元素。我们假设 $\mathrm{Ass}_{\mathbf{A}}(\mathbf{A}/x\mathbf{A})$ 不含嵌入素理想，并且对于每个 $\mathfrak{p} \in \mathrm{Ass}_{\mathbf{A}}(\mathbf{A}/x\mathbf{A})$，环 $\mathbf{A}_{\mathfrak{p}}$ 是正则的，且环 $\kappa(\mathfrak{p}) \otimes_{\mathbf{A}} \hat{\mathbf{A}}$ 是约化的。则 $\hat{\mathbf{A}}$ 是约化的。（理由同 § 4 第 4 号定理 3 中 (i) $\Rightarrow$ (ii) 的证明。）

## 解答

按所写假设，仅要求 $x\ne0$，断言不成立。令 $A=k[[X,Y]]/(X^2,XY)$，取 $x$ 为 $X$ 的非零类。此环已经完备，$x$ 属于其极大理想。$A/xA=k[[Y]]$ 的唯一相关素理想在 $A$ 中为 $(x)$，无嵌入素理想。局部化在 $(x)$ 时 $Y$ 可逆，故 $x=0$，该局部环为 $k((Y))$，是正则环；$\kappa((x))\otimes_A\widehat A=\kappa((x))$ 也既约。但 $x$ 是 $\widehat A=A$ 中的非零平方零元。

若加上 $x$ 为非零因子，题示的证明可用。记 $B=\widehat A$。平坦性使 $x$ 在 $B$ 中仍为非零因子。取 $P\in\operatorname{Ass}_B B$，以及包含 $P+xB$ 的一个极小素理想 $Q$（$x$ 在 Jacobson 根基中）。§4 第 3 号引理 3 给出 $Q\in\operatorname{Ass}_B(B/xB)$，故 $q=Q\cap A\in\operatorname{Ass}_A(A/xA)$。无嵌入素理想和主理想定理给出 $\operatorname{ht}(q)=1$，于是 $A_q$ 正则且为 DVR。$B_Q$ 在 $A_q$ 上平坦，模 $A_q$ 单值化元后是题定既约纤维的局部化。故 $B_Q$ 既约：若有非零幂零元，可按单值化元除到其像模该元非零（Krull 交定理及平坦性），产生模该元的非零幂零元，矛盾。于是 $B_P$ 既约；对全部相关素理想应用局部化的单射检测，得 $B$ 既约。

---
