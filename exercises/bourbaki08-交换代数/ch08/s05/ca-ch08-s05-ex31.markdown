## 题面

**第 31 题**

设 $k$ 为一个域。

**a)** 设 A 为诺特、局部、完备且正则的 $k$-代数，其剩余域 $\kappa_{\mathrm{A}}$ 是 $k$ 的可分扩张。证明 A 形式光滑且同构于 $\kappa_{\mathrm{A}}[[\mathbf{T}_{1}, ..., \mathbf{T}_{n}]]$。

**b)** 设 B 为有限型 $k$-代数，$\mathfrak{p} \in \operatorname{Spec}(\mathbf{B})$ 为光滑点（p.97, 习题 23）。证明 $\hat{\mathbf{B}}_{\mathfrak{p}}$ 是形式光滑的 $k$-代数。

**c)** 设 $\kappa$ 为 $k$ 的有限生成扩张，且 $n\in\mathbf{N}$。证明存在形式光滑的 $k$-代数，其剩余域为 $\kappa$，维数为 $n$。

**d)** 设 A 为形式光滑的 k-代数，其剩余域 $\kappa_{A}$ 不是 k 的可分扩张。证明 A 作为 k-代数不同构于 $\kappa_{A}[[T_{1},...,T_{n}]]$。

## 解答

**(a)** 由习题 29 得 $A\simeq K[[T_1,\ldots,T_n]]$ 作为 $k$-代数，其中 $K=\kappa_A$，$n=\dim A$。若 $k'/k$ 有限，由选取有限 $k$-基可逐系数核实
$$
A\otimes_k k'\simeq (K\otimes_k k')[[T_1,\ldots,T_n]].
$$
由于 $K/k$ 可分，$K\otimes_k k'$ 约化，又是有限维 $K$-代数，故为有限多个域的乘积。对应的形式幂级数环是有限多个正则局部环的乘积，正则，故 $A$ 形式光滑。

**(b)** 令 $R=B_{\mathfrak p}$，$\mathfrak m$ 是它的极大理想。任取有限扩张 $k'/k$。$R'=R\otimes_k k'$ 依光滑性正则，且是有限自由 $R$-模。基变换与 $\mathfrak m$-进完备化交换（对有限自由模逐分量取逆极限），因此
$$
\widehat R\otimes_k k'\simeq \varprojlim_j R'/(\mathfrak m R')^j.
$$
$R'$ 是半局部环，各极大理想在 $\mathfrak m$ 上方，且 $\sqrt{\mathfrak m R'}$ 是这些极大理想的交。此交的幂和 $\mathfrak m R'$ 的幂互相共尾。中国剩余定理给出右侧为各极大理想局部环的完备化之有限直积。Noether 正则局部环的完备化仍正则（维数和嵌入维数保持），所以 $\widehat R$ 满足所需性质。

**(c)** 题面允许任意维数 $n$，在给定剩余域时有反例。取 $k=\mathbf F_p(s,t)$，$K=k(s^{1/p},t^{1/p})$，令 $n=1$。若存在这样的 $A$，$D=A\otimes_k K$ 应是正则局部环，且为 $A$ 的有限整扩张。它确是局部环，因为 $K/k$ 纯不可分，维数与 $A$ 相同，等于一。但
$$
D/\mathfrak m_A D=K\otimes_k K
 \simeq K[\epsilon,\delta]/(\epsilon^p,\delta^p)
$$
的嵌入维数为二，而商环的嵌入维数不可能超过 $D$ 的嵌入维数一，矛盾。$n=0$ 时只要 $K/k$ 不可分，也已是反例。

对任意有限生成 $K/k$，构造本身在充分大的维数成立。用 $m$ 个元素生成 $K$ 为域，使它成为 $k[X_1,\ldots,X_m]$ 某素理想 $\mathfrak p$ 的剩余域。该局部环维数为 $m-\operatorname{trdeg}_k K$，点光滑，因为多项式环及其局部化在任意扩域后正则。用 (b) 取完备化得到此维数的例子。再添形式变量可达到任意更大维数，且有限扩域与添形式变量交换，正则性保持。

**(d)** 若 $K/k$ 不可分，则 $K\otimes_k k^{p^{-\infty}}$ 非约化。取非零幂零元所用的有限纯不可分子扩张 $k'/k$，就有 $K\otimes_k k'$ 非约化：有限张量中的这个元素及其幂的等式可在有限阶段实现，且扩域的张量映射单射。于是 $(K\otimes_k k')[[T_1,\ldots,T_n]]$ 非约化，因而不正则。由 (a) 的逐系数换底同构，若 $A$ 与 $K[[T_1,\ldots,T_n]]$ 是 $k$-同构，就与 $A$ 的形式光滑性矛盾。

---
