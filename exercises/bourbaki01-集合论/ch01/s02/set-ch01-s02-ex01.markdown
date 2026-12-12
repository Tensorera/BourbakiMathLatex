## 题面

设 $\mathfrak{G}$ 为一个理论，令 $A_{1}, A_{2}, \ldots, A_{n}$ 是其显式公理， $a_{1}, a_{2}, \ldots, a_{h}$ 是其常量。

(a) 设 $\mathfrak{C}'$ 为这样的理论：它的符号和方案与 $\mathfrak{C}$ 相同，显式公理为 $A_1, A_2, \ldots, A_{n-1}$ 。公理 $A_n$ 被称为独立于 $\mathfrak{C}$ 的其他公理，如果 $\mathfrak{C}'$ 不等价于 $\mathfrak{C}$ 。这一条件成立，当且仅当 $A_n$ 不是 $\mathfrak{C}'$ 中的定理。

(b) 设 $\mathfrak{G}''$ 是一个理论，其符号和方案与 $\mathfrak{G}$ 的相同。设 $T_1, T_2, \ldots, T_h$ 是 $\mathfrak{G}$ 的项，使得

$$
(T _ {1} | \boldsymbol {a} _ {1}) (T _ {2} | \boldsymbol {a} _ {2}) \dots (T _ {h} | \boldsymbol {a} _ {h}) A _ {i}
$$

是 $\mathcal{C}''$ 中的一个定理，其中 $i = 1, 2, \ldots, n - 1$ ，且使得“非 $(T_1|a_1)(T_2|a_2) \ldots (T_h|a_h)A_n$” 是 $\mathcal{C}''$ 的一个定理。那么，要么 $A_n$ 独立于 $\mathcal{C}$ 的其他公理，要么 $\mathcal{C}''$ 是矛盾的。

## 解答

**(a)** $\mathfrak C'$ 的每项公理也是 $\mathfrak C$ 的公理，故它的定理都是 $\mathfrak C$ 的定理。若 $A_n$ 也可在 $\mathfrak C'$ 中证明，则 $\mathfrak C$ 的每项公理都已是 $\mathfrak C'$ 的定理，将各证明中的公理调用展开，得到反向包含，二理论等价。反之，等价必使 $A_n$ 为 $\mathfrak C'$ 的定理。

**(b)** 若 $A_n$ 不独立，则由 (a) 有 $\mathfrak C'\vdash A_n$。按题给顺序逐次对整条证明代换，使用 §2 的理论代换准则 C2，可在代换后的理论中证明同样代换的 $A_n$。前 $n-1$ 项显式公理代换后都已是 $\mathfrak G''$ 的定理，且隐式公理方案相同，因此这条证明在 $\mathfrak G''$ 中也成立。它又证明该关系的否定，故矛盾。

---
