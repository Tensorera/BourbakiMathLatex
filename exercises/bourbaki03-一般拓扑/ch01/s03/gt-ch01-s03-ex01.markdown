## 题面

设 A, B 是拓扑空间 X 的两个子集，使得 $A \supset B$。证明：

a) B 相对于 X 的内部含于 B 相对于 X 的子空间 A 的内部。给出一个这两个集合不同的例子。

b) B 相对于 A 的边界含于 A 与 B 相对于 X 的边界之交。给出一个这两个集合不同的例子。

## 解答

**(a)** $\operatorname{int}_X B$ 是 $A$ 中包含于 $B$ 的开集，故包含于 $\operatorname{int}_A B$。

**(b)** 由 $\overline B^{\,A}=A\cap\overline B^{\,X}$ 和 (a)，从闭包扣除各自内部即得包含。两问都可取 $X=\mathbb R$、$A=B=\{0\}$：两个内部依次为 $\varnothing,\{0\}$，而 $A$ 内的边界为空，$A\cap\operatorname{Fr}_X B=\{0\}$。

---
