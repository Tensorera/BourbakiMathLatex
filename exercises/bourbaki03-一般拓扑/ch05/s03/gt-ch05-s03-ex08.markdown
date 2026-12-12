## 题面

设 G 是拓扑群，H 是 G 的闭子群，含于 G 的中心，并且存在连续满射同态 $\varphi: \mathbf{R} \to \mathbf{G} / \mathbf{H}$ 。证明 $\mathbf{G}$ 是交换的[若 $a_0$ 是 $\mathbf{G}$ 中不属于 $\mathbf{H}$ 的元素，注意存在元素序列 $(a_n)$ （$\mathbf{G}$ 中的）与元素序列 $(c_n)$ （$\mathbf{H}$ 中的），使得 $a_n = c_n a_{n+1}$ ，并且 $\mathbf{G}$ 的子群——由 $\mathbf{H}$ 与诸 $a_n$ 生成——在 $\mathbf{G}$ 中稠密]。

## 解答

若 $G$ Hausdorff，令 $q:G\to G/H$ 为商映射。取 $t\ne0$，且 $\varphi(t)\ne e$（若商平凡，$G=H$ 已交换）。为 $\varphi(t/n!)$ 选提升 $a_n$。因
$q(a_n)=q(a_{n+1}^{\,n+1})$，实际递推关系是 $a_n=c_n a_{n+1}^{\,n+1}$，$c_n\in H$，印本提示漏了幂。因 $H$ 中央，子群 $H\langle a_n\rangle$ 交换，且依此关系构成递增族。其并包含 $H$，在商中的像包含 $\varphi(t\mathbb Q)$，故稠密（由 $t\mathbb Q$ 在 $\mathbb R$ 中稠密及 $\varphi$ 连续满射）。商映射开且该并饱和，故它在 $G$ 中稠密。Hausdorff 群中交换子群的闭包仍交换，因为交换条件是到闭单点 $e$ 的连续等式。因此 $G$ 交换。

若“拓扑群”允许非 Hausdorff 群，则题面须补上述分离性。取两个独立的有理线性函数 $\ell_1,\ell_2:\mathbb R\to\mathbb Q$，在 $\mathbb R^2$ 上定义
$(x,s)(y,t)=(x+y,s+t+\ell_1(x)\ell_2(y))$。
双线性保证结合，独立性保证它不交换。沿第一投影拉回通常实拓扑，这是群拓扑；$H=\{0\}\times\mathbb R$ 闭且中央，商是通常加法群 $\mathbb R$。取 $\varphi$ 为恒等即为反例。

---
