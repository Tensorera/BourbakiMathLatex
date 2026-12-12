## 题面

设 A 和 B 是逻辑理论 G 中的关系。设 $A|B$ 表示关系“(非 A) 或 (非 B)”。在 G 中证明以下定理：

$$
\begin{array}{c} (\text {非} \boldsymbol {A}) \Longleftrightarrow (\boldsymbol {A} | \boldsymbol {A}), \\ (\boldsymbol {A} \text {或} \boldsymbol {B}) \Longleftrightarrow ((\boldsymbol {A} | \boldsymbol {A}) | (\boldsymbol {B} | \boldsymbol {B})), \\ (\boldsymbol {A} \text {且} \boldsymbol {B}) \Longleftrightarrow ((\boldsymbol {A} | \boldsymbol {B}) | (\boldsymbol {A} | \boldsymbol {B})), \\ (\boldsymbol {A} \Longrightarrow \boldsymbol {B}) \Longleftrightarrow (\boldsymbol {A} | (\boldsymbol {B} | \boldsymbol {B})). \end{array}
$$

## 解答

把 $A|B$ 展开为 $\neg(A\land B)$（De Morgan 律）。于是 $A|A=\neg A$；$(A|A)|(B|B)=\neg(\neg A\land\neg B)=A\lor B$；$(A|B)|(A|B)=\neg(A|B)=A\land B$；最后 $A|(B|B)=\neg A\lor\neg\neg B=\neg A\lor B=A\Rightarrow B$。这些逐步的等价用 C22–C24 允许在原式中替换，故为所求定理。

---
