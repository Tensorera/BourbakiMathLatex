## 题面

**第 7 题**

设 A 为 Noether 局部环，M 为一个有限生成 A-模，T 为一个具有有限内射维数的有限生成 A-模。证明等式

$$
\operatorname{prof} (\mathrm{A}) = \operatorname{prof} _ {\mathrm{A}} (\mathrm{M}) + \sup \left\{i \mid \operatorname{Ext} _ {\mathrm{A}} ^ {i} (\mathrm{M}, \mathrm{T}) \neq 0 \right\}
$$

（对 $\mathrm{prof}_{\mathrm{A}}(\mathrm{M})$ 用归纳法推理，并利用命题 9）。

## 解答

设 $M,T$ 非零。由 Bass 公式 $r=\operatorname{id}T=\operatorname{prof}A$，且 $\operatorname{Ext}_A^r(k,T)\ne0$。若 $\operatorname{prof}M=0$，有 $k\hookrightarrow M$，取 Ext 得 $\operatorname{Ext}^r(M,T)\twoheadrightarrow\operatorname{Ext}^r(k,T)$（下一次 Ext 消失），故上确界为 $r$。

若 $\operatorname{prof}M>0$，取极大理想中的 $M$-正则元 $x$。短正合列 $0\to M\xrightarrow x M\to M/xM\to0$ 给 Ext 长列。记 $s$ 为 $M$ 对 $T$ 的 Ext 的最高非零次数。存在性由归纳中 $M/xM$ 的 Ext 非零和长列得到，有限性由 $r$。则商模的 Ext 在 $s+1$ 以上为零，而在 $s+1$ 等于 $\operatorname{Ext}^s(M,T)/x$，因有限生成及 Nakayama 非零。所以取商使该上确界增加一，同时深度下降一，归纳即得。

---
