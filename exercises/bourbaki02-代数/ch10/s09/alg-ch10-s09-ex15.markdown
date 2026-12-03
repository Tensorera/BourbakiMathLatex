## 题面

设 A 是一个诺特环，a 是包含在 A 的根中的一个理想。假设 (A/a)-模 $a/a^{2}$ 是自由的，并且同态 $\theta_{2}: \Lambda_{A/a}^{2}(a/a^{2}) \to \operatorname{Tor}_{2}^{\mathbf{A}}(\mathbf{A}/\mathbf{a}, \mathbf{A}/\mathbf{a})$ （习题 14）是满射的。证明 a 由 A 中的一个完全切割序列生成。（若 x 是 a 的一个极小生成元族，借助习题 7（或直接）证明 Coker ( $\theta_{2}$ ) 同构于

$$
\mathrm{H} _ {1} (\boldsymbol {x}, \mathbf {A}) \otimes_ {\mathbf {A}} \mathbf {A} / \mathfrak {a}.
$$

## 解答

令 $B=A/\mathfrak a$。取 $x_1,\ldots,x_n\in\mathfrak a$ 提升 $B$-自由模 $\mathfrak a/\mathfrak a^2$ 的一组基，则由 Nakayama 引理，它们生成 $\mathfrak a$。令 $F=A^n$，以 $e_i\mapsto x_i$ 映到 $\mathfrak a$，核记为 $Z$。由所选基，$Z\subset\mathfrak a F$。两个短正合列 $0\to\mathfrak a\to A\to B\to0$、$0\to Z\to F\to\mathfrak a\to0$ 给出
$$
\operatorname{Tor}_2^A(B,B)\simeq\operatorname{Tor}_1^A(\mathfrak a,B)\simeq Z/\mathfrak a Z.
$$

在此同构下，$\theta_2(e_i\wedge e_j)$ 对应于关系 $x_i e_j-x_j e_i$ 模 $\mathfrak a Z$（整体取反亦不影响所取像）。为验证乘法，可从增广 Koszul 代数出发，逐次添自由张量生成元，令每个新生成元的微分等于需要消去的正次闭链。按次数递增添加，所添生成元次数至少二，所得增广微分分次代数 $P$ 是逐次自由的分解。于是 $P_1=F$、$\operatorname{im}d_2=Z$，上述 Tor 同构在二次由 $d_2$ 诱导。Koszul 的二次生成乘积在 $P$ 中仍为 $e_ie_j$，其边界正是所写关系。

所以余核为 $Z/(\mathfrak a Z+dK_2(x,A))=H_1(x,A)\otimes_A B$。由满射假设和 Nakayama 引理（$H_1$ 有限生成），$H_1(x,A)=0$。因为 $A$ 诺特且 $x_i$ 属于 Jacobson 根基，第 7 小节定理 1 的推论 1 给出 $x$ 完全切割。

---
