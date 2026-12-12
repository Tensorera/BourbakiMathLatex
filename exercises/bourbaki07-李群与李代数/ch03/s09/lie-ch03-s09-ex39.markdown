## 题面

**第 39 题**

设 G 是有限维连通实李群，H 是 G 的积分子群，$\bar{H}$ 是 H 在 G 中的闭包。假设 H 具有性质 (F)（练习 38）。

**(a)** 设 $x \in \overline{\mathbf{H}}$。则 $\mathrm{Ad}_{\mathrm{L(G)}}x$ 保持 $\mathrm{L(H)}$ 稳定（第 2 号，命题 5）；令 $u(x)$ 为其在 $\mathrm{L(H)}$ 上的限制。于是 $u(\overline{\mathrm{H}}) = \mathrm{Ad}_{\mathrm{L(H)}}(\mathrm{H})$。（注意 $\mathrm{Ad}_{\mathrm{L(H)}}(\mathrm{H})$ 在 $u(\overline{\mathrm{H}})$ 中稠密，并应用性质 (F)。）

**(b)** 设 C 是 $\overline{\mathrm{H}}$ 的中心。则 $\overline{\mathrm{H}} = \mathrm{C.H}$，且 C 是 H 的中心的闭包。（根据 (a)，若 $x \in \overline{\mathrm{H}}$，则存在 $y \in \mathrm{H}$，使 $\mathrm{Ad}_{\mathrm{L(H)}} x = \mathrm{Ad}_{\mathrm{L(H)}} y$。于是 $\mathrm{Ad}(x^{-1}y)$ 在 L(H) 上是恒等的，从而 $x^{-1}y \in Z_{\overline{\mathrm{H}}}(\mathrm{H})$，且 $x \in Z_{\overline{\mathrm{H}}}(\mathrm{H})$。H。由连续性，$Z_{\overline{\mathrm{H}}}(\mathrm{H})$ 等于 C。群 C 在 $\overline{\mathrm{H}}$ 中闭，因而在 G 中也闭；所以 $\overline{\mathrm{C}} \cap \overline{\mathrm{H}} \subset \mathrm{C}$。设 $x \in \mathrm{C}$。存在 H 中的序列 $(x_n)$，使 $x_n$ 趋于 $x$。于是 $\mathrm{Ad}_{\mathrm{L(H)}} x_n$ 趋于 1，从而存在 H 中的序列 $(y_n)$，使 $y_n$ 趋于 $e$，且 $\mathrm{Ad}_{\mathrm{L(H)}} y_n = \mathrm{Ad}_{\mathrm{L(H)}} x_n$。于是 $y_n^{-1}x_n \in \mathrm{C} \cap \mathrm{H}$，且 $y_n^{-1}x_n$ 趋于 $x$。）

**(c)** $\mathbf{H} = \overline{\mathbf{H}}$ 当且仅当 $\mathbf{H}$ 的中心在 $\mathbf{G}$ 中闭。（使用 (b)。）

## 解答

**(a)** 记 $B=\overline H$、$\mathfrak h=L(H)$。保持 $\mathfrak h$ 的矩阵在 $\operatorname{GL}(L(G))$ 中构成闭子群，故密度给出 $\operatorname{Ad}(B)$ 也保持 $\mathfrak h$，从而限制定义连续同态 $u:B\to\operatorname{Aut}(\mathfrak h)$。因 $H$ 具有性质 (F)，$u(H)=\operatorname{Ad}_H(H)$ 闭。由密度，$u(B)\subseteq\overline{u(H)}=u(H)$，反向包含显然。

**(b)** $u$ 的核恰是 $B$ 中中央化 $H$ 的子群，因为 $H$ 由 $\exp\mathfrak h$ 生成。由密度，此中央化子就是 $C=Z(B)$。从 $u(B)=u(H)$ 得 $B=CH$。另有 $Z(H)=H\cap C$，仍由密度可知。为证它稠于 $C$，取 $x\in C$ 及 $x_n\in H$ 收敛到 $x$。则 $u(x_n)\to1$。映射 $u|_H$ 从带固有李群结构的 $H$ 到闭李子群 $u(H)$ 是满射李群态射，因而是次浸入；可在单位处取局部截面。于是对充分大的 $n$，可选 $y_n\in H$ 使 $y_n\to1$ 且 $u(y_n)=u(x_n)$。则 $y_n^{-1}x_n\in Z(H)$ 且趋于 $x$，故 $C=\overline{Z(H)}$。

**(c)** 若 $H$ 闭，其中心也闭。反过来，若 $Z(H)$ 在 $G$ 中闭，则 (b) 给 $C=Z(H)\subseteq H$，再由 $B=CH$ 得 $B=H$。

---
