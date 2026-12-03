## 题面

设 A 是一个可数集。考虑三个向量空间对 $(P, P')$ ，$(Q, Q')$ ，$(E, E')$ ，这六个空间都是 $R^{A}$ 的向量子空间，且都包含直和子空间 $\mathbf{R}^{(A)}$ ；此外，假设对每一点 $x \in P$ （相应地，$x \in Q$ ，$x \in E$ ）以及每一点 $x' \in P'$ （相应地，$x' \in Q'$ ，$x' \in E'$ ），族 $(x_{\alpha}x_{\alpha}')_{\alpha \in A}$ 是可和的，并令 $\langle x, x' \rangle = \sum_{\alpha \in A} x_{\alpha}x_{\alpha}'$ ；

这个双线性型使 P 与 P' （相应地，Q 与 Q' ，E 与 E' ）处于分离对偶之中。

**a)** 假设 $\mathrm{E} = \mathrm{P} \cap \mathrm{Q}$ ，$\mathrm{E}' \supset \mathrm{P}' + \mathrm{Q}'$ 且 $\mathrm{E}' \neq \mathrm{P}' + \mathrm{Q}'$ 。考虑线性映射 $u: x \mapsto (x, x)$ （从 $\mathrm{E}$ 到 $\mathrm{F} = \mathrm{P} \times \mathrm{Q}$ 中），它与 $\mathrm{F}' = \mathrm{P}' \times \mathrm{Q}'$ 处于分离对偶之中。证明：$u$ 对于弱拓扑 $\sigma(\mathrm{E}, \mathrm{E}')$ 与 $\sigma(\mathrm{F}, \mathrm{F}')$ 是连续的，并且它的像 $\mathbf{M} = u(\mathbf{E})$ 对于 $\sigma(\mathbf{F}, \mathbf{F}')$ 是一个闭子空间；由此推出：$^t u$ 是从 $\mathbf{F}'$ 到 $\mathbf{E}'$ 中的一个严格态射（对于拓扑 $\sigma(\mathbf{F}', \mathbf{F})$ 与 $\sigma(\mathbf{E}', \mathbf{E})$ ），而 $\mathbf{N} = {}^{t}u(\mathbf{F}')$ 在 $\mathbf{E}'$ 中对于 $\sigma(\mathbf{E}', \mathbf{E})$ 不是闭的。若 $\mathbf{E}'$ 对于拓扑 $\tau(\mathbf{E}', \mathbf{E})$ 是可度量的，推出：$^t u$ 也是从 $\mathbf{F}'$ 到 $\mathbf{E}'$ 中的一个严格态射（对于拓扑 $\tau(\mathbf{F}', \mathbf{F})$ 与 $\tau(\mathbf{E}', \mathbf{E})$ ）。

**b)** 此外，假设 $E'$ 对于 $\tau(E', E)$ 是一个 Fréchet 空间。则 $F'/M^{\circ}$ 带上 $\tau(F', F)$ 关于 $M^{\circ}$ 的商拓扑后不是半完备的，并且 $F'/M^{\circ}$ 中存在一些对于 $\tau(F'/M^{\circ}, M)$ 不是相对紧的有界集。

**c)** 在与 b) 相同的假设下，设 $x'$ 是 $E'$ 的一个不属于 $\mathbf{N} = {}^{u}(\mathbf{F}')$ 的元素；对每个 $y \in M$ ，令 $v(y) = \langle x, x' \rangle$ ，其中 $x \in E$ 是使 $u(x) = y$ 的唯一元素。证明：M 上的线性型 v 对于拓扑 $\sigma(F, F')$ 不是连续的，但它在 M 的每个有界子集上的限制对于 $\sigma(M, F'/M^{\circ})$ 是连续的。由此推出：$L = v^{-1}(0)$ 是 F 的一个向量子空间，它与 F 的每个有界闭子集（对于 $\sigma(F, F')$ ）的交对于 $\sigma(F, F')$ 是闭的，但它本身在 F 中对于 $\sigma(F, F')$ 不是闭的。

## 解答

---
