## 题面

拓扑空间 X 中的集合 A 称为几乎开集，如果存在 X 中的开集 U，使 $U \cap C A$ 与 $A \cap C U$ 都是贫集。

a) 几乎开集的补集是几乎开集。

b) 几乎开集的任意可数并是几乎开集。

c) 试证下列命题等价：$\alpha$ ) A 是几乎开集；$\beta$ ) 存在 X 的贫子集 M，使 A∩CM 在子空间 X---M 中既开又闭；$\gamma$ ) 存在集合 G⊂A，它是 X 中开集的可数交，且 A---G 在 X 中是贫集；$\delta$ ) 存在集合 F⊃A，它是 X 中闭集的可数并，且 F---A 在 X 中是贫集；$\zeta$ ) 集合 D(A)∩D(X---A)（习题 3）在 X 中无处稠密；$\theta$ ) 集合 D(A)∩CA 在 X 中是贫集。[利用习题 3a) 与 3b) 证明 $\alpha)\Longrightarrow\zeta)\Longrightarrow\theta)\Longrightarrow\alpha$。] d) 设 X、Y 是两个拓扑空间，且 X 或 Y 之一的拓扑具有可数基。则 X × Y 中形如 $\mathbf{A} \times \mathbf{B}$ 的子集是几乎开集，当且仅当 $\mathbf{A}$ 与 $\mathbf{B}$ 都是几乎开集，或者其中之一是贫集[利用 $\zeta$ )，即 $c$ 中的相应断言]。

## 解答

**a)** 几乎开等价于与某开集 $U$ 的对称差为贫集。$X\setminus U$ 与开集 $X\setminus\bar U$ 的对称差包含于无处稠密的 $\partial U$，因此取余集保持该性质。

**b)** 若 $A_n\triangle U_n$ 都贫，则 $(\bigcup_n A_n)\triangle(\bigcup_n U_n)\subset\bigcup_n(A_n\triangle U_n)$ 也贫，故可数并保持该性质。

**c)** $\alpha\Rightarrow\beta$：若 $A\triangle U$ 贫，将它和 $\partial U$ 一并放进 $M$。在 $X\setminus M$ 中，$U$ 与 $\bar U$ 的迹相同，所以它与 $A$ 的共同迹开闭。反过来，若 $\beta$ 成立，选开 $U$ 表示 $A$ 在 $X\setminus M$ 中的开迹，则 $A\triangle U\subset M$，故 $\alpha$。

若 $\alpha$，可将 $A\triangle U$ 放入一个贫 $F_\sigma$ 集 $M'$（取可数个无处稠密集的闭包）。$G=U\setminus M'$ 是包含于 $A$ 的 $G_\delta$ 集，且 $A\setminus G$ 贫，故 $\gamma$。反过来，开集、可数交及添删贫集保持几乎开，由 a)、b) 得 $\gamma\Rightarrow\alpha$。取余集得到与 $\delta$ 的等价。

若 $A\triangle U$ 贫，由习题 3 a)、b) 及单调性有 $D(A)=D(U)$、$D(X\setminus A)=D(X\setminus U)$。它们的交包含于 $\bar U\cap(X\setminus U)=\partial U$，故 $\alpha\Rightarrow\zeta$。由习题 3 c)，$(X\setminus A)\setminus D(X\setminus A)$ 贫。若 $\zeta$ 成立，$D(A)\setminus A$ 包含在此贫集和 $D(A)\cap D(X\setminus A)$ 的并，故 $\theta$ 成立。若 $\theta$，再由习题 3 c) 得 $A\triangle D(A)$ 贫，而 $D(A)$ 闭，故由 a) 及闭集为几乎开可得 $\alpha$。

**d)** 若一个因子贫，由习题 5 c) 乘积贫，因而几乎开。若两者均几乎开且分别与开 $U,V$ 相差贫集，其乘积与 $U\times V$ 的对称差包含于 $((A\triangle U)\times Y)\cup(X\times(B\triangle V))$，为贫集。

反过来，设乘积几乎开且两因子不贫。由习题 3，$D(A),D(B)$ 非空且是各自内部的闭包，因而内部非空。对有限并，$D(C_1\cup C_2)=D(C_1)\cup D(C_2)$，因为若在右边之外可对两者各取见证邻域再相交。令 $A^c=X\setminus A$、$B^c=Y\setminus B$。由这个并公式和习题 5 d)，
\[
D(A\times B)\cap D((A\times B)^c)
=\bigl(D(A)\cap D(A^c)\bigr)\times D(B)
 \ \cup\ D(A)\times\bigl(D(B)\cap D(B^c)\bigr).
\]
这里用到 $D(A)\subset D(X)$、$D(B)\subset D(Y)$。由 $\zeta$，左式无处稠密；因 $D(A),D(B)$ 内部非空，用习题 4 a) 分别得两个因子的 $D$-交都无处稠密。再用 $\zeta$ 的等价，得 $A,B$ 均几乎开。

---
