## 题面

在第 2 小节的记号下，考虑映射 $i_{f}$ （从 $\wedge$ E 到其自身）。证明有

$$
i _ {f} \left(x _ {1} \wedge \dots \wedge x _ {h}\right) = \sum_ {i = 1} ^ {h} (- 1) ^ {i - 1} f \left(x _ {i}\right) \left(x _ {1} \wedge \dots \wedge x _ {i - 1} \wedge x _ {i + 1} \wedge \dots \wedge x _ {h}\right)
$$

并由此推出，$i_{f}$ 不是别的，正是右内乘 $z \to z \sqcup f$ （第三章 § 8 第 4 小节定义 2）。

## 解答

张量代数上的递推关系下降为 $i_f(x\wedge z)=f(x)z-x\wedge i_f(z)$，且 $i_f(1)=0$。对次数归纳，逐次分离首因子，得
$$
i_f(x_1\wedge\cdots\wedge x_h)
=\sum_{i=1}^h(-1)^{i-1}f(x_i)x_1\wedge\cdots\widehat{x_i}\cdots\wedge x_h.
$$
第三章 §8 第 4 小节的右内乘按左边放置 $f$ 的行列式配对定义。沿该行展开时，第 $i$ 列的余因子正是 $(-1)^{i-1}$ 乘以删去 $x_i$ 后的配对，故给出同一公式。外积生成各次外幂，因而 $i_f(z)=z\sqcup f$。

---
