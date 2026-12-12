## 题面

**第 23 题**

设 A 为环，E 为有限生成 A-模，r 为使 $\bigwedge^{k+1}E=0$ 的最小整数 k，$e(E)$ 为 $\bigwedge^{r}E$ 的零化子。证明对 A 中每个理想 $a\supset e(E)$，$(A/a)$ -模 E/aE 是平坦的（归结为 A 是局部环的情形并利用习题 22 (b)）。由此推出：若 r 是 A 的 Jacobson 根，且对 A 的每个极大理想 m，向量 $(A/m)$ -空间 E/mE 的秩都相同，则 E/rE 是平坦 $(A/r)$ -模。

## 解答

对每个极大理想 $\mathfrak m$，令 $s=\gamma(E_{\mathfrak m})$。由习题 22(a) 有 $s\le r$。若 $s=r$，则 $e(E)A_{\mathfrak m}$ 是 $\bigwedge^rE_{\mathfrak m}$ 的零化理想（有限生成模的零化理想与局部化交换），也就是局部模的 $e$ 理想。由习题 22(b)，$(E/\mathfrak aE)_{\mathfrak m}$ 为 $A_{\mathfrak m}/\mathfrak aA_{\mathfrak m}$ 上自由模。若 $s<r$，则 $\bigwedge^r E_{\mathfrak m}=0$，此时 $e(E)A_{\mathfrak m}=A_{\mathfrak m}$，而 $\mathfrak aA_{\mathfrak m}$ 也为单位理想，商模为零。因此 $E/\mathfrak a E$ 在每个局部都平坦，故平坦。

若所有剩余域纤维维数相同为 $s$，则习题 22(a) 表明各局部的 $r$ 都等于 $s$，因此全局 $r=s$。又 $\bigwedge^rE$ 在每个剩余域上有非零纤维，故 $e(E)$ 包含于每个极大理想。取 $\mathfrak a=\operatorname{Jac}(A)$，即得所需结论。

---
