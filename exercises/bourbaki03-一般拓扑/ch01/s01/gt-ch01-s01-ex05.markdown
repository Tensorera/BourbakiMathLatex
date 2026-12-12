## 题面

若 A 是拓扑空间 X 的任一子集，A 的边界记作 $\operatorname{Fr}(\mathbf{A})$。

a) 证明 $\operatorname{Fr}(\overline{\mathbf{A}}) \subset \operatorname{Fr}(\mathbf{A})$，$\operatorname{Fr}(\mathring{\mathbf{A}}) \subset \operatorname{Fr}(\mathbf{A})$，并给出一个例子 *（在实直线上）*，其中这三个集合两两不同。

b) 设 A, B 是 X 的两个子集；证明

$$
\operatorname{Fr} (\mathbf {A} \cup \mathbf {B}) \subset \operatorname{Fr} (\mathbf {A}) \cup \operatorname{Fr} (\mathbf {B})
$$

并给出一个例子 *（在实直线上）*，其中这些集合两两不同。若 $\overline{\mathbf{A}} \cap \overline{\mathbf{B}} = \emptyset$，证明 $\operatorname{Fr}(\mathbf{A} \cup \mathbf{B}) = \operatorname{Fr}(\mathbf{A}) \cup \operatorname{Fr}(\mathbf{B})$。

c) 若 $\mathbf{A}$ 与 $\mathbf{B}$ 在 $\mathbf{X}$ 中是开的，证明

$$
\begin{array}{r l} & (\mathbf {A} \cap \operatorname{Fr} (\mathbf {B})) \cup (\mathbf {B} \cap \operatorname{Fr} (\mathbf {A})) \subset \operatorname{Fr} (\mathbf {A} \cap \mathbf {B}) \\ & \qquad \subset (\mathbf {A} \cap \operatorname{Fr} (\mathbf {B})) \cup (\mathbf {B} \cap \operatorname{Fr} (\mathbf {A})) \cup (\operatorname{Fr} (\mathbf {A}) \cap \operatorname{Fr} (\mathbf {B})) \end{array}
$$

并给出一个例子 *（在实直线上）*，其中这三个集合两两不同。

## 解答

**(a)** $\operatorname{Fr}A=\overline A\setminus\operatorname{int}A$。闭包不改变外层闭包且只增大内部；取内部不改变内层内部且只减小闭包，所以两包含成立。取 $A=((0,1)\setminus\{1/2\})\cup\{2\}$，三边界分别为 $\{0,1,2\}$（闭包的）、$\{0,1/2,1\}$（内部的）与 $\{0,1/2,1,2\}$（原集的）。

**(b)** 点若不在两边界中，对各集合分别有一个邻域全在该集合中或全在其外。交这两个邻域，便见它不在并的边界。取 $A=(-\infty,0)$、$B=[0,\infty)$，差集为 $\{0\}$。若闭包不交，一个 $A$ 的边界点有避开 $\overline B$ 的开邻域，在其上并与 $A$ 一致，故仍是边界点；对 $B$ 同理。

**(c)** 如 $x\in A\cap\operatorname{Fr}B$，在 $A$ 内每个邻域均遇 $B$ 与其补集，故 $x\in\operatorname{Fr}(A\cap B)$；交换 $A,B$ 即得第一个包含。反之边界点属于 $\overline A\cap\overline B$ 而不属于 $A\cap B$。按它分别属于 $A$、属于 $B$ 或都不属于，落在右端相应三项之一。取 $A=(0,1)\cup(2,3)$、$B=(0,1)\cup(3,4)$，三项依次为 $\varnothing,\{0,1\},\{0,1,3\}$。

---
