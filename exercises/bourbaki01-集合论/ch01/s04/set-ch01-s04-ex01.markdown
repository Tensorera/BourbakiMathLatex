## 题面

在所有§4的练习中， $\mathfrak{C}$ 表示一个量化理论。

设A和B是G中的关系，并设x是一个不出现在A中的字母。则 $(\forall x)(A \Longrightarrow B) \Longleftrightarrow (A \Longrightarrow (\forall x)B)$ 是G中的一个定理。

## 解答

展开蕴涵为 $\neg A\lor B$。因为 $x$ 不出现在 $A$ 中，也不出现在 $\neg A$ 中，C33 允许把它从全称量词的辖域内移出：
$$(\forall x)(\neg A\lor B)\ \Longleftrightarrow\ \neg A\lor(\forall x)B.$$
右端正是题式的另一边。

---
