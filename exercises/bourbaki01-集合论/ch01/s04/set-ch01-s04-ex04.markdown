## 题面

在所有§4的练习中， $\mathfrak{C}$ 表示一个量化理论。

设 A 和 B 是 G 中的关系，并设 x 是一个字母。证明关系

$$
\begin{array}{l} (\forall x) (A \text { 或 } B) \Longrightarrow ((\forall x) A \text { 或 } (\exists x) B), \\ (\exists x) A \text { 且 } (\forall x) B \Longrightarrow (\exists x) (A \text { 且 } B) \end{array}
$$

是 $\mathfrak{C}$ 中的定理 .

## 解答

第一式，假设 $(\forall x)(A\lor B)$，再按 $(\exists x)B$ 分情况。若成立，所求析取立即成立；否则由量词对偶有 $(\forall x)\neg B$。取新的任意字母 $z$，全称消去给 $A\{z\}\lor B\{z\}$ 和 $\neg B\{z\}$，故 $A\{z\}$；两条假设都不含 $z$，可推广得 $(\forall x)A$。两种情形均得所求，再解除最初假设。

第二式，在 $(\exists x)A$ 为真时以 $\tau_x(A)$ 取见证 $t$，得 $A\{t\}$；从 $(\forall x)B$ 得同一个 $B\{t\}$，合取再引入 $\exists x$ 即得。

---
