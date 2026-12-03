## 题面

设 $p$ 是一个素数，并设 $\mathbf{A}$ 表示形如 $r / s$ 的有理数组成的环，其中 $s$ 与 $p$ 互素（VII，第 48 页，习题 4）。

设 $u = (1,0)$ 和 $v = (0,1)$ 是向量空间 $E = Q^2$ （ $Q$ 上的）的典范基的元素。递归地定义一个元素序列 $u_n$ （ $E$ 中的）： $u_0 = u$ ，且 $u_{n}=pu_{n+1}+v$ 对 $n\geqslant0$ 。设 F 为由 v 和诸 $u_{n}$ 生成的 A-子模；证明 F 不是自由模，但不含非零可除子模（参见习题 6，a)）。

## 解答

原题递推不能给出所声称的反例。令 $w=u-v/(1-p)$，其中 $(1-p)^{-1}\in A$。由递推直接得 $u_n=p^{-n}w+v/(1-p)$，所以
$$
F=A v\oplus\mathbf Q w.
$$
$F$ 有限秩而非有限生成，故非自由，却含非零可除子模 $\mathbf Qw$。

若要获得题意中的反例，可在递推中将 $v$ 改为 $c_nv$，其中 $c_n\in\{0,\ldots,p-1\}$ 的选择使 $\alpha=\sum_{n\ge0}c_np^n\in\mathbf Z_p\setminus\mathbf Q$。令 $\alpha_n=\sum_{j<n}c_jp^j$，则 $u_n=p^{-n}(u-\alpha_nv)$，且修改后的 $F=\bigcup_n(Av+Au_n)$，投影到 $u$ 的系数给出商 $\mathbf Q$，仍非有限生成。对任何 $xu+yv\in F$，有 $y+x\alpha\in\mathbf Z_p$，因为在 $Av+Au_n$ 上 $\alpha-\alpha_n\in p^n\mathbf Z_p$。若该元素在 $\bigcap_k p^kF$，则 $y+x\alpha\in\bigcap_kp^k\mathbf Z_p=0$，由 $\alpha$ 无理可知 $x=y=0$。因此修改后的 $F$ 无非零可除子模。

---
