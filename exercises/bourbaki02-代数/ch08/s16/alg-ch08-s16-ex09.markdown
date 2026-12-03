## 题面

设 G 是一个有限群，M 是一个 Z[G]-模。用 $N_{G}$ 表示从 M 到 M 的同态 $m \mapsto \sum_{g} gm$；它的像包含在 M 的由不变元素所成的子模 $M^{G}$ 中。设 $\mathrm{T}_{\mathrm{G}}(\mathrm{M})$ 是商群 $\mathrm{M}^{\mathrm{G}}/\mathrm{N}_{\mathrm{G}}(\mathrm{M})$。a) 设 $c \in \mathrm{Z}^{2}(\mathrm{G}, \mathrm{M})$。证明元素 $\sum_{h} c(h, g)$ 属于 $M^{G}$；我们把它在 $\mathrm{T}_{\mathrm{G}}(\mathrm{M})$ 中的类记作 $\theta_{c}(g)$。证明 $\theta_{c}$ 是从 G 到 $\mathrm{T}_{\mathrm{G}}(\mathrm{M})$ 的一个同态，且当 $c \in \mathrm{B}^{2}(\mathrm{G}, \mathrm{M})$ 时它为零。由此推出一个同态 $\theta_{\mathrm{M}} : \mathrm{H}^{2}(\mathrm{G}, \mathrm{M}) \to \mathrm{Hom}(\mathrm{G}, \mathrm{T}_{\mathrm{G}}(\mathrm{M}))$。

b) 设 $u: M \to N$ 是 Z[G]-模的一个同态，并设 $\widetilde{u}: T_{G}(M) \to T_{G}(N)$ 是由 u 诱导的同态。证明我们有 $\theta_{\mathrm{N}} \circ \mathrm{H}^{2}(u) = \mathrm{Hom}(1_{\mathrm{G}}, \widetilde{u}) \circ \theta_{\mathrm{M}}$。c) 从现在起假设 G 是循环的；设 $\sigma$ 是 G 的一个生成元，并用 n 表示它的阶。 设 $\chi \in \mathrm{Hom}(G, \mathbf{Z}/n\mathbf{Z})$ 是把 $\sigma$ 映为 1 的类的同态，并设 $\lambda \in H^{2}(G, \mathbf{Z})$ 是它在伴随于正合列 $0 \to Z \to Z \to Z/nZ \to 0$ 的连接同态下的像。证明 $\lambda$ 是元素 $\varepsilon \in Z^{2}(G, \mathbf{Z})$ 的类，该元素满足：对 $0 \leqslant p < n$ 与 $0 \leqslant q < n$，像 $\varepsilon(\sigma^{p}, \sigma^{q})$ 当 $p + q < n$ 时等于 0，当 $p + q \geqslant n$ 时等于 1。对 $m \in M^{G}$，用 $h_{m}$ 表示一个 Z[G]-线性映射（从 Z 到 M 的），它满足 $h_{m}(1) = m$。证明 $H^{2}(h_{m})(\lambda)$ 在 $\theta_{M}$ 下的像等于 m 的类，从而 $\theta_{M}$ 是满射。

$d$ ) 证明 $\theta_{\mathrm{M}}$ 是一个同构。（设 $c\in \mathbf{Z}^2 (\mathrm{G},\mathrm{M})$。证明我们可以假设 $c(g,1) = c(1,g) = 1$（对每个 $g\in \mathrm{G}$），并确定 $d^1$ 在元素 $b$ 与 $a_{m}$ $(m\in \mathrm{M})$（$\mathrm{C}^1 (\mathrm{G},\mathrm{M})$ 中的）处的像，这两个元素由 $b(\sigma^{p}) = \sum_{i = 0}^{p - 1}c(\sigma^{i},\sigma)$ 与 $a_{m}(\sigma^{p}) = \sum_{i = 0}^{p - 1}\sigma^{i}m.)$ 定义。）

## 解答

a) 写 $s(g)=\sum_h c(h,g)$。对 $(k,h,g)$ 写二次闭链恒等式，对 $h$ 求和并用群乘法置换指标，得到 $ks(g)=s(g)$。再对 $(h,g,k)$ 求和，得 $s(g)+s(k)-s(gk)=N_G c(g,k)$。若 $c=db$，直接求和得 $s(g)=N_G b(g)$。故良定义到所述同态群。

b) $u$ 与求和、$G$-作用和范数交换，所以 $s_{uc}(g)=u(s_c(g))$；过商即所求自然性。

c) 将 $\chi(\sigma^p)$ 提升为 $0\le p<n$ 的整数。其微分是 $n$ 乘进位函数 $\varepsilon(p,q)$，所以连接像由 $\varepsilon$ 代表。对 $\sigma$ 求和 $\sum_{p=0}^{n-1}\varepsilon(p,1)=1$，故 $\theta_M(H^2(h_m)(\lambda))(\sigma)=m\bmod N_GM$，即满射。

d) 这里用加法记号，正规化应为 $c(g,1)=c(1,g)=0$。确实，闭链律给 $c(1,g)=c(1,1)$、$c(g,1)=g c(1,1)$，减去常值一次上链的边界可得零。令 $s=\sum_i c(\sigma^i,\sigma)$。由题给的 $b$ 定义，$(db)(\sigma^p,\sigma)=-c(\sigma^p,\sigma)+\varepsilon(p,1)s$。正规化二次闭链由第二变元为 $\sigma$ 的所有值确定（在 $(g,\sigma^q,\sigma)$ 上用闭链律归纳），故 $c+db=\varepsilon s$。对 $a_m$ 直接求和得 $da_m=\varepsilon N_Gm$。所以若 $\theta_M([c])=0$，$s=N_Gm$，从而 $c$ 是边界。

---
