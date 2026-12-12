## 题面

**第 12 题**

设 $(\mathbf{W},\mathbf{S})$ 为 Coxeter 系统，满足 $m(s,s')$ 在 $s\neq s'$ 时为偶数，并令 $\mathbf{X}$ 为 $\mathbf{S}$ 的一个子集。证明存在唯一的同态 $f_{\mathbf{X}}$，从 $\mathbf{W}$ 到 $\mathbf{W}_{\mathbf{X}}$，满足 $f_{\mathbf{X}}(s) = s$（当 $s\in \mathbf{X}$）且 $f_{\mathbf{X}}(s) = 1$（当 $s\in \mathbf{S} - \mathbf{X}$）。推出 $\mathbf{W}$ 是 $\mathbf{W}_{\mathbf{X}}$ 与 $f_{\mathbf{X}}$ 的核的半直积。证明：若 $\mathbf{X}\subset \mathbf{Y}\subset \mathbf{S}$，则存在唯一的同态 $f_{\mathbf{X},\mathbf{Y}}$，从 $\mathbf{W}_{\mathbf{Y}}$ 到 $\mathbf{W}_{\mathbf{X}}$，满足 $f_{\mathbf{X}} = F_{\mathbf{X},\mathbf{Y}}\circ f_{\mathbf{Y}}$，并且 $\mathbf{W}$ 可以认作由 X 遍历 S 的有限子集所得到的滤过集上的 $W_{X}$ 的射影系统的一个子群。

## 解答

在 Coxeter 关系中，若两个字母都在 $X$，关系保持；若只有一个在 $X$，关系化为该对合元的偶数次幂；若都不在，化为恒等。无穷标签无须检验。因此给定生成元规则唯一延成 $f_X$，且它在 $W_X$ 上为恒等。于是 $W=\ker(f_X)\rtimes W_X$。当 $X\subset Y$，取 $f_{X,Y}=f_X|_{W_Y}$；所给相容性在生成元上检验即可，$f_Y$ 满射保证唯一。把 $w$ 送到各有限 $X$ 的 $f_X(w)$，得到到逆极限的同态。若 $w\ne1$，取某个表达式所含字母的有限集合 $X$，则 $f_X(w)=w\ne1$，所以此同态单射。

---
