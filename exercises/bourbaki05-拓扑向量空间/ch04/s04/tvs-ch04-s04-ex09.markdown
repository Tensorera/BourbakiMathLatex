## 题面

设 A 是一个可数集。考虑三个向量空间对 $(P, P')$ ，$(Q, Q')$ ，$(E, E')$ ，这六个空间都是 $R^{A}$ 的向量子空间，且都包含直和子空间 $\mathbf{R}^{(A)}$ ；此外，假设对每一点 $x \in P$ （相应地，$x \in Q$ ，$x \in E$ ）以及每一点 $x' \in P'$ （相应地，$x' \in Q'$ ，$x' \in E'$ ），族 $(x_{\alpha}x_{\alpha}')_{\alpha \in A}$ 是可和的，并令 $\langle x, x' \rangle = \sum_{\alpha \in A} x_{\alpha}x_{\alpha}'$ ；

这个双线性型使 P 与 P' （相应地，Q 与 Q' ，E 与 E' ）处于分离对偶之中。

**a)** 假设 $\mathrm{E} = \mathrm{P} \cap \mathrm{Q}$ ，$\mathrm{E}' \supset \mathrm{P}' + \mathrm{Q}'$ 且 $\mathrm{E}' \neq \mathrm{P}' + \mathrm{Q}'$ 。考虑线性映射 $u: x \mapsto (x, x)$ （从 $\mathrm{E}$ 到 $\mathrm{F} = \mathrm{P} \times \mathrm{Q}$ 中），它与 $\mathrm{F}' = \mathrm{P}' \times \mathrm{Q}'$ 处于分离对偶之中。证明：$u$ 对于弱拓扑 $\sigma(\mathrm{E}, \mathrm{E}')$ 与 $\sigma(\mathrm{F}, \mathrm{F}')$ 是连续的，并且它的像 $\mathbf{M} = u(\mathbf{E})$ 对于 $\sigma(\mathbf{F}, \mathbf{F}')$ 是一个闭子空间；由此推出：$^t u$ 是从 $\mathbf{F}'$ 到 $\mathbf{E}'$ 中的一个严格态射（对于拓扑 $\sigma(\mathbf{F}', \mathbf{F})$ 与 $\sigma(\mathbf{E}', \mathbf{E})$ ），而 $\mathbf{N} = {}^{t}u(\mathbf{F}')$ 在 $\mathbf{E}'$ 中对于 $\sigma(\mathbf{E}', \mathbf{E})$ 不是闭的。若 $\mathbf{E}'$ 对于拓扑 $\tau(\mathbf{E}', \mathbf{E})$ 是可度量的，推出：$^t u$ 也是从 $\mathbf{F}'$ 到 $\mathbf{E}'$ 中的一个严格态射（对于拓扑 $\tau(\mathbf{F}', \mathbf{F})$ 与 $\tau(\mathbf{E}', \mathbf{E})$ ）。

**b)** 此外，假设 $E'$ 对于 $\tau(E', E)$ 是一个 Fréchet 空间。则 $F'/M^{\circ}$ 带上 $\tau(F', F)$ 关于 $M^{\circ}$ 的商拓扑后不是半完备的，并且 $F'/M^{\circ}$ 中存在一些对于 $\tau(F'/M^{\circ}, M)$ 不是相对紧的有界集。

**c)** 在与 b) 相同的假设下，设 $x'$ 是 $E'$ 的一个不属于 $\mathbf{N} = {}^{u}(\mathbf{F}')$ 的元素；对每个 $y \in M$ ，令 $v(y) = \langle x, x' \rangle$ ，其中 $x \in E$ 是使 $u(x) = y$ 的唯一元素。证明：M 上的线性型 v 对于拓扑 $\sigma(F, F')$ 不是连续的，但它在 M 的每个有界子集上的限制对于 $\sigma(M, F'/M^{\circ})$ 是连续的。由此推出：$L = v^{-1}(0)$ 是 F 的一个向量子空间，它与 F 的每个有界闭子集（对于 $\sigma(F, F')$ ）的交对于 $\sigma(F, F')$ 是闭的，但它本身在 F 中对于 $\sigma(F, F')$ 不是闭的。

## 解答

**(a)** 对 $p'\in P',q'\in Q'$，在 $u(x)=(x,x)$ 上求值给 $\langle x,p'+q'\rangle$，所以 $u$ 弱连续。$M$ 是 $F$ 中逐坐标等式 $p_\alpha=q_\alpha$ 定义的闭子空间。转置为 $(p',q')\mapsto p'+q'$，核为 $M^\circ$。它对弱拓扑严格，因其转置 $u$ 的像弱闭（第 5 题开头的严格性判据，直接适用于分离对偶）。其像 $N=P'+Q'$ 含有限支集族，故其在 $E$ 中的消灭子为零，因而在 $E'$ 中弱稠密；但由假设是真子空间，所以不闭。若 $E'_\tau$ 可度量，第 1 题应用于此严格弱态射，给 Mackey 严格性。

**(b)** 因 $E'_\tau$ 是 Fréchet，$N$ 带商拓扑即它的稠密真子空间，且也就是 $\tau(N,M)$（Mackey 拓扑的商与商对偶配对相容并等于该配对的 Mackey 拓扑）。取 $N$ 中一列趋于某个 $x'\in E'\setminus N$。它在 $N$ 中 Cauchy 而不收敛，故商不半完备。这列有界，而在 $N$ 中不能有紧闭包，因为其任何聚点在 $E'$ 中必须等于 $x'$。

**(c)** $v$ 不弱连续，因为 $M$ 的连续对偶恰是 $N$，而 $x'\notin N$。但题面的普遍有界集连续性缺少假设。取 $A=\mathbb N$、$P=Q=E=\ell^\infty$、$P'=Q'=c_{00}$、$E'=\ell^1$，这些满足 (a)、(b)，因为 $\tau(\ell^1,\ell^\infty)$ 是 $\ell^1$ 范数拓扑。取 $x'=(2^{-n})_{n\ge1}$，则在对角子空间中由 $2^n e_n$ 给出的点逐坐标趋零且构成弱有界列，但 $v$ 在它们上恒为 $1$。甚至取 $b_n=e_1-2^{n-1}e_n$（$n\ge2$），其对角像在 $\ker v$ 中弱趋于 $e_1$ 的对角像。该收敛序列及其极限构成一个弱紧闭有界集，但与 $\ker v$ 的交不闭。

适用于下一题的充分条件是：$M$ 中的弱有界集拉回 $E$ 后仍是 $\sigma(E,E')$ 有界集。在此条件下，对这样的集合 $D\subset E$，各 $x\in D$ 所定义的求值泛函 $x'\mapsto x'(x)$ 是 $E'_\tau$ 的一族逐点有界的连续线性型，由 Fréchet 桶型性等度连续。近似 $x'$ 的 $N$ 中序列故在 $D$ 上一致收敛，因此 $v$ 限制到有界集为连续函数的一致极限。如果 $C\subset F$ 弱闭有界，则 $C\cap M$ 弱闭有界，$\ker v\cap C$ 因此弱闭。$v$ 本身不连续，非零线性型的核若闭便连续，所以 $L$ 不弱闭。

---
