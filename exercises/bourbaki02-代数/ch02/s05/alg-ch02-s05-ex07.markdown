## 题面

设 $\rho: A \to B$ 是一个环同态。对每个左 B-模 $F$ ，定义典范的 B-模同态

$$
\mathbf {F} \rightarrow \tilde {\rho} (\rho_ {*} (\mathbf {F}))
$$

并证明若 E 是一个左 A-模，则复合映射

$$
\begin{array}{r l} & {\tilde {\rho} (\mathbf {E}) \to \tilde {\rho} (\rho_ {*} (\tilde {\rho} (\mathbf {E}))) \to \tilde {\rho} (\mathbf {E})} \\ & {\rho_ {*} (\mathbf {F}) \to \rho_ {*} (\tilde {\rho} (\rho_ {*} (\mathbf {F}))) \to \rho_ {*} (\mathbf {F})} \end{array}
$$

是恒等映射。

## 解答

题面第一处箭头方向与后续两个复合相反。对左 $B$-模 $F$，所需的典范 $B$-线性映射是
$$
\epsilon_F:B\otimes_A\rho_*(F)\longrightarrow F,\qquad b\otimes f\longmapsto bf.
$$
它良定是因为 $(b\rho(a))f=b(\rho(a)f)$，并且显然保持左 $B$ 作用。反向的典范写法 $f\mapsto1\otimes f$ 只保证 $A$-线性，未必 $B$-线性。例如令 $A=k$、$B=k[t]$、$F=B/(t)$；则 $B\otimes_kF\simeq B$，任何 $B$-线性映射 $F\to B$ 都为零，因为其像被 $t$ 消去。所以也不能在一般情形选取 $\epsilon_F$ 的 $B$-线性截面。

对任意左 $A$-模 $E$，定义 $A$-线性映射 $\eta_E:E\to\rho_*(B\otimes_AE)$ 为 $e\mapsto1\otimes e$。第一所求复合是 $\epsilon_{B\otimes_AE}\circ(B\otimes_A\eta_E)$。它在任一纯张量上的作用为
$$
b\otimes e\longmapsto b\otimes(1\otimes e)\longmapsto b(1\otimes e)=b\otimes e.
$$
第二个复合是 $\rho_*(\epsilon_F)\circ\eta_{\rho_*(F)}$，把 $f$ 送到 $1\otimes f$ 再送到 $1f=f$。故两者都是恒等映射。

---
