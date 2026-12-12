## 题面

(a) 让 $\mathfrak{F}$ 为无限集合 E 的一个覆盖。 $\mathfrak{F}$ 的不相交度是最小的基数 $c$ ，使得 $c$ 严格大于基数Card $(\mathbf{X} \cap \mathbf{Y})$ 对于每一对不同的集合 $\mathbf{X}, \mathbf{Y} \in \mathfrak{F}$ 。如果Card $(\mathbf{E}) = a$ 和Card $(\mathfrak{F}) = b$ ，证明 $b \leqslant a^c$ （注意，基数为 $c$ 的 E 的子集至多包含在 $\mathfrak{F}$ 的一个集合中。）

(b) 让 $\omega_{\alpha}$ 为一个初始序数，并设 F 为一个集合，使得 $2 \leqslant \mathfrak{p} = \operatorname{Card}(\mathbf{F}) < \aleph_{\alpha}$ 。设 E 为从 $\omega_{\alpha}$ 的段（ $\omega_{\alpha}$ 本身除外）到 F 中的映射所组成的集合。于是我们有 $\operatorname{Card}(\mathbf{E}) \leqslant \mathfrak{p}^{\aleph_{\alpha}}$ . 对于每个映射 $f$ （从 $\omega_{\alpha}$ 到 F 中），令 $\mathbf{K}_f$ 为由 $f$ 到 $\omega_{\alpha}$ 的各段（ $\omega_{\alpha}$ 本身除外）上的限制所组成的 E 的子集。证明集合 $\mathfrak{F}$ ——由子集 $\mathbf{K}_f$ 组成——是E的一个覆盖，使得 $\operatorname{Card}(\mathfrak{F}) = \mathfrak{p}^{\aleph_{\alpha}}$ ，并且其不相交度等于 $\aleph_{\alpha}$ .

(c) 让 $\mathbf{E}$ 是基数为 $\mathfrak{a}$ 的无穷集合，并且让 $\mathfrak{c}$ , $\mathfrak{p}$ 为两个基数 $> 1$ ，使得 $\mathfrak{p} < \mathfrak{c}$ , $\mathfrak{p}^{\mathfrak{m}} < \mathfrak{a}$ 对于所有 $\mathfrak{m} < \mathfrak{c}$ ，以及 $\mathfrak{a} = \sum_{\mathfrak{m} < \mathfrak{c}} \mathfrak{p}^{\mathfrak{m}}$ 。由(b)推出存在一个覆盖 $\mathfrak{F}$ —— $\mathbf{E}$ 的覆盖——由基数为 $\mathfrak{c}$ 的集合组成，其不相交度等于 $\mathfrak{c}$ ，并且使得 $\operatorname{Card}(\mathfrak{F}) = \mathfrak{p}^{\mathfrak{c}}$ 。特别地，如果 $\mathbf{E}$ 是可数无穷的，存在一个覆盖 $\mathfrak{F}$ —— $\mathbf{E}$ 的覆盖——由无穷集合组成，使得 $\operatorname{Card}(\mathfrak{F}) = 2^{\aleph_0}$ 并且使得 $\mathfrak{F}$ 中任何两个集合的交是有限的。

## 解答

**(a)** 若 $c=0$，没有相异两成员，故 $b\le1=a^0$。否则，将成员按大小是否至少 $c$ 分别计数。对每个大小至少 $c$ 的成员选一个 $c$ 元子集；由于两成员交的大小 $<c$，选择给单射到全体 $c$ 元子集，其数至多 $a^c$。大小小于 $c$ 的成员也至多有 $a^c$ 个：以长度 $c$ 的序列列其元素，不足处填额外符号，可能编码至多 $(a+1)^c=a^c$ 种。因 $a^c$ 无限，两部分合起来仍至多 $a^c$。

**(b)** 记 $\kappa=\omega_\alpha$、$p=|F|$。每个真初段上的映射可延拓到 $\kappa$，所以所有 $K_f$ 覆盖 $E$，且 $|E|=\sum_{\eta<\kappa}p^{|\eta|}\le p^{|\kappa|}$。$K_f$ 由它各长的限制恢复 $f$，故分支数为 $p^{|\kappa|}$，每个 $K_f$ 的大小是 $|\kappa|$。若 $f,g$ 第一次在 $\delta$ 处不同，则公共限制恰为长度 $\le\delta$ 的各项，故其大小小于 $|\kappa|$。反过来，任给 $\delta<\kappa$ 可选两映射前 $\delta$ 项都相同且在 $\delta$ 不同，使交集达到 $|\delta+1|$。所以严格大于所有交大小的最小基数正是 $|\kappa|$。

**(c)** 由假设 $c$ 必无限（否则 $p<c$ 且题中的和有限）。将 (b) 用在初始序数 $c$ 与基数 $p$ 上。所得树的基数为 $\sum_{\eta<c}p^{|\eta|}=a$：指标中含每个较小基数的初始序数，给下界 $a$；反向至多 $c\cdot a=a$。这里 $a\ge c$，因为 $p^m\ge 2^m>m$，对后继 $c$ 可取前一基数，对极限 $c$ 取上确界（$c=\aleph_0$ 时由无限性也得）。用双射把树搬到给定 $E$，所得覆盖的各交、各块和总块数如题。特别取 $c=\aleph_0,p=2$，树可数，分支有 $2^{\aleph_0}$ 条且两两交有限。

---
