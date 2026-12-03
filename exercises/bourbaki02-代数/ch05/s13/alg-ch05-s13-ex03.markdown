## 题面

设 K 是一个非完全域，E 是 K 的有限次代数扩张。要使存在元素 $x \in E$ 使得 $\mathrm{E} = \mathrm{K}(x)$ ，必须而且只需 E 在 K 上的不完全度（习题 1）为 0 或 1。（要看出该条件是充分的，注意：若 $E_{s}$ 是 K 在 E 中的相对可分闭包，我们有 $\mathrm{E} = \mathrm{E}_{s}(\alpha)$ 且 $\mathrm{E}_{s} = \mathrm{K}(\beta)$ ；若 $\alpha \notin E_{s}$ ，考虑 $\alpha + c\beta$ 在 K 上的共轭元，其中 $c \in K$ 。）

## 解答

若 $E=K(x)$，则 $x^p\in K(E^p)$，故 $[E:K(E^p)]$ 为 $1$ 或 $p$，不完全度为 $0$ 或 $1$。

反过来，令 $E_s$ 为最大可分子扩张。$E_s/K$ 可分而 $E_s/K(E_s^p)$ 纯不可分，故 $E_s=K(E_s^p)\subset K(E^p)$，于是 $E_s(E^p)=K(E^p)$。又 $E/E_s$ 为有限纯不可分扩张。若不完全度为零，习题 1 对 $E/E_s$ 表明 $E=E_s$，由原始元定理完成。若不完全度为一，该题给出 $E=E_s(\alpha)$，并取 $E_s=K(\beta)$。取 $h$ 使 $\alpha^{p^h}\in E_s$。对不同 $K$-嵌入 $\sigma,\tau$ 的每一对，$\sigma(\beta^{p^h})-\tau(\beta^{p^h})\ne0$，所以
$$
\sigma(\alpha^{p^h}+c^{p^h}\beta^{p^h})
=\tau(\alpha^{p^h}+c^{p^h}\beta^{p^h})
$$
至多排除一个 $c\in K$。$K$ 不完全，因而无限。选 $c$ 避开有限多个值，令 $z=\alpha+c\beta$，则 $z^{p^h}$ 在 $E_s$ 中有 $[E_s:K]$ 个不同共轭元，故生成 $E_s$。于是 $K(z)$ 含 $\beta$ 与 $\alpha=z-c\beta$，即为 $E$。

---
