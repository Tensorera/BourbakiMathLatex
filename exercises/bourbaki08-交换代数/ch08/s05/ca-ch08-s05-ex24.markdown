## 题面

**第 24 题**

设 $k$ 为一个域，A 为 $k$-代数，$k'$ 为 $k$ 的纯不可分扩张，且 $\mathbf{A}' = \mathbf{A} \otimes_k k'$。证明典范映射 $\operatorname{Spec}(\mathbf{A}') \to \operatorname{Spec}(\mathbf{A})$ 是同胚。（当 A 为域时，$\mathbf{A}'$ 的维数为 0（习题 20）；证明它只有一个素理想。由此可推出，对于 A 的每个素理想 $\mathfrak{p}$，$\mathfrak{p}'$ 是 $\mathfrak{p}\mathbf{A}'$ 的根基，且映射 $\mathfrak{p} \mapsto \mathfrak{p}'$ 是连续的。）

## 解答

特征零时纯不可分扩张平凡。设特征为 $p>0$。对任一 $b\in A'=A\otimes_k k'$，它是有限个纯张量的和，故有某个 $p^r$ 次幂落入 $A\otimes1$：取 $r$ 足够大使所涉及的 $k'$ 元素的 $p^r$ 次幂均属于 $k$，并用 Frobenius 公式。$A\hookrightarrow A'$ 因此是整扩张。任一素理想 $\mathfrak p$ 上方存在素理想（整扩张的躺上），而对上方素理想 $\mathfrak q$，$b\in\mathfrak q$ 当且仅当这样的 $b^{p^r}\in\mathfrak p$。故上方素理想唯一。它也是 $\sqrt{\mathfrak p A'}$，因为 $\mathfrak p A'$ 的根理想是所有含它的素理想的交，而 $\mathfrak q$ 已包含于所有这些素理想（同样看 $p^r$ 次幂）。于是谱映射连续双射，又整态射为闭映射，所以是同胚。

---
