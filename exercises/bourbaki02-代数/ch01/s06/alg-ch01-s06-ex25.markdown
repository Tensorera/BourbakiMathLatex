## 题面

设 $\phi: G \to G'$ 是有限群之间的一个满同态；设 $P$ 是一个西罗 $p$-子群（属于 $G$）。

(a) 设 $\mathbf{P}_1$ 是一个西罗 $p$-子群（$\mathbf{G}$ 的），满足 $\phi(\mathbf{P}) = \phi(\mathbf{P}_1)$。证明存在一个元素 $x$（属于 $\phi$ 的核），使得 $\mathbf{P}_1 = x\mathbf{P}x^{-1}$。

(b) 设 N（相应地 N'）为 P（相应地 $\phi(\mathrm{P})$）在 G（相应地 G'）中的正规化子。证明 $\phi(\mathrm{N}) = \mathrm{N}'$。特别地，如果 $G'$ 的阶不被 p 整除，则 $\phi(\mathrm{P}) = \{e\}$ 且 $\phi(\mathrm{N}) = \mathrm{G}'$。

## 解答

**(a)** 令 $D=\phi^{-1}(\phi(P))$。$P,P_1$ 都包含于 $D$，且它们已是 $G$ 的西罗 $p$-子群，因而也是 $D$ 的西罗 $p$-子群。取 $g\in D$ 使 $P_1=gPg^{-1}$。选择 $u\in P$ 使 $\phi(u)=\phi(g)$。则 $x=gu^{-1}\in\ker\phi$，而 $u$ 正规化 $P$，故 $xPx^{-1}=P_1$。

**(b)** 显然 $\phi(N)\subseteq N'$。给定 $y\in N'$，取 $g\in G$ 使 $\phi(g)=y$。由于 $y$ 正规化 $\phi(P)$，$P_1=gPg^{-1}$ 与 $P$ 的像相同。依 (a)，$P_1=xPx^{-1}$ 对某个 $x\in\ker\phi$ 成立。因此 $x^{-1}g\in N$ 且其像为 $y$，得 $\phi(N)=N'$。若 $p\nmid|G'|$，$p$-群 $\phi(P)$ 必平凡，它的正规化子即整个 $G'$。

---
