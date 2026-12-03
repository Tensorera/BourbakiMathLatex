## 题面

设 E 是一个 A-模。

(a) 设 $(\mathbf{L}_{\mu})_{\mu \in \mathbf{M}}$ 是一族右有向有序集，且对所有 $\mu \in \mathbf{M}$ ，设 $(\mathrm{F}_{\lambda \mu})_{\lambda \in L_{\mu}}$ 是 $\mathbf{E}$ 的一族递增的子模。证明

$$
\bigcap_ {\mu \in \mathbf {M}} \left(\sum_ {\lambda \in L _ {\mu}} F _ {\lambda \mu}\right) = \sum_ {\rho \in \prod_ {\mu} L _ {\mu}} \left(\bigcap_ {\mu \in \mathbf {M}} F _ {\rho (\mu), \mu}\right).
$$

(b) 设 A 为一个域，E 为 A-模 $A^{N}$ ；设 G 为 E 的子模 $\mathbf{A}^{(\mathbf{N})}$ ；另一方面，对 N 的每个有限子集 H，设 $F_{H}$ 为子模 $\prod_{n\in \mathbf{N}}\mathbf{M}_n$ （ $\mathbf{E}$ 的），其中 $\mathbf{M}_n = \mathbf{A}$ （对于 $n\notin \mathrm{H}$ ）且 $\mathbf{M}_n = 0$ （对于 $n\in \mathrm{H}$ ）。证明族 $(\mathrm{F_H})$ （其中 $\mathbf{H}$ 遍历集 $\Phi$ ，由 $\mathbf{N}$ 的有限子集组成）是右有向的，并且

$$
\left(\bigcap_ {\mathrm{H} \in \Phi} \mathrm{F} _ {\mathrm{H}}\right) + \mathrm{G} \neq \bigcap_ {\mathrm{H} \in \Phi} (\mathrm{F} _ {\mathrm{H}} + \mathrm{G}).
$$

## 解答

**(a)** 固定 $\mu$。由于指标集右有向且各子模递增，任一有限和中涉及的有限多个子模都包含于同一子模。故 $\sum_\lambda F_{\lambda\mu}=\bigcup_\lambda F_{\lambda\mu}$。若 $x$ 属于左边，对每个 $\mu$ 选取 $\rho(\mu)$ 使 $x\in F_{\rho(\mu),\mu}$。于是 $x$ 属于右边相应求和项。反过来，每一个求和项都包含在左边，而左边是子模，故包含它们的和。

**(b)** 对两个有限集 $H,K$，有 $F_{H\cup K}\subseteq F_H\cap F_K$，故这些子模在反包含顺序下右有向。在包含顺序下也有共同上界 $F_{H\cap K}$。任一固定坐标都在某个 $F_H$ 中被迫为零，故 $\bigcap_H F_H=0$。而对任意序列 $x$，取与它在 $H$ 上相同而在其余坐标为零的序列 $g\in G$，则 $x-g\in F_H$。所以 $F_H+G=E$。题中左边等于 $G$，右边等于 $E$。常值为 $1$ 的序列不在 $G$ 中，故 $G\ne E$。

---
