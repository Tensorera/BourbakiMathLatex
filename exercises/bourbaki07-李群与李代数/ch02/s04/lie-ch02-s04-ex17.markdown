## 题面

**第 17 题** ¶

在下列习题中，字母 G 表示一个群。

假设 G 是幂零群。令 P 是素数集合，令 $\mathfrak{V}_{P}(G)$ 为 G 中有限指数且指数为 P-整数的正规子群的集合（参见~习题 14）。令 $\mathcal{T}_{P}(G)$ 为由滤子基 $\mathfrak{V}_{P}(G)$ 在 G 上定义的拓扑（一般拓扑，第三章，§1，第 2 号，例）。

**(a)** 令 N 是 G 的一个有限指数子群，且 (G: N) 是 P-整数，令 $N'$ 为 N 的所有共轭子群的交。证明 $(G: N')$ 是 P-整数（利用群 $G/N'$ 是其 Sylow 子群的乘积这一事实）；推出 N 关于 $\mathcal{T}_{\mathbb{P}}(G)$ 是开的。

**(b)** 令 H 是 G 的有限指数子群。证明 $\mathcal{T}_{\mathrm{P}}(\mathrm{H})$ 与 $\mathcal{T}_{\mathrm{P}}(\mathrm{G})$ 在 H 上诱导的拓扑重合。（方法相同。）

**(c)** 令 H 是 G 的正规子群，且 G/H 同构于 Z，令 x 是 G/H 的一个生成元在 G 中的代表元。令 $N \in \mathfrak{V}_{\mathrm{P}}(\mathrm{H})$，并令 $N' = \bigcap_{n \in Z} x^{n} N x^{-1}$。证明 $N' \in \mathfrak{V}_{\mathrm{P}}(\mathrm{H})$，且 $x N' x^{-1} = N'$。若 $N''$ 是由 $N'$ 和 x 生成的子群，证明 $(G: N'') = (H: N')$。推出 $\mathcal{T}_{\mathrm{P}}(\mathrm{H})$ 是由 $\mathcal{T}_{\mathrm{P}}(\mathrm{G})$ 诱导的。

**(d)** 假设 $\mathbf{G}$ 是有限群。证明若 $\mathbf{H}$ 是 $\mathbf{G}$ 的子群，则存在子群序列

$$
\mathrm{H} = \mathrm{H} _ {0} \subset \mathrm{H} _ {1} \subset \dots \subset \mathrm{H} _ {k} = \mathrm{G}
$$

满足 $\mathbf{H}_i$ 是 $\mathrm{H}_{i + 1}$ 的正规子群，对 $0\leqslant i < k$ 成立，且 $\mathrm{H}_{i + 1} / \mathrm{H}_i$ 是有限群或

同构于 $\mathbf{Z}$。利用 $(b)$ 和 $(c)$，推出 $\mathcal{T}_{\mathrm{P}}(\mathrm{H})$ 是由 $\mathcal{T}_{\mathrm{P}}(\mathrm{G})$ 诱导的。

**(e)** 在 (d) 的假设下，令 P' 表示素数集合中 P 的补集。证明 H 关于 $\mathcal{T}_{\mathrm{P}}(\mathrm{G})$ 的闭包与 H 在 G 中的 P'-饱和重合（习题 14）；特别地，G 是 Hausdorff 的，当且仅当它是 P'-无挠的。

## 解答

**(a)** $N$ 的正规核 $N'$ 是有限指数正规子群，因为它是作用于有限陪集集所得置换表示的核。有限幂零群 $Q=G/N'$ 是各 Sylow 子群 $Q_q$ 的直积，其任一子群也是它与各 $Q_q$ 的交的直积：每个元素的各素数分量都可取该元素的适当整数次幂获得。将此用于 $N/N'$。若 $q\notin P$，指数假设迫使 $Q_q$ 整体包含在 $N/N'$ 中。因 $Q_q\lhd Q$，它包含在 $N/N'$ 的正规核，而该正规核平凡。因此 $Q_q=1$ 对 $q\notin P$，得到所求指数结论，$N$ 也因含 $N'$ 而开。

