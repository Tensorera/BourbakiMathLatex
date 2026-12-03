## 题面

设 A 和 B 是群 G 的两个子群。

(a) 证明包含 A 和 B 的最小子群（即由 $\mathbf{A} \cup \mathbf{B}$ 生成的子群）与奇数个（任取的）元素的序列 $(x_{i})_{1 \leqslant i \leqslant 2n + 1}$ 的复合所成的集合相同，其中 $x_{i} \in \mathbf{A}$ 对 $i$ 为奇数， $x_{i} \in \mathbf{B}$ 对 $i$ 为偶数。

(b) 为使AB成为G的子群（此时它是由A∪B生成的子群），其充分必要条件为A与B可交换，即AB = BA。

(c) 若 A 与 B 可交换，且 C 是包含 A 的子群，则 A 与 $B \cap C$ 可交换，且 $\mathbf{A}(\mathbf{B} \cap \mathbf{C}) = \mathbf{C} \cap (\mathbf{AB})$ 。

## 解答

**(a)** $\langle A\cup B\rangle$ 的元素是来自 $A$ 和 $B$ 的有限乘积，因为取逆仍留在各自子群中。合并相邻的同一子群因子后，可将乘积写成两类因子交替出现的形式。若首尾缺少 $A$ 因子，就补上 $A$ 的单位元，空乘积也可用单位元表示。反之，题述乘积均属于 $\langle A\cup B\rangle$。

**(b)** 若 $AB$ 是子群，则 $BA=(AB)^{-1}=AB$。若 $AB=BA$，则 $(AB)(AB)=A(BA)B=AB$，且 $(AB)^{-1}=BA=AB$，故 $AB$ 是包含 $A,B$ 的子群，正是它们生成的子群。

**(c)** 若 $ab\in C$ 且 $a\in A,b\in B$，则 $b=a^{-1}(ab)\in C$。结合逆包含关系得到 $C\cap AB=A(B\cap C)$。同理，若 $ba\in C$，则 $b=(ba)a^{-1}\in C$，所以 $C\cap BA=(B\cap C)A$。由 $AB=BA$ 得所需的可交换性。

---
