## 题面

**第 10 题**

设 A 为 Zariski 环，m 为 A 的拓扑的定义理想，E 为有限生成 A-模。证明若 $\hat{E}$ 是一个 $\hat{A}$-模并且有含 r 个元素的生成系，则 A-模 E 有含 r 个元素的生成系（注意 E/mE 与 $\hat{E}/m\hat{E}$ 同构，并使用第二章，第 3 节，命题 4 的推论 2）。若不假设 E 有限生成，结论是否成立（参见习题 9）？若只假设 A 为 Noether 环，结论是否成立（取 A = Z）？~

## 解答

有限模的完备化给出 $E/\mathfrak mE\simeq\hat E/\mathfrak m\hat E$，故从 $\hat E$ 的 $r$ 个生成元选其模 $\mathfrak m$ 的类，再在 $E$ 中提升。所得 $r$ 个元生成的子模 $F$ 满足 $E=F+\mathfrak mE$，而 $E/F$ 有限生成，故由 Nakayama 引理 $F=E$。

去掉 $E$ 有限生成时，即使 $E$ 分离也失败：令 $A=\mathbb Q[X]_{(X)}$、$E=\mathbb Q[[X]]$。其 $X$-进完备化就是自身，在 $\hat A=E$ 上单生成，但在可数环 $A$ 上不可能有限生成，因为 $E$ 不可数。若只假设 $A$ Noether，取 $A=\mathbb Z$、$\mathfrak m=(2)$、$E=\mathbb Z\oplus\mathbb Z/3$。它的 $2$-进完备化在 $\mathbb Z_2$ 上单生成，原 $E$ 含无限阶的自由部分和非零挠部分，非循环。

---
