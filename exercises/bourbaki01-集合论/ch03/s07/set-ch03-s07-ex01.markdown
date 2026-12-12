## 题面

设 I 是一个有向集， $(\mathbf{J}_{\lambda})_{\lambda \in \mathbf{L}}$ 是由有向集 L 索引的 I 的子集族，并满足：(i) 对每个 $\lambda \in \mathbf{L}$ , $\mathbf{J}_{\lambda}$ 关于诱导序是有向的；(ii) 关系 $\lambda \leqslant \mu$ 蕴含 $\mathbf{J}_{\lambda} \subset \mathbf{J}_{\mu}$ ；(iii) I 是族 $(\mathbf{J}_{\lambda})$ 的并。设 $(\mathbf{E}_{\alpha}, f_{\alpha\beta})$ 是关于 I 的集合逆系统，E 为其逆极限；对每个 $\lambda \in \mathbf{L}$ ，令 $\mathbf{F}_{\lambda}$ 为把 $(\mathbf{E}_{\alpha}, f_{\alpha\beta})$ 的指标集限制到 $\mathbf{J}_{\lambda}$ 后所得系统的逆极限。对 $\lambda \leqslant \mu$ ，令 $g_{\lambda \mu}$ 为从 $\mathbf{F}_{\mu}$ 到 $\mathbf{F}_{\lambda}$ 的典范映射（第1号）。证明 $(\mathbf{F}_{\lambda}, g_{\lambda \mu})$ 是关于 L 的集合逆系统，并定义一个从 $\mathbf{F} = \lim \mathbf{F}_{\lambda}$ 到 E 的典范双射。

## 解答

$g_{\lambda\mu}$ 把相容族限制到 $J_\lambda$，所以恒等限制和两次限制的复合分别给出逆系统的两个公理。

给定 $F$ 的元素，即一族相容的 $x^{(\lambda)}\in F_\lambda$，对 $\alpha\in I$ 取任意使 $\alpha\in J_\lambda$ 的 $\lambda$，置 $x_\alpha=x^{(\lambda)}_\alpha$。若另一指标 $\mu$ 也可用，取 $\lambda,\mu$ 在 $L$ 中的共同上界 $\nu$，则两个坐标都等于 $x^{(\nu)}_\alpha$，故良定义。若 $\alpha\le\beta$，用同样的上界方法找一个 $J_\nu$ 同时包含二者，从 $x^{(\nu)}$ 的相容性得 $f_{\alpha\beta}(x_\beta)=x_\alpha$，故 $x\in E$。反向把 $E$ 的相容族分别限制到每个 $J_\lambda$。限制与恢复逐坐标互逆，即为典范双射。

---
