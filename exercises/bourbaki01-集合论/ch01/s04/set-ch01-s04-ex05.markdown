## 题面

在所有§4的练习中， $\mathfrak{C}$ 表示一个量化理论。

设 A 和 B 是 G 中的关系，并设 x 和 y 是字母。如果 x 不出现在 B 中，且 y 不出现在 A 中，则

$$
(\forall x) (\forall y) (A \text {   且   } B) \iff ((\forall x) A \text {   且   } (\forall y) B)
$$

是 $\mathfrak{C}$ 中的定理 .

## 解答

当 $x,y$ 不同，由 C32 把内层 $(\forall y)$ 分配给合取，再按 $y$ 未出现在 $A$ 中消去 $(\forall y)A$，得到 $(\forall x)(A\land(\forall y)B)$。再一次用 C32，因 $x$ 未出现在 $B$ 中，也可消去 $(\forall x)(\forall y)B$ 中的外层空量化，结果即 $(\forall x)A\land(\forall y)B$。当 $x=y$ 时缺席条件使两个原关系都不含此字母，各处量化都是空量化，故同样成立。

---
