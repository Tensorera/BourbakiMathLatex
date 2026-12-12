## 题面

**第 21 题**

设 A 和 A' 为两个诺特环，q（分别为 q'）为 A（分别为 A'）的理想，包含于 A（分别为 A'）的根基中，且 $\operatorname{long}(A/q)$（分别为 $\operatorname{long}(A'/q'))$ 有限。设 Q 为理想 $q \otimes A' + A \otimes q'$，它属于环 $A \otimes_{\mathbf{Z}} A'$。证明它包含于 $A \otimes_{\mathbf{Z}} A'$ 的根基中，并且有等式

$$
e _ {\mathfrak {Q}} (\mathrm{A} \otimes_ {\mathbf {Z}} \mathrm{A} ^ {\prime}) = e _ {\mathfrak {q}} (\mathrm{A}). e _ {\mathfrak {q} ^ {\prime}} (\mathrm{A} ^ {\prime}).
$$

## 解答

法文原版的张量积下标也是 $\mathbb Z$。按此条件，两项断言分别有反例。

**根基断言。** 取 $A=\mathbb Z_{(2)}$、$A'=\mathbb Z_{(3)}$、$\mathfrak q=(2)$、$\mathfrak q'=(3)$。两理想均为极大理想，两个商的长度均为 $1$。但 $A\otimes_{\mathbb Z}A'=\mathbb Q$，因为两个环中反演的整数合起来包含每个素数。此时 $\mathfrak Q=\mathbb Q$，而 $\mathbb Q$ 的 Jacobson 根基为零。

**重数等式。** 固定一个素数 $p$，取 $A=A'=\mathbb Z_{(p)}$、$\mathfrak q=(p^2)$、$\mathfrak q'=(p^3)$。张量积仍等于 $\mathbb Z_{(p)}$，且 $\mathfrak Q=(p^2)$，故所有重数均有定义。在离散赋值环中 $\operatorname{long}(A/(p^{rn}))=rn$，从而 $e_{\mathfrak Q}(A\otimes A')=2$，但 $e_{\mathfrak q}(A)e_{\mathfrak q'}(A')=2\cdot3=6$。

---
