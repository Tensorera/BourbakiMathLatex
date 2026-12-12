## 题面

¶ a) 设 X 是一个仿紧空间，其中每个点都有可数的基本邻域系，Y 是一个可数紧的正规空间（§ 2，习题 14）。证明 X × Y 是正规的。[设 A、B 是 X × Y 的两个不相交的闭子集；对每个 x ∈ X，证明存在 x 在 X 中的一个邻域 U\_x 及 Y 中两个开集 V\_x、W\_x，使得 $\overline{V}_x \cap \overline{W}_x = \emptyset$ ，且对每个 z ∈ U\_x 有 A(z) ⊂ V\_x 及 B(z) ⊂ W\_x；为证这一点，用反证法论证。设 (T\_λ)\_\{λ ∈ L\} 是 X 的一个局部有限开覆盖，它加细覆盖 (U\_x)\_\{x ∈ X\}，并设 (f\_λ) 是从属于 (T\_λ) 的一个单位分解；对每个 λ ∈ L，取 x\_λ 使 T\_λ ⊂ U\_\{x\_λ\}，并令 g\_λ 为 Y 到 [0, 1] 中的一个连续映射，它在 $\overline{V}_{x_λ}$ 上等于 0，在 $\overline{W}_{x_λ}$ 上等于 1；考虑 X × Y 上的函数 $\sum_{\lambda} f_\lambda(x) g_\lambda(y)$ 。]

b) 设 Y = [a, b[ 是第 I 章，§ 9，习题 12 中定义的局部紧空间，X = [a, b] 是在 Y 上加一个无穷远点所得的紧空间。Y 是正规的（习题 4）且可数紧（§ 2，习题 15），但乘积 X×Y 不是正规的（利用第 II 章，§ 4，习题 4）。

## 解答

**a)** 首先投影 $X\times Y\to X$ 是闭映射。若闭集 $F$ 的像的闭包含 $x$，取其递减可数邻域基 $U_n$ 及 $(x_n,y_n)\in F$ 使 $x_n\in U_n$。$(y_n)$ 有聚点 $y$，且 $x_n\to x$，故 $(x,y)$ 为该点列的聚点，属于 $F$，从而 $x$ 属于投影。

给定不交闭集 $A,B\subset X\times Y$，对每个 $x$，闭截面 $A(x),B(x)$ 在正规空间 $Y$ 中可选开邻域 $V_x,W_x$ 使闭包不交。对闭集 $A\cap(X\times(Y\setminus V_x))$ 与 $B\cap(X\times(Y\setminus W_x))$ 使用投影闭性，得 $x$ 的开邻域 $U_x$，使所有 $z\in U_x$ 有 $A(z)\subset V_x$ 且 $B(z)\subset W_x$。取仿紧性所给局部有限开加细 $(T_\lambda)$，及从属于它的单位分解 $(f_\lambda)$，令 $T_\lambda\subset U_{x_\lambda}$。正规性给出 $g_\lambda:Y\to[0,1]$，在 $\bar V_{x_\lambda}$ 为零、在 $\bar W_{x_\lambda}$ 为一。局部有限的和
\[
F(x,y)=\sum_\lambda f_\lambda(x)g_\lambda(y)
\]
连续且在 $A$ 上为零、在 $B$ 上为一，因为凡 $f_\lambda(x)\ne0$ 的项都有 $x\in U_{x_\lambda}$。故乘积正规。

**b)** 写 $Y=[0,\omega_1[$、$X=[0,\omega_1]$。前者是正规可数紧空间（习题 4 及 §2 习题 15）。在 $X\times Y$ 中，$A=\{(y,y):y\in Y\}$ 与 $B=\{\omega_1\}\times Y$ 闭且不交。若 $V$ 是 $B$ 的开邻域，从任意 $\alpha_0<\omega_1$ 开始，递归取 $\alpha_{n+1}>\alpha_n$ 使 $(\alpha_{n+1},\alpha_n)\in V$；可行是因为 $V$ 在 $(\omega_1,\alpha_n)$ 的第一坐标截面含一尾段。严格递增序列的上确界 $\eta<\omega_1$，而 $(\alpha_{n+1},\alpha_n)\to(\eta,\eta)\in A$，故 $V$ 必与每个 $A$ 的开邻域相交。于是乘积不正规。

---
