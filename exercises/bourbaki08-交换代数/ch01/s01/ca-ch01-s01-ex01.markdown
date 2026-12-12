## 题面

**第 1 题**

在交换图 (10) 中，假设有序偶 $(u', v')$ 是一个正合序列，且 $v \circ u = 0$ 。证明

$\operatorname{Im}(b) \cap \operatorname{Im}(u') = b(\operatorname{Ker}(c \circ v))$ 且 $\operatorname{Ker}(b) + \operatorname{Ker}(v) = b^{-1}(\operatorname{Im}(u' \circ a)).$

## 解答

交换性给出 $cv=v'b$，故
$$
b(\ker(cv))=b\bigl(b^{-1}(\ker v')\bigr)=\operatorname{Im} b\cap\ker v'
=\operatorname{Im} b\cap\operatorname{Im}u'.
$$
另一方面，$v u=0$ 只给出 $\operatorname{Im}u\subseteq\ker v$，所以无条件成立的是
$$
b^{-1}(\operatorname{Im}(u'a))=b^{-1}(\operatorname{Im}(bu))
=\ker b+\operatorname{Im}u\subseteq\ker b+\ker v.
$$
第二个印刷等式在所给条件下不成立。例如取上行为 $0\to\mathbb Z\to0$，下行为 $\mathbb Z\xrightarrow{\mathrm{id}}\mathbb Z\to0$，且 $b=\mathrm{id}_{\mathbb Z}$、$a=c=0$。下行在中间正合且 $vu=0$，但等式左端为 $\mathbb Z$、右端为 $0$。若将左端的 $\ker v$ 改为 $\operatorname{Im}u$，或另假设上行也在中间正合，则得到有效等式。

---
