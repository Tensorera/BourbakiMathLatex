## 题面

¶ 设 E 是域 K 上维数 ≥2 的向量空间。

(a) 证明射影群 PGL(E) 与线性群 GL(E) 对其中心（同构于 K 的中心乘法群，参见 § 1，习题 26）的商群典范同构。

(b) 设 $\mathbf{PSL}(\mathbf{E})$ 表示群 $\mathbf{SL}(\mathbf{E})$ 在 $\mathbf{PGL}(\mathbf{E})$ 中的典范像；它是 $\mathbf{PGL}(\mathbf{E})$ 的一个正规子群，包含 $\mathbf{PGL}(\mathbf{E})$ 的换位子群（当 $\mathbf{E}$ 有限维时）。证明 $\mathbf{PSL}(\mathbf{E})$ 是 $\mathbf{P}(\mathbf{E})$ 的一个双传递（参见 I，§ 5，习题 14）置换群。

(c) 设 $a \neq 0$ 是 $\mathbf{E}$ 的一个元素，并设 $e = \pi(a) \in \mathbf{P}(\mathbf{E})$ （用 § 9 第 6 号的记号）。证明形如 $x \mapsto x + a\phi(x)$ （其中 $\phi \in \mathbf{E}^*$ 满足 $\phi(a) = 0$ ）的平延组成 $\mathbf{SL}(\mathbf{E})$ 的一个交换子群；若 $\Gamma_e$ 是该子群在 $\mathbf{PSL}(\mathbf{E})$ 中的像，则 $\Gamma_e$ 是子群 $\Phi_e$ （ $\mathbf{PSL}(\mathbf{E})$ 中使 $e$ 不变的子群）的正规子群。还证明与 $\Gamma_e$ 共轭的子群（在 $\mathbf{PSL}(\mathbf{E})$ 中）的并生成 $\mathbf{PSL}(\mathbf{E})$ 。

(d) 设 $\Sigma$ 是一个集合 F 上的本原群（I，§ 5，习题 13），它等于其换位子群。假设存在一个元素 $c \in \mathbf{F}$ ，使得子群 $\Phi_c$ （ $\Sigma$ 的、使 $c$ 不变的子群）包含一个交换正规子群 $\Gamma_c$ ，使得与 $\Gamma_c$ 共轭的子群（在 $\Sigma$ 中）的并生成 $\Sigma$ 。证明在这些条件下 $\Sigma$ 是单群。（设 $\Delta$ 是 $\Sigma$ 的一个异于单位元的正规子群；利用 I，§ 5，习题 17，证明 $\Sigma = \Delta$ . $\Phi_c = \Delta$ . $\Gamma_c$ 并利用 $\Gamma_c$ 交换这一事实，推出 $\Sigma$ 中的每个换位子都包含在 $\Delta$ 中。）

(e) 由 (c)、(d) 和习题 13(c) 推出，群 $\mathbf{PSL}(\mathbf{E})$ 是单群，除非 $\dim \mathbf{E} = 2$ 且 $\mathbf{K}$ 有 2 个或 3 个元素。

$^{*}(f)$ 若 $\dim E = n + 1$ 且 K 是含 q 个元素的域，证明 PGL(E) 的阶为

$$
(q ^ {n + 1} - 1) (q ^ {n + 1} - q) \dots (q ^ {n + 1} - q ^ {n - 1}) q ^ {n}
$$

（利用(a)、§9的习题9(a)，以及K必然是交换域这一事实（V，§11，习题14和VIII，§11，第1号，定理1））。\*

(g) 证明：若 $\dim \mathbf{E} = 2$ 且 $\mathbf{K}$ 是含 2 个（相应地，3 个）元素的域，则 $\mathbf{PSL}(\mathbf{E})$ 同构于对称群 $\mathfrak{S}_3$ （相应地，交错群 $\mathfrak{A}_4$ ）。（把 $\mathbf{PSL}(\mathbf{E})$ 看作 $\mathbf{P}(\mathbf{E})$ 的一个置换群，注意它包含每个对换（相应地，每个循环（ $a b c$ ）），并利用 $f$ 。）

(h) 证明除 (g) 所考虑的情形外， $\mathbf{SL}(\mathbf{E})$ 的每个异于 $\mathbf{SL}(\mathbf{E})$ 的正规子群都包含在 $\mathbf{SL}(\mathbf{E})$ 的中心中（利用 (d) 以及每个平延都是 $\mathbf{SL}(\mathbf{E})$ 中的一个换位子（习题 13(c)））。

