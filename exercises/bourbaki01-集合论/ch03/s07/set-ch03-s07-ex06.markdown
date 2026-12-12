## 题面

设 I 是一个有向集， $(\mathbf{J}_{\lambda})_{\lambda \in \mathbf{L}}$ 是满足习题1各条件的 I 的子集族。设 $(\mathbf{E}_{\alpha}, f_{\beta \alpha})$ 是由 I 索引的集合直接系统， $\mathbf{E} = \lim \mathbf{E}_{\alpha}$ ；对每个 $\lambda \in \mathbf{L}$ ，令 $\mathbf{F}_{\lambda}$ 为把 $(\mathbf{E}_{\alpha}, f_{\beta \alpha})$ 的指标集限制到 $J_{\lambda}$ 后所得直接系统的直接极限。每当 $\lambda \leqslant \mu$ 时，令 $g_{\mu \lambda}$ 为从 $\mathbf{F}_{\lambda}$ 到 $\mathbf{F}_{\mu}$ 的典范映射（第 6 号）。证明 $(\mathbf{F}_{\lambda}, g_{\mu \lambda})$ 是关于 L 的集合直接系统，并定义一个从 E 到 $\mathbf{F} = \lim \mathbf{F}_{\lambda}$ 的典范双射。

## 解答

若 $\lambda\le\mu$，把 $F_\lambda$ 中由 $x\in E_\alpha$（$\alpha\in J_\lambda$）代表的类，送到在 $F_\mu$ 中由同一 $x$ 代表的类。阶段内等价在较大的阶段系统中仍然成立，故映射良定义；同一代表经过两次映射不变，得直接系统。

定义 $E\to F$ 时，对由 $(\alpha,x)$ 代表的元素选 $\lambda$ 使 $\alpha\in J_\lambda$，先取它在 $F_\lambda$ 的类，再取它在 $F$ 的类。不同 $\lambda$ 可经 $L$ 中的共同上界比较，故不影响结果。若两个代表在 $E$ 中相等，就在某个共同上界 $\gamma$ 的 $E_\gamma$ 中相等；用 $L$ 的有向性取一个 $J_\nu$ 同时包含所用的各指标及 $\gamma$，故它们在 $F_\nu$ 中相等。反向，从 $F_\lambda$ 的代表 $(\alpha,x)$ 取其在 $E$ 中的类，良定义且与各 $g_{\mu\lambda}$ 相容，从而定义 $F\to E$。两映射都把代表送往同一代表所决定的类，所以互逆。

---
