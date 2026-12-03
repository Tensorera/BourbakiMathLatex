## 题面

设 A, B 为两个环，E 为左 A-模，F 为右 A-模，G 为 (A, B)-双模； $\operatorname{Hom}_{\mathbf{B}}(\mathbf{F}, \mathbf{G})$ 则具有左 A-模结构，并且 $\operatorname{Hom}_{\mathbf{A}}(\mathbf{E}, \mathbf{G})$ 具有右 B-模结构。证明 Z-模

$$
\operatorname{Hom} _ {\mathbf {A}} (\mathrm{E}, \operatorname{Hom} _ {\mathbf {B}} (\mathrm{F}, \mathrm{G})) \quad \text { and } \quad \operatorname{Hom} _ {\mathbf {B}} (\mathrm{F}, \operatorname{Hom} _ {\mathbf {A}} (\mathrm{E}, \mathrm{G}))
$$

都典范同构于从 $E \times F$ 到 G 中的 Z-双线性映射 f 所成的 Z-模，这些映射满足 $f(\alpha x, y) = \alpha f(x, y)$ 和 $f(x, y\beta) = f(x, y)\beta$ （对于 $\alpha \in A$ , $\beta \in B$ , $x \in E$ , $y \in F$ ）。

## 解答

题面开头的“右 $A$-模”应按两个 Hom 的定义读作“右 $B$-模”。在此条件下，第一个映射将 $u$ 送到 $(x,y)\mapsto u(x)(y)$，第二个将 $v$ 送到 $(x,y)\mapsto v(y)(x)$。$A$ 与 $B$ 在双模 $G$ 上的作用相容，故两式分别在固定一变量时满足相应线性性，并对两个变量都可加。

反过来，对满足条件的 $f$，固定 $x$ 得到右 $B$-线性的 $y\mapsto f(x,y)$，所得 $x$ 的函数由另一条件而左 $A$-线性。固定 $y$ 得到第二种构造。两个过程分别与前述求值互逆，且都保持加法。

---
