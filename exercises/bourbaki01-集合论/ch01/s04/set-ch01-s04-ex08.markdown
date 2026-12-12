## 题面

在所有§4的练习中， $\mathfrak{C}$ 表示一个量化理论。

设A和R是C中的关系，设T是C中的项，设x是一个字母。如果 $(T|x)A$ 是C中的一个定理，则 $(T|x)R \Longrightarrow (\exists_{A}x)R$ 并且 $(\forall_{A}x)R \Longrightarrow (T|x)R$ C 中的定理。

## 解答

记 $R_T=(T|x)R$、$A_T=(T|x)A$，且 $A_T$ 已是定理。假设 $R_T$，则 $A_T\land R_T$ 为真，可用 $T$ 作见证，得到 $(\exists x)(A\land R)=(\exists_A x)R$。反过来假设 $(\forall_A x)R=(\forall x)(A\Rightarrow R)$，以 $T$ 实例化得 $A_T\Rightarrow R_T$，利用 $A_T$ 得 $R_T$。两方向各用 C14 解除临时假设。

---