**(b)** 任何 $G$ 中的正规有限 $P$-指数子群 $U$ 与 $H$ 取交后仍是 $H$ 中此类子群，故诱导拓扑不会更细。反向设 $N\lhd H$ 为有限 $P$-指数。取 $N$ 在 $G$ 中的正规核 $N_0$，它是有限指数。置 $Q=G/N_0$，$B=H/N_0$、$C=N/N_0$。$B,C$ 分别按 Sylow 分解，而 $[B:C]$ 为 $P$-整数，所以对 $q\notin P$ 有 $B\cap Q_q=C\cap Q_q$。因此将 $Q$ 投影到 $p\in P$ 的 Sylow 分量所得核，与 $B$ 取交后包含于 $C$。将该正规核拉回 $G$，即得一个有限 $P$-指数正规子群 $U$，使 $U\cap H\subset N$。故两拓扑相同。

**(c)** 共轭交应写作 $N'=\bigcap_{n\in\mathbb Z}x^n N x^{-n}$。先证这里实际上只有有限多个不同的共轭。设 $G$ 幂零类至多为 $c$，记 $\tau$ 为 $x$ 的共轭，$Q=H/N$。给定任意 $h\in H$，置 $h_0=h$、$h_{j+1}=\tau(h_j)h_j^{-1}$，则 $h_c=1$。$h_j$ 都在 $H$，而 $\tau(h_j)=h_{j+1}h_j$。于是把 $\tau^n(h_0),\ldots,\tau^n(h_{c-1})$ 投影到 $Q$ 后所得的向量 $(q_0,\ldots,q_{c-1})$，从 $n$ 到 $n+1$ 的更新是
$$
(q_0,\ldots,q_{c-1})\longmapsto(q_1q_0,\ldots,q_{c-1}q_{c-2},q_{c-1}).
$$
这是有限集合 $Q^c$ 上的一个置换（从末项往前求逆），所以有与 $h$ 无关的周期 $r$。特别地 $\tau^r(h)$ 与 $h$ 在 $Q$ 中同类，对每个 $h$ 都成立，故 $\tau^r(N)=N$。因此 $N'$ 是有限个有限 $P$-指数正规子群的交，仍是此类子群（商嵌入相应有限商的直积），且 $\tau(N')=N'$。

令 $N''=\langle N',x\rangle$。因 $G/H\simeq\mathbb Z$，每个 $G$ 元素都在 $HN''$ 中，而 $N''\cap H=N'$：可将 $N''$ 中元素写成 $n'x^j$，这是在 $H$ 中当且仅当 $j=0$。故 $(G:N'')=(H:N')$。由 (a)，$N''$ 是 $G$ 中的开子群，且 $N''\cap H=N'\subset N$。这给出诱导拓扑与 $H$ 自身拓扑相同；反方向仍由正规开子群的限制立即得到。

**(d)** 设 $G$ 有限。取上中心列，$H_i=H Z_iG$。它们是子群，且当 $i<c$ 时，$[Z_{i+1}G,H_i]\subset Z_iG\subset H_i$，故 $H_i\lhd H_{i+1}$。从 $Z_0G=1$ 到 $Z_cG=G$ 就得到所求链；这里各商都有限。沿链逐次应用 (b)，即得诱导拓扑结论。

**(e)** 写 $G=G_P\times G_{P'}$ 为相应 Sylow 直积。所有有限 $P$-指数正规子群都包含 $G_{P'}$（其像的阶须同时为 $P$-整数与 $P'$-整数），而 $G_{P'}$ 自身正是一个这样的子群。因此 $H$ 的闭包为 $H G_{P'}$。它等于 $H$ 的 $P'$-饱和：若 $g^s\in H$，$s$ 为 $P'$-整数，则 $g$ 在 $G_P$ 中的投影属于 $H$ 的投影，因为在该有限 $P$-群中相应次幂可用互素指数取逆。反之若 $g\in H G_{P'}$，利用子群的 Sylow 分解写为来自 $H\cap G_P$ 的分量和 $G_{P'}$ 分量，选择消灭后一分量的 $P'$-整数次幂即落入 $H$。取 $H=\{e\}$，Hausdorff 性等价于 $G_{P'}=\{e\}$，亦即 $P'$-无挠。

---
