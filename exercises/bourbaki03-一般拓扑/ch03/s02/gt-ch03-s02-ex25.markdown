## 题面

设 G 是一个拓扑群，K 是 G 的一个正规子群，$\varphi$ 是典范映射 $G \rightarrow G/K$ 。设 f 是拓扑群 H 到 G 中的一个连续同态，使得 $f(H)$ 的每个元素与 K 的每个元素交换。则 $(y, z) \rightarrow f(y)z$ 是 $H \times K$ 到 G 中的一个连续同态 g 。g 是 $H \times K$ 到 G 中的一个严格态射，当且仅当 $\varphi \circ f$ 是 H 到 G/K 中的一个严格态射。

## 解答

交换假设保证 $g((y,z)(y',z'))=g(y,z)g(y',z')$，连续性由乘法与 $f$ 连续得到。写 $A=f(H)K=g(H\times K)$。它在 $\varphi$ 下饱和，所以限制的商映射 $A\to\varphi(A)$ 开。若 $g$ 严格，则 $\varphi g$ 对其像开，而 $(\varphi f)(U)=(\varphi g)(U\times K)$ 对每个开 $U\subset H$ 成立，故 $\varphi f$ 严格。

反过来，令 $U,V$ 分别是 $H,K$ 的单位元邻域。取 $G$ 的开邻域 $W$ 使 $W\cap K\subset V$，再取开 $W_1$ 使 $W_1^{-1}W_1\subset W$。取 $H$ 中开邻域 $U_0\subset U$，使 $f(U_0)\subset W_1$。因 $\varphi f$ 严格，$(\varphi f)(U_0)$ 在 $\varphi(A)$ 中为开邻域。故
$$
A\cap W_1\cap\varphi^{-1}((\varphi f)(U_0))
$$
是 $A$ 中的开邻域。对其中的 $x$，取 $h\in U_0$ 使 $\varphi(x)=\varphi(f(h))$，则 $f(h)^{-1}x\in K\cap W_1^{-1}W_1\subset V$。所以 $g(U\times V)$ 含一个 $A$ 的单位元邻域。平移即证 $g$ 对 $A$ 开，故严格。

---
