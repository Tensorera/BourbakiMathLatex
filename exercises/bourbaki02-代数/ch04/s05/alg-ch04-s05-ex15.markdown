## 题面

沿用练习 14 中的记号，设 E、F、G 为三个 k-模， $\sigma \in S(E, F)$，$\tau \in S(F, G)$，并假设 $\sigma$ 的阶为 $\geqslant 1$ 。级数 $\tau \circ A(\sigma) \in S(E, G)$ 称为 $\sigma$ 与 $\tau$ 的复合；记作 $\tau \circ \sigma$ 。

a) 设 $\varphi$ 是 E 到 F 的一个多项式律（练习 9），$\psi$ 是 F 到 G 的一个多项式律，并记 $\sigma_{\varphi}$ 与 $\sigma_{\psi}$ 分别为与 $\varphi$ 和 $\psi$ 相伴的级数。证明如果 $\varphi$ 的 0 次齐次分量为零，则 $\sigma_{\varphi}$ 的阶为 $\geqslant 1$，且 $\sigma_{\psi} \circ \sigma_{\varphi}$ 是与多项式律 $\psi \circ \varphi$ 相伴的级数。

b) 证明如果 $\sigma$ 的阶为 $\geqslant p$ 且 $\tau$ 的阶为 $\geqslant q$ ，则 $\tau \circ \sigma$ 的阶为 $\geqslant pq$ 。

c) 证明对每个整数 $p$，$(\tau \circ \sigma)^{(p)} = \tau^{(p)} \circ A(\sigma)$ 。由此推出，如果 $\tau$ 的阶为 $\geqslant 1$ 且 $H$ 是一个 $k$ -模，则对任意 $\rho \in S(G, H)$ 我们有 $(\rho \circ \tau) \circ \sigma = \rho \circ (\tau \circ \sigma)$ 。 d) 假设 $G$ 是一个 $k$ -代数。证明映射 $\tau \mapsto \tau \circ A(\sigma)$ 是代数 $S(F, G)$ 到代数 $S(E, G)$ 中的同态。

## 解答

**(a)** 零次分量为零意味着 $\sigma_\varphi$ 在 $\Gamma_0(E)$ 上为零，由第 11 题的构造可知其阶至少为 $1$。记 $\sigma=\sigma_\varphi$、$\tau=\sigma_\psi$。对通用输入 $u=\sum_iT_i\otimes x_i$，第 11 题把 $\psi_L(\varphi_L(u))$ 写为

$$
\sum_{r\geqslant0}(\operatorname{Id}_L\otimes \tau)
\,\gamma_{r,L}(\varphi_L(u)).
$$

这里在第 $r$ 项只使用 $\tau$ 在 $\Gamma_r(F)$ 上的限制，且对该输入求和有限。由第 13 题末尾的系数事实，第 $r$ 项在 $T^\eta$ 处的系数为 $\tau(\sigma^{(r)}(\gamma_\eta(x)))$。当 $r>|\eta|$，该系数由第 14 题为零。因此整个复合律的该系数为 $\tau(A(\sigma)(\gamma_\eta(x)))$。这些单项式生成 $\Gamma(E)$，故复合律的相伴级数正是 $\tau A(\sigma)$。

**(b)** 若 $\sigma$ 的阶至少为 $p$，第 13 题的系数公式表明 $\sigma^{(r)}$ 的阶至少为 $pr$，因为每个有效的输入指标 $\alpha$ 都有 $|\alpha|\geqslant p$。若 $\tau$ 的阶至少为 $q$，它消去 $\Gamma_r(F)$ 对 $r<q$ 的部分。因此在 $\tau A(\sigma)$ 中仅有 $r\geqslant q$ 的项可贡献。若输入次数小于 $pq$，这些项全为零，得到所求下界。

**(c)** 对任意固定次数界 $n$，令 $P,Q$ 为 $\sigma_{\leqslant n},\tau_{\leqslant n}$ 对应的有限和多项式律；它们由第 10 题逐次构造。$P$ 没有零次项。由 (a)，$Q\circ P$ 的级数为 $c_n=\tau_{\leqslant n} A(\sigma_{\leqslant n})$。它在次数 $\leqslant n$ 上与 $\tau A(\sigma)$ 一致，因为第 13 题的分幂在这些次数只依赖同一截断，而第 14 题保证 $A$ 的值也仍在这些次数中。对任意 $r\geqslant0$，第 13 题表明 $\boldsymbol\gamma_r\circ(Q\circ P)$ 的相伴级数为 $c_n^{(r)}$。

另一方面，先对 $Q$ 作 $\boldsymbol\gamma_r$ 得到相伴级数 $(\tau_{\leqslant n})^{(r)}$，再按 (a) 与 $P$ 复合，同一律的级数是 $(\tau_{\leqslant n})^{(r)} A(\sigma_{\leqslant n})$。比较两式在次数 $\leqslant n$ 上的值，再用第 13、14 题的同样截断性质，得到

$$
(\tau\circ\sigma)^{(r)}=\tau^{(r)}A(\sigma)
$$

在这些次数成立。因为 $n$ 任意，成立于全体输入。

若 $\tau$ 的阶也至少为 $1$，由 (b)，$\tau\circ\sigma$ 的阶至少为 $1$。将刚证公式对 $r$ 求和，得到 $A(\tau\circ\sigma)=A(\tau)A(\sigma)$，这里右端表示两个线性映射的复合。再与 $\rho$ 复合就得 $(\rho\circ\tau)\circ\sigma=\rho\circ(\tau\circ\sigma)$。

**(d)** 该映射显然线性。若 $\tau_1,\tau_2$ 为 $F$ 上取值于 $G$ 的级数，由第 14 题 (c)，$A(\sigma)$ 与余积相容，因此

$$
(\tau_1\tau_2)A(\sigma)
=m_G(\tau_1\otimes\tau_2)\Delta_F A(\sigma)
=m_G((\tau_1A(\sigma))\otimes(\tau_2A(\sigma)))\Delta_E.
$$

这正是两像的卷积。若 $G$ 含单位，余单位的相容还保证卷积单位被保持。故是代数同态。

---
