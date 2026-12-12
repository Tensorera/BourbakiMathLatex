## 题面

**第 4 题**

第 7 节的约定除非另有说明均有效。

设 g 为李代数，a 为 g 的次不变子代数，$\mathfrak{r}(a)$ 为 a 的根基，$\rho$ 为 a 的有限维表示。$\rho$ 容许到 g 的有限维扩张的充分必要条件是 $\mathcal{D}_{\mathfrak{g}} \cap \mathfrak{r}(a)$ 包含在 $\rho$ 的最大幂零性理想中。（为证充分性，如下进行：设 $g = g_{0} \supset g_{1} \supset \cdots \supset g_{k} = a$ 为 g 的具有第 6 节练习 11 (b) 中诸性质的合成列。用归纳法证明存在扩张 $\rho_{i}$（$\rho$ 到 $g_{0}$ 的扩张），其最大幂零性理想包含 $\mathcal{D}_{\mathfrak{g}} \cap \mathfrak{r}(g_{i})$。在第 6 节练习 11 (b) 的记号下，由 $\rho_{i+1}$ 到 $\rho_{i}$ 的过渡由定理 1 得出：当 $b_{i}$ 单，或当 $b_{i}$ 为 1 维且

$$
\mathscr {D} \mathfrak {g} \cap \mathfrak {r} (\mathfrak {g} _ {i + 1}) = \mathscr {D} \mathfrak {g} \cap \mathfrak {r} (\mathfrak {g} _ {i}).
$$

时成立。当 $\mathcal{D}\mathfrak{g} \cap \mathfrak{r}(\mathfrak{g}_{i+1}) \neq \mathcal{D}\mathfrak{g} \cap \mathfrak{r}(\mathfrak{g}_i)$ 时，可设 $\mathfrak{h}_i \subset \mathcal{D}\mathfrak{g} \cap \mathfrak{r}(\mathfrak{g}_i)$。于是 $\mathfrak{r}(\mathfrak{g}_i) = \mathfrak{r}(\mathfrak{g}) \cap \mathfrak{g}_i$（第 5 节练习 10），从而可应用定理 1。）

## 解答

设 $\mathfrak a$ 在 $\mathfrak g$ 中次不变，写 $\mathfrak r_i=\mathfrak r(\mathfrak g_i)$，并令 $A_i=[\mathfrak g,\mathfrak g]\cap\mathfrak r_i$。

必要性：§5 第 10 题给 $\mathfrak r(\mathfrak a)=\mathfrak a\cap\mathfrak r(\mathfrak g)$，故 $A_k\subseteq[\mathfrak g,\mathfrak g]\cap\mathfrak r(\mathfrak g)$。由 §5 定理 1，此理想在任何有限维 $\mathfrak g$-表示上由幂零算子作用。若原模嵌入该表示的限制，结论对原模也成立；而 $A_k$ 是 $\mathfrak a$ 的理想，因而包含在其表示的最大幂零性理想中。

充分性：用 §6 第 11 题（b）的链，设 $\rho_{i+1}$ 已定义且其最大幂零性理想包含 $A_{i+1}$。写 $\mathfrak g_i=\mathfrak g_{i+1}\oplus\mathfrak b_i$。若 $\mathfrak b_i$ 单，题给构造保证 $[\mathfrak b_i,\mathfrak g_{i+1}]\subseteq\mathfrak r_{i+1}$，而且 $\mathfrak r_i\subseteq\mathfrak g_{i+1}$（它在单商的像可解），所以 $A_i=A_{i+1}$。若 $\mathfrak b_i$ 是根基中的一维子代数，则括号落在 $\mathfrak r_i\cap\mathfrak g_{i+1}=\mathfrak r_{i+1}$。两种情形的括号都在 $[\mathfrak g,\mathfrak g]$ 内，故落在 $A_{i+1}$，Zassenhaus 扩张定理适用，且扩张保留先前最大幂零性理想。

若 $A_i\ne A_{i+1}$，则只可能是余维一情形，且可改取 $\mathfrak b_i$ 为 $A_i$ 内补于 $\mathfrak g_{i+1}$ 的直线。因为 $\mathfrak r_i=\mathfrak r(\mathfrak g)\cap\mathfrak g_i$（§5 第 10 题），这条直线位于 $[\mathfrak g,\mathfrak g]\cap\mathfrak r(\mathfrak g)$。该理想的元素在 $\mathfrak g$ 上的伴随作用幂零，限制于 $\mathfrak g_{i+1}$ 仍幂零。故用同一定理的加强部分，令新表示的最大幂零性理想额外包含 $\mathfrak b_i$，于是包含 $A_i=A_{i+1}+\mathfrak b_i$。从 $\rho_k=\rho$ 逐步进行至 $i=0$，得所求有限维扩张。

---
