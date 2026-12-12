## 题面

在所有§4的练习中， $\mathfrak{C}$ 表示一个量化理论。

设 $A$ 和 $R$ 是 $\mathfrak{C}$ 中的关系，并设 $x$ 是一个与 $\mathfrak{C}$ 的常量不同的字母。如果 $R \Longrightarrow A$ 是 $\mathfrak{C}$ 中的定理 ，那么

$$
(\exists x) R \Longleftrightarrow (\exists_ {A} x) R
$$

是 $\mathfrak{C}$ 中的定理。如果（非 $R) \Longrightarrow A$ 是 $\mathfrak{C}$ 中的定理，那么

$$
(\forall x) R \Longleftrightarrow (\forall_ {A} x) R
$$

是 $\mathfrak{C}$ 中的定理。特别地，如果 $A$ 是 $\mathfrak{C}$ 中的定理 ,

$$
(\exists x) R \Longleftrightarrow (\exists_ {A} x) R \quad \text { 且 } \quad (\forall x) R \Longleftrightarrow (\forall_ {A} x) R
$$

是 $\mathfrak{C}$ 中的定理 .

## 解答

若 $R\Rightarrow A$ 为定理，则 $R\Leftrightarrow A\land R$（合取引入与消去）。因 $x$ 不是理论常量，C31 允许在等价式两边同时加 $\exists x$，即第一式。若 $\neg R\Rightarrow A$，则按逆否和双重否定，$(A\Rightarrow R)\Rightarrow R$：假设 $\neg R$ 会给出 $A$，与 $A\Rightarrow R$ 矛盾；反向 $R\Rightarrow(A\Rightarrow R)$ 恒成立。用 C31 加全称量词得第二式。$A$ 若为定理，两条前置蕴涵都由 §3 的 C9 得出。

---
