## 题面

**第 4 题**

设 A 为维数 $d$ 的局部 Macaulay 环；设 $\Omega$ 为一个有限生成的 A-模，其内射维数有限、深度为 $d$，且使典范同态 $\mathrm{A} \to \mathrm{End}_{\mathrm{A}}(\Omega)$ 是双射。证明 $\Lambda$-模 $\Omega$ 是对偶化的（对 $d$ 作归纳，并由 § 3 习题 7 推出：对每个 $\Omega$-正则的元素 $x$（属于 $\mathfrak{m}_{\mathrm{A}}$），典范同态 $\mathrm{A}/x\mathrm{A} \to \mathrm{End}_{\mathrm{A}/x\mathrm{A}}(\Omega/x\Omega)$ 是双射）。

## 解答

若 $d=0$，Bass 公式给 $\Omega$ 内射，所以 $\Omega\simeq E_A(k)^r$。又 $\operatorname{End}_A(E_A(k))=A$，比较 $\operatorname{End}_A(\Omega)$ 与 $A$ 的长度得 $r^2=1$，故 $\Omega$ 是对偶化模。

设 $d>0$。§3 习题 7 给 $\operatorname{Ext}_A^{>0}(\Omega,\Omega)=0$。取 $\mathfrak m_A$ 中的一个 $\Omega$-正则元 $x$。$\Omega$ 忠实，故 $xa=0$ 蕴涵 $a\Omega=0$ 再蕴涵 $a=0$，所以 $x$ 也在 $A$ 上正则。对 $0\to\Omega\xrightarrow{x}\Omega\to\overline\Omega\to0$ 用 $\operatorname{Hom}_A(\Omega,-)$，得到
$$
\operatorname{End}_{A/xA}(\overline\Omega)
  =\operatorname{Hom}_A(\Omega,\overline\Omega)\simeq A/xA
$$
且同构由倍乘给出。对任何 $A/xA$-模 $U$，换环给
$\operatorname{Ext}_{A/xA}^i(U,\overline\Omega)\simeq\operatorname{Ext}_A^{i+1}(U,\Omega)$，因为 $\operatorname{RHom}_A(A/xA,\Omega)\simeq\overline\Omega[-1]$。所以 $\overline\Omega$ 有限内射维数，并有深度 $d-1$。归纳说明它是对偶化模。最后取 $U=k$ 用同一公式，并注意 $\operatorname{Hom}_A(k,\Omega)=0$，得到 $\Omega$ 的 Bass 数仅在 $d$ 次为 $1$。

---
