## 题面

设 $A_{1}, A_{2}, \ldots, A_{n}$ 为逻辑理论T中的关系。

(a) 为了证明关系“ $A_{1}$ 要么 $A_{2}$ 要么 \ldots{} 要么 $A_{n}$ ”在 $\mathfrak{C}$ 中成立，只需证明 $A_{n}$ 在通过将 $\mathfrak{C}$ 公理不 $A_{1}$ ，不 $A_{2}$ , \ldots，不 $A_{n-1}$ .

(b) 如果“ $A_{1}$ 要么 $A_{2}$ 要么 \ldots{} 要么 $A_{n}$ ”是 $\mathfrak{C}$ ，那么要证明一个定理 $A$ 在 $\mathfrak{C}$ 只需证明这些定理

$$
A _ {1} \Longrightarrow A, \quad A _ {2} \Longrightarrow A, \quad \dots , \quad A _ {n} \Longrightarrow A.
$$

## 解答

此处「或」按本节为可兼容的析取。

**(a)** 设 $D=A_1\lor\cdots\lor A_n$。若假设 $\neg D$，逐一由析取引入和反证推出 $\neg A_i$（$i<n$）。按题设证明可继而得 $A_n$，故又得 $D$，矛盾。C15 遂给 $D$ 为原理论定理。$n=1$ 时题设已直接给 $A_1$。

**(b)** 对 $n=2$ 正是 C18。对更长的析取，用结合律写为前 $n-1$ 项的析取与末项的析取。在加上前一析取的理论里，由归纳及前 $n-1$ 条蕴涵证明 $A$，再用 C14；末项蕴涵已给，最后用 C18 得 $A$。

---
