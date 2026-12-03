## 题面

设 A 是一个 $k$-代数，$\mathfrak{a}$ 是 A 的一个左理想；我们把 $\mathfrak{a}$ 视为一个 $k$-代数。证明我们有 $\Re(A) \cap \mathfrak{a} \subset \Re(\mathfrak{a})$（应用 VIII, 第 441 页，命题 7），并且当 $\mathfrak{a}$ 是双边理想时有等式（注意 A 上的每个单伪模在 $\mathfrak{a}$ 上是单的或被 $\mathfrak{a}$ 零化）。给出一个左理想 $\mathfrak{a}$ 的例子，使得 $\Re(A) \cap \mathfrak{a} \neq \Re(\mathfrak{a})$（取 A 为一个矩阵代数）。

## 解答

用 $\widetilde A$ 表示添幺环。若 $x\in J(\widetilde A)\cap\mathfrak a$，对于添幺后的 $\mathfrak a$ 中每个 $y$，元 $yx$ 属于 $\mathfrak a$，并且 $1-yx$ 在 $\widetilde A$ 可逆。其逆满足 $(1-yx)^{-1}-1=(1-yx)^{-1}yx\in\mathfrak a$，因为 $\mathfrak a$ 是左理想。因此它也在添幺后的 $\mathfrak a$ 可逆，根判据给 $x\in\operatorname{rad}(\mathfrak a)$。

若 $\mathfrak a$ 双边，任取单 $A$-伪模 $S$。若 $\mathfrak a S\ne0$，则 $\mathfrak a S=S$。对 $s\ne0$，由 $S=\widetilde A s$ 和 $\mathfrak a\widetilde A=\mathfrak a$ 得 $\mathfrak a s=S$，所以在 $\mathfrak a$ 上仍单。若 $\mathfrak a S=0$ 则自然被它零化。故 $\operatorname{rad}(\mathfrak a)$ 被每个单 $A$-伪模零化，包含于 $\operatorname{rad}A$，得等号。

反例取 $A=\mathbf M_2(k)$，$\mathfrak a$ 为只留第一列的左理想。它的子空间 $ke_{21}$ 是作为代数的非零平方零双边理想，属于 $\operatorname{rad}(\mathfrak a)$，而 $\operatorname{rad}A=0$。

---
