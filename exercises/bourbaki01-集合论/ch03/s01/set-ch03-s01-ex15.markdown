## 题面

(a) 设E是一个有序集，并且对于E的每个子集X，令 $\rho(X)$ （相应地， $\sigma(X)$ ）表示 X 在 E 中的上界（相应地，下界）集合。证明，在 $\mathfrak{P}(E)$ 中，集合 $\tilde{E}$ （由满足 $X = \sigma(\rho(X))$ 的子集 X 组成）是一个完全格，并且映射 $i: x \to \sigma(\{x\})$ 是 E 到有序子集 $E'$ （$\tilde{E}$ 的子集）上的（称为典范的）同构，使得，如果 E 的元素的一族（ $x_t$ ）的并（相应地，交）在 E 中存在，则此并（相应地，交）的像是在 $\tilde{E}$ 中诸 $x_t$ 的像所成的族的并（相应地，交）。 $\tilde{E}$ 称为有序集 E 的完备化。

(b) 证明：对于E的每一个子集X， $\sigma(\rho(X))$ 是 $\tilde{E}$ 的子集 $i(X)$ 在 $\tilde{E}$ 中的上确界。若 f 是 E 到完备格 F 中的任意递增映射，则存在唯一的递增映射 $\bar{f}$ （从 $\tilde{E}$ 到 F 中），使得 $f = \bar{f} \circ i$ 并且 $\bar{f}(\sup Z) = \sup (\bar{f}(Z))$ 对于 $\tilde{E}$ 的每一个子集 Z。

(c) 若 E 是全序的，证明 $\tilde{E}$ 是全序的。

## 解答

记 $c(X)=\sigma\rho(X)$，即先取共同上界，再取这些上界的共同下界。

**(a)** 这是习题 14 对关系 $\le$ 的闭包。闭集族以交为下确界、以并的闭包为上确界：任意闭集之交仍闭，且包含给定并的每个闭集也包含其闭包。因此 $\widetilde E$ 完备。$i(x)=\downarrow x$ 为闭集，因为 $x$ 本身是 $\downarrow x$ 的上界，而任何其他上界均大于等于 $x$。又 $\downarrow x\subseteq\downarrow y$ 当且仅当 $x\le y$。若 $x=\sup_t x_t$ 在 $E$ 中存在，$\bigcup_t\downarrow x_t$ 的共同上界恰为 $\uparrow x$，其闭包等于 $\downarrow x$。若 $x=\inf_t x_t$ 存在，$\bigcap_t\downarrow x_t=\downarrow x$。故保原先存在的确界。

**(b)** $\bigcup_{x\in X}\downarrow x$ 与 $X$ 的上界相同，所以 $c(X)=\bigvee_{x\in X}i(x)$。然而任意递增映射未必可以保任意上确界地延拓。取 $E=[0,1]$，$F=\{0<1\}$，令 $f(x)=0$ 当 $x<1$，$f(1)=1$。此 $E$ 已完备，完备化中的 $i(1)$ 是 $\{i(x):x<1\}$ 的上确界，所要求的延拓却会把该上确界送到 $0$，矛盾。

准确的延拓条件是对任意 $X\subseteq E$，有 $\sup f(X)=\sup f(c(X))$。必要性来自上面的表示，因为每个闭集 $C$ 都为 $\bigvee_{x\in C}i(x)$，这还迫使唯一可能的延拓是 $\bar f(C)=\sup f(C)$。若条件成立，这一公式显然递增且延拓 $f$，并且对闭集族 $C_t$ 有 $\sup f(c(\bigcup_t C_t))=\sup f(\bigcup_t C_t)=\sup_t\bar f(C_t)$，所以确实保所有上确界。

**(c)** 每个 $c$-闭集都是下集。在全序集中任意两个下集按包含可比：若各有一元不在另一集合中，比较这两元即可用下闭性推出矛盾。故 $\widetilde E$ 全序。

---
