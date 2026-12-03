## 题面

**第 22 题**

\* 设 A 为诺特整环，且为局部完备环（分别为域 k 上的有限生成代数），$a \in A$ 为非可逆非零元素。作下列假设：

α) $\operatorname{Supp}(A/aA)$ 有唯一极小元 p。

$\beta)$ 有 $aA_{p} = pA_{p}$。

γ) A/p 是整闭环。

本习题旨在证明，对于 A 中每个包含 a 的极大理想 m，环 $A_{m}$ 是整闭的，且有 p = aA（“Hironaka 引理”）。本习题将使用串联性。在第 X 章中将看到，整的诺特局部完备环满足此性质。域上的有限型整代数也满足此性质（§ 2, n° 4, 定理 3）。

**a)** 证明 $A_p$ 是离散赋值环（§ 3, n° 1, 命题 1 及 VI, § 3, n° 6, 命题 9）。

**b)** 作 $\alpha$ 和 $\beta$ 的假设，并假设 A 是整闭的。证明有 $\mathfrak{p} = a\mathbf{A}$（VII, § 1, n° 4, 命题 8）。

**c)** 设 A' 为 A 的整闭包。证明 A' 是整的诺特局部完备环（分别证明它是 k 上的有限型代数）。（注意 A 是日式环（IX, § 4, n° 2, 定理 2），因而 A' 是整的、诺特的、半局部且完备的，从而是局部的（III, § 2, n° 13, 命题 19 的推论）。当 A 是 k 上的有限型代数时，使用 V, § 3, n° 2, 定理 2。）

**d)** 证明有 A' ⊗A A\_p = A\_p（使用 a) 及 V, § 1, n° 5, 命题 16）。推出存在 A' 中位于 p 之上的唯一素理想 p'，且有 A\_p = A'\_p'、aA'\_p' = p'A'\_p'。

**e)** 设 q 为 A'/aA' 的支集中的极小元。证明 q 是 A' 中位于 p 之上的素理想。（注意 q 的高度为 1（§ 3, n° 1, 命题 1），因而根据串联性有 $\dim(A'/q)=\dim(A)-1$。推出 $\dim(A/(q \cap A))=\dim(A)-1$，从而 $q \cap A = p$。）

**f)** 从 e) 推出 $aA'$ 是 $A'$ 的素理想，且有 $aA' = p' = pA'$（可以使用 b)）。

g) 证明有 $\mathbf{A}_{\mathfrak{m}}^{\prime} = \mathbf{A}_{\mathfrak{m}}$ 对 A 中每个包含 $a$ 的极大理想 m 成立。（由包含关系 $\mathbf{A} \subset \mathbf{A}' \subset \mathbf{A}_{\mathfrak{p}}$ 推出包含关系 $\mathbf{A}/\mathfrak{p} \subset \mathbf{A}'/\mathfrak{p}' \subset \mathbf{A}_{\mathfrak{p}}/\mathfrak{p}\mathbf{A}_{\mathfrak{p}}$。推出 $\mathbf{A}/\mathfrak{p}$ 和 $\mathbf{A}'/\mathfrak{p}'$ 具有相同的分式域，从而根据 $\gamma)$，有 $\mathbf{A}/\mathfrak{p} = \mathbf{A}'/\mathfrak{p}' = \mathbf{A}' \otimes_{\mathbf{A}} (\mathbf{A}/\mathfrak{p})$，最后一个等式由 $f)$ 得出。因此有 $(\mathbf{A}'/\mathbf{A}) \otimes_{\mathbf{A}} (\mathbf{A}/\mathfrak{p}) = 0$。得出结论。）然后完成 Hironaka 引理的证明。 *

## 解答

---
