## 题面

拓扑空间 X 称为局部仿紧的，如果 X 的每个点都有一个闭邻域，它是 X 的一个仿紧子空间。

a) 证明局部仿紧空间是完全正则的。

b) 在习题 26 b) 中定义的紧空间 $Y_{0} \times Z$ 中，设 H 是由点 $(b, y)$ （其中 y < c）组成的集的余集。证明 H 正规但非局部仿紧[参看第 I 章，§ 9，习题 12 b)]。

c) 设 X 是拓扑空间，$\Phi$ 是 X 的一个由 X 的仿紧子空间闭集组成的覆盖，使得每个 $A \in \Phi$ 都在 X 中有一个属于 $\Phi$ 的邻域。设 $X'$ 是 X 与一个点 $\omega$ 组成的和集；在 $X'$ 上如下定义拓扑：取 x 在 X 中的全体邻域所成之集，作为 $x \in X$ 在 $X'$ 中的基本邻域系，而 $\omega$ 在 $X'$ 中的基本邻域系则取为由 $\Phi$ 的集的余集所生成的滤子基[参看习题 20 c)]。证明 $X'$ 是仿紧的。

## 解答

**a)** 仿紧 Hausdorff 空间正规，故可一致化。对每个点使用它的仿紧闭邻域，§1 习题 14 给出 $X$ 可一致化。还需验证 Hausdorff：对不同点 $x,y$，取 $x$ 的仿紧闭邻域 $F$。若 $y\notin F$，用 $\operatorname{int}F$ 和 $X\setminus F$ 分开；若 $y\in F$，先在 Hausdorff 子空间 $F$ 分开，再把 $y$ 的相对开邻域延为 $X$ 的开集，同时把 $x$ 的开邻域限制于 $\operatorname{int}F$，仍不交。故 $X$ 完全正则。

**b)** 用习题 26 b) 的记号，$H=(Y\times[0,\omega])\cup\{p\}$，$p=(\omega_1,\omega)$。设两个不交闭集需要分离，给 $p$ 选开闭基本邻域
\[
T=H\cap((\alpha,\omega_1]\times[n,\omega]),
\]
使其避开其中不含 $p$ 的一集。余集 $H\setminus T$ 是有限个开闭层 $Y\times\{k\}$（$k<n$）与一个开闭紧块 $[0,\alpha]\times[n,\omega]$ 的拓扑和。它们均正规（$Y$ 由习题 4），故可在余集分离两个闭集的迹，再把 $T$ 并入允许的一侧。故 $H$ 正规。若 $F$ 是 $p$ 的任一闭邻域，它包含某个这样的 $T$，从而对任一固定有限 $k\ge n$，闭子空间 $(\alpha,\omega_1[\times\{k\}$ 位于 $F$ 中。该尾段可数紧而非紧，故非仿紧。仿紧空间的闭子空间仿紧，所以 $F$ 不能仿紧，$H$ 非局部仿紧。

**c)** 按题给方式，$\omega$ 的基本邻域是 $X'$ 非空部分
\[
\{\omega\}\cup\left(X\setminus\bigcup_{i=1}^m A_i\right),\qquad A_i\in\Phi.
\]
这样的集合在 $X$ 中的迹为开，因此与原空间的邻域确实定义一个拓扑，且 $X$ 为开子空间。题设保证每个点有某个成员的闭邻域，因此 $X$ 是 Hausdorff，证明同 a)；对 $x\in A\in\Phi$，取 $A$ 的闭邻域 $B\in\Phi$，用 $\operatorname{int}_X B$ 与 $B$ 的余集分开 $x$ 及 $\omega$。所以 $X'$ Hausdorff。

取 $X'$ 的任一开覆盖，选含 $\omega$ 的成员 $U$，则 $X'\setminus U\subset\bigcup_{i=1}^m A_i$。选 $B_i\in\Phi$ 使 $A_i\subset\operatorname{int}_X B_i$，置 $K=\bigcup_i B_i$。各 $B_i$ 在 $X'$ 中闭，故 $K$ 闭；由习题 20 c) 的有限闭并论证，$K$ 仿紧。原覆盖在 $K$ 上的限制有局部有限闭加细，各成员也在 $X'$ 中闭，且因 $K$ 闭而在 $X'$ 中局部有限。再添闭集 $X'\setminus\operatorname{int}_X K\subset U$，便得全空间的局部有限闭加细。由第 5 目引理 6，$X'$ 仿紧。

---
