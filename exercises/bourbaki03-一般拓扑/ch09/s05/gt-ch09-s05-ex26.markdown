## 题面

¶ 设 X 是局部紧的可度量化空间，d 是与 X 的拓扑相容的度量，R 是 X 上的闭等价关系，其所有等价类都是紧的。则 X/R 是局部紧的（第 I 章，§ 10，命题 9）且可度量化（§ 4，习题 24）。

a) 对每一对点 $u, v$（属于 $\mathbf{X} / \mathbf{R}$），令

$$
\rho (u, v) = \sup _ {\varphi (x) = u} d (x, \overline {{\varphi}} ^ {1} (v)),
$$

其中 $\varphi : \mathbf{X} \to \mathbf{X} / \mathbf{R}$ 是典范映射，且对每个 $u \in \mathbf{X} / \mathbf{R}$，令

$$
\lambda (u) = \lim _ {v \rightarrow u, v \neq u} \sup _ {\rho (u, v)}.
$$

试证 $\lambda$ 在 X/R 上是上半连续的，且对每个 $\alpha > 0$，由点 $u \in \mathrm{X} / \mathrm{R}$ 中使 $\lambda(u) \geqslant \alpha$ 者组成的集是无处稠密的。[否则将存在 X 的紧子集 K 与 K 中点的无穷序列 $(x_n)$，使 $d(x_m, x_n) > \frac{1}{2} \alpha$（对 $m \neq n$）。] b) 由 a) 推出：存在 X/R 的稠密子集 M，它是 X/R 中开集的可数交，且对每个 $x \in \varphi^{-1}(M)$，x 在 X 中的每个邻域在 $\varphi$ 下的像是 $\varphi(x)$ 在 X/R 中的邻域（利用定理 1）。

## 解答

记 $q=\varphi$、$C_u=q^{-1}(u)$。将 $\lambda$ 理解为当 $v\to u$、$v\ne u$ 时 $\rho(u,v)$ 的上极限，孤立点处取零。因 $q$ 闭，若 $W$ 是包含 $C_u$ 的开集，则 $Z\setminus q(X\setminus W)$ 是 $u$ 的开邻域（$Z=X/R$），其中各纤维均包含于 $W$。特别地，当 $v\to u$ 时 $\rho(v,u)\to0$。此外
\[
\rho(v,w)\le \rho(v,u)+\rho(u,w)
\]
由逐点三角不等式及对各纤维取近似最短距离得到。

**a)** 若 $\lambda(u)<\alpha$，取 $\epsilon>0$ 使 $\lambda(u)+2\epsilon<\alpha$。在某个 $u$ 的开邻域 $O$ 中，$\rho(u,w)\le\lambda(u)+\epsilon$ 且 $\rho(v,u)<\epsilon$ 对所有 $v,w\in O$ 成立，因为第一条来自上极限（$w=u$ 时距离为零）、第二条来自闭映射性。因此在 $O$ 上，$\lambda(v)\le\lambda(u)+2\epsilon<\alpha$，这证明上半连续。

若闭集 $\{\lambda\ge\alpha\}$（$\alpha>0$）含非空开集 $U$，取 $u\in U$。紧纤维 $C_u$ 在局部紧的 $X$ 内有一个紧邻域 $K$（有限个相对紧开邻域的闭包之并）。由闭映射性，可取非空开集 $U_0\subset U$，其所有纤维都包含于 $K$。递归给定非空开集 $U_n\subset U_0$，取 $u_n\in U_n$。由 $\lambda(u_n)\ge\alpha$，存在 $v_n\in U_n$ 及 $x_n\in C_{u_n}$，使 $d(x_n,C_{v_n})>3\alpha/4$。再取 $v_n$ 的非空开邻域 $U_{n+1}\subset U_n$，使其纤维都避开 $\{x:d(x_n,x)\le\alpha/2\}$，这是闭映射性所保证。这样所有 $x_n$ 属于 $K$，且两两距离 $>\alpha/2$，反驳紧性。故 $\{\lambda\ge\alpha\}$ 无处稠密。

**b)** 令 $M=\bigcap_n\{\lambda<1/n\}$，由 a) 它是稠密开集的可数交，且由局部紧空间的贝尔性质确实稠密。若 $u\in M$、$x\in C_u$，给定 $x$ 的邻域 $W$，取 $\epsilon>0$ 使 $B(x,\epsilon)\subset W$。因为 $\lambda(u)=0$，所有足够近的 $v$ 有 $\rho(u,v)<\epsilon$，故其纤维与 $W$ 相交，亦即 $q(W)$ 含 $u$ 的邻域。$u$ 为孤立点时同样成立。

---
