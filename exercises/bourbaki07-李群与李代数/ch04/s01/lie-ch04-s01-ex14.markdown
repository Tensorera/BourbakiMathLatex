## 题面

**第 14 题** \*

设 $(\mathbf{W},\mathbf{S})$ 为 Coxeter 系统，$(\Gamma ,f)$ 为其 Coxeter 图。令 $k$ 为一个整数 $\geqslant 3$。若 $a$ 是 $\Gamma$ 的一条边，则置 $f_{k}(a) = f(a)$（当 $f(a)\neq \infty$ 时），并置 $f_{k}(a) = k$（当 $f(a) = \infty$ 时）。令 $(\mathrm{W}_k,\mathrm{S})$ 为 Coxeter 图等于 $(\Gamma ,f_k)$ 的 Coxeter 系统（第 V 章，§4，第 3 项命题 4 的推论）。证明存在唯一的同态 $\varphi_{k}$，从 W 到 $\mathbf{W}_k$，在 S 上诱导恒等映射。证明若 $k$ 整除 $k^{\prime}$，则存在唯一的同态 $\varphi_{k,k^{\prime}}$，从 $\mathbf{W}_{k^{\prime}}$ 到 $\mathbf{W}_k$，满足 $\varphi_{k} = \varphi_{k,k^{\prime}}\circ \varphi_{k^{\prime}}$。证明同态 $(\varphi_{k})$ 从 W 到 $\mathbf{W}_k$ 的射影极限是单射（使用习题 13）$c)$，但一般不是满射（例如在无限二面体群的情形）。*

## 解答

将各 $s$ 保持不变满足目标表示的全部原有限关系，故有 $\varphi_k$；若 $k\mid k'$，新增关系 $(ss')^{k'}=1$ 已由 $(ss')^k=1$ 推出，给出相容的过渡同态。唯一性均来自生成元。

非负长度 $r$ 的约化词代表 $w\ne1$ 时，选 $k>r$。若该词在 $W_k$ 不约化，由习题 13(c) 它可经编织得到相邻重字。但每一步只涉及长度至多 $r$ 的编织，故不可能用新引入的长度 $k$ 关系。这些操作在原群也适用，矛盾。因此 $\varphi_k(w)\ne1$，到逆极限的同态单射。无限二面体情形，旋转子群的有限商是 $\mathbf Z/k$，其逆极限包含不可数的 $\mathbf Z_2$：用各 $k$ 的二的幂部分取相应二进截断、奇部取零，经中国剩余定理拼接。原群可数，故一般不满。

---