## 解答

**(a)** $\operatorname{PGL}(E)$ 按定义是 $\operatorname{GL}(E)$ 在一维子空间上的像。若 $g$ 保持每条一维子空间，比较两个基元与其和的像，知 $g$ 在所有基元上采用同一右系数 $c$。再比较 $e_i\lambda+e_j$ 所生成的直线，得 $c\lambda=\lambda c$。所以核恰为中心位似群，也就是 $\operatorname{GL}(E)$ 的中心，从而有题求同构。

**(b)** $\operatorname{SL}(E)$ 由平延生成，而线性共轭保持平延，故其射影像正规。有限维时 $F=\operatorname{GL}(E)$，故由习题 13(b) 知它包含射影群的换位子群。为证明双传递性，先用习题 12(a) 把第一条直线送到目标。固定其一个非零向量 $a$，取补空间 $L$。若 $\dim L\ge2$，由 12(a) 在 $L$ 上用平延的积把第二点代表元的 $L$ 分量送到目标代表元的 $L$ 分量，并固定 $a$ 延拓。若 $\dim L=1$，可通过更换第二条目标直线的非零代表，使这两个分量本来就相同。此后两代表只差 $a$ 的倍数，可用方向为 $a$ 的平延消去差，且该平延保持 $a$。于是两点有序对可以任意对应。

**(c)** 这些平延的复合对应形式 $\phi$ 的相加，因为 $\phi(a)=0$ 使交叉项消失。若线性变换 $g$ 保持 $aK$，写 $g(a)=a\lambda$，则共轭后形式变为 $\lambda\phi g^{-1}$，仍消去 $a$。故 $\Gamma_e$ 在稳定子中正规。由传递性，每个以某一条直线为方向的平延的射影像，都属于相应的共轭子群。所有平延生成 $\operatorname{SL}(E)$，故这些共轭子群生成 $\operatorname{PSL}(E)$。

**(d)** 令 $\Delta\ne1$ 为正规子群。它的轨道构成不变分划。由本原性及 $\Sigma$ 作用忠实，轨道不可能全为单点，故 $\Delta$ 传递。于是 $\Sigma=\Delta\Phi_c$。在商群 $\Sigma/\Delta$ 中，每个 $\Gamma_c$ 的共轭像都等于 $\Gamma_c$ 自身的像，因为任何共轭元可用 $\Phi_c$ 的元素代表，而 $\Phi_c$ 正规化它。由生成假设，整个商等于这个交换子群的像，因此是交换群。$\Sigma$ 等于自身的换位子群，所以没有非平凡交换商，得 $\Delta=\Sigma$。

**(e)** 双传递蕴含本原，因为一个包含两个不同点的不变分划块在稳定其中一个点的群作用下必须包含所有点。非例外时，习题 13(c) 给出 $\operatorname{SL}(E)$ 完满，故其射影像也完满。由 (c)、(d)，射影像是单群。非恒等平延会移动某条直线，因此该群非平凡。

**(f)** 选择一组有序基的数目为 $\prod_{i=0}^{n}(q^{n+1}-q^i)$，也就是 $\operatorname{GL}(E)$ 的阶。有限除环交换，中心标量群有 $q-1$ 个元素，所以除以 $q-1$。最后一项 $q^{n+1}-q^n=q^n(q-1)$，约简即得题给表达式。

**(g)** 当 $q=2$ 时，射影直线上有三个点。对任一固定点，方向为该点的一个非恒等平延具有阶二，并且只固定这一点，因此交换其余两点。由此得到所有对换，群为 $S_3$。当 $q=3$ 时有四个点，各非恒等平延具有阶三，只固定其方向点，故为三轮换。对每个方向点，平延及其逆给出其余三个点上的两种三轮换，所以生成 $A_4$，而全部生成元都在 $A_4$ 中。

**(h)** 记 $G=\operatorname{SL}(E)$、$C=G\cap Z(\operatorname{GL}(E))$，则 $G/C=\operatorname{PSL}(E)$。若 $N\lhd G$ 且 $N\not\subseteq C$，由 (e)，$N$ 的像是整个射影群，故 $G=NC$。于是 $G/N$ 由中心子群 $C$ 的像生成，是交换群。习题 13(c) 的完满性迫使 $G/N=1$，即 $N=G$。所以每个真正规子群都包含于 $C$，从而包含于 $G$ 的中心。

---
