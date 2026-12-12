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

**a)** $\mathfrak p$ 是非零主理想 $aA$ 的极小素理想，故高度为 $1$。由 $\beta)$，$A_{\mathfrak p}$ 的极大理想由 $a$ 生成，故此一维局部整环正则，是离散赋值环。

**b)** 若 $A$ 整闭，则它是 Krull 环。在各高度 $1$ 处计算 $a$ 的赋值，只有 $\mathfrak p$ 处为正，且由 $\beta)$ 该值为 $1$。因此 $aA=A\cap\mathfrak pA_{\mathfrak p}=\mathfrak p$。

**c)** 完备局部情形，章 IX 的完备局部日式定理给出 $A'$ 有限于 $A$。故 $A'$ 为 Noether 半局部整环，且对 $\mathfrak m_AA'$ 进拓扑完备，这一拓扑与 Jacobson 根基进拓扑等价。它因此是其各极大理想处完备化的积。因 $A'$ 是整环，该积只有一个因子，故 $A'$ 已是局部完备整环。有限型情形，有限型整代数的整闭包有限于 $A$，故仍是有限型 $k$-代数。

**d)** 整闭包与局部化交换，而 a) 给出 $A_{\mathfrak p}$ 已整闭。因此 $(A\setminus\mathfrak p)^{-1}A'=A_{\mathfrak p}$。于是恰有一个素理想 $\mathfrak p'$ 位于 $\mathfrak p$ 上，且 $A'_{\mathfrak p'}=A_{\mathfrak p}$ 并满足所述极大理想等式。

**e)** $\mathfrak q$ 对非零主理想 $aA'$ 极小，故高度为 $1$。完备局部整环 $A'$ 由串联性有 $\dim(A'/\mathfrak q)=\dim A'-1$；对有限型 $k$-整代数同一等式由维数公式成立。整性给出 $\dim A'=\dim A$ 及 $\dim(A/(\mathfrak q\cap A))=\dim(A'/\mathfrak q)$。因 $\mathfrak q\cap A$ 包含 $\mathfrak p$，且 $\dim(A/\mathfrak p)=\dim A-1$，若严格包含就会使维数再下降。因此 $\mathfrak q\cap A=\mathfrak p$。

**f)** 由 d), e)，$\mathfrak p'$ 是 $aA'$ 上唯一极小素理想，且 a) 的赋值为 $1$。对整闭环 $A'$ 应用 b) 得 $aA'=\mathfrak p'$。再由 $a\in\mathfrak p$ 和收缩关系得到 $aA'\subset\mathfrak p A'\subset\mathfrak p'$，所以也是相等。

**g)** $A'/\mathfrak p'$ 是 $A/\mathfrak p$ 的有限整扩张，且由 d) 嵌在后者的分式域里。因此由 $\gamma)$，$A'/\mathfrak p'=A/\mathfrak p$。联同 f)，有 $(A'/A)/\mathfrak p(A'/A)=0$。在包含 $a$、因而包含 $\mathfrak p$ 的每个极大理想 $\mathfrak m$ 处局部化，对有限模 $(A'/A)_{\mathfrak m}$ 应用 Nakayama 引理即得 $(A')_{\mathfrak m}=A_{\mathfrak m}$，所以 $A_{\mathfrak m}$ 整闭。又 f) 使 $\mathfrak pA_{\mathfrak m}=aA_{\mathfrak m}$。有限模 $\mathfrak p/aA$ 的支集包含于 $V(a)$，且在该闭集的每个极大理想处都为零，故 $\mathfrak p=aA$。

---
