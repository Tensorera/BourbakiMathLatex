## 题面

¶ 设 c 为无限基数。

(a) 设 I 为一个集合， $R\{a, b\}$ 为 I 的元素之间的一种关系，使得对所有 $\alpha \in I$ ，由 $\beta \in I$ 中使 $R\{\alpha, \beta\}$ 成立者组成的集合具有基数 $\leqslant c$ 。证明存在一个良序集 L 和 I 的子集的一个递增族 $(\mathrm{I}_{\lambda})_{\lambda \in L}$ ，使得：(1) 存在 $\lambda \in L$ 使得 $I_{\lambda} = \varnothing$ ；(2) I 是诸 $I_{\lambda}$ （ $\lambda \in L$ ）的并； (3) 如果 $\lambda \in L$ 使得 $\mu < \lambda$ 的集合有最大元 $\lambda'$ , $\text{Card}(\mathbf{I}_{\lambda} - \mathbf{I}_{\lambda'}) \leqslant c$ ；（4）若 $\lambda \in L$ 是 $\mu < \lambda$ 的集合的上确界，则 $I_{\lambda}$ 是诸 $I_{\mu}$ （ $\mu < \lambda$ ）的并；(5) 若 $\alpha \in I_{\lambda}$ 且 $R\{\alpha, \beta\}$ 成立，则 $\beta \in I_{\lambda}$ 。（首先注意，对所有 $\alpha \in I$ ，由满足如下条件的 $\beta \in I$ 组成的集合——存在一个整数 n 和一个由 I 的元素组成的序列 $(\gamma_{j})_{1 \leqslant j \leqslant n}$ ，使得 $\gamma_{1} = \alpha, \gamma_{n} = \beta$ 且 $R\{\gamma_{j}, \gamma_{j+1}\}$ 对 $1 \leqslant j \leqslant n - 1$ 成立——具有基数 $\leqslant c$ 。然后通过超限归纳法构造诸 $I_{\lambda}$ 。）

(b) 设 E 是一个 A-模，它是子模族 $(\mathbf{M}_{\alpha})_{\alpha\in I}$ 的直和，使得 $\gamma(\mathbf{M}_{\alpha})\leqslant c$ 对所有 $\alpha\in I$ 成立（参见习题 6）。设 f 是 E 的一个自同态。证明存在一个良序集 L 和 I 的子集的一个递增族 $(\mathbf{I}_{\lambda})_{\lambda\in L}$ ，满足 (a) 中的性质 (1)、(2)、(3) 和 (4)，并且此外，若记 $\mathbf{E}_{\lambda} = \bigoplus_{\alpha \in \mathbf{I}_{\lambda}} \mathbf{M}_{\alpha}$ ，则 $f(\mathbf{E}_{\lambda}) \subset \mathbf{E}_{\lambda}$ 。（将 (a) 应用于关系 $R\{\alpha, \beta\}$ ：“存在 $x \in \mathbf{M}_{\alpha}$ 使得 $f(x)$ 在 $\mathbf{M}_{\beta}$ 中的分量 $\neq 0$”。）对所有满足下列条件的 $\lambda \in \mathbf{L}$ ：$\mu < \lambda$ 的集合有最大元 $\lambda'$ ，记 $\mathbf{F}_{\lambda} = \bigoplus_{\alpha \in \mathbf{I}_{\lambda} - \mathbf{I}_{\lambda'}} \mathbf{M}_{\alpha}$ 。证明 $\mathbf{E}$ 是诸 $\mathbf{F}_{\lambda}$ 的直和（应用习题 14）。

(c) 在 (b) 的假设和记号下，进一步假设 $f$ 是一个投影算子，并记 $\mathbf{P} = f(\mathbf{E})$ 。设 $\mathbf{P}_{\lambda} = \mathbf{P} \cap \mathbf{E}_{\lambda}$ ；证明如果 $\lambda \in \mathbf{L}$ 使得 $\mu < \lambda$ 的集合有最大元 $\lambda'$ , $\mathbf{P}_{\lambda'}$ 是 $\mathbf{P}_{\lambda}$ 的一个直因子（参见习题 12）， $\mathbf{P}_{\lambda}'$ 作为 $\mathbf{P}_{\lambda'}$ 在 $\mathbf{P}_{\lambda}$ 中的互补子模同构于 $\mathbf{F}_{\lambda}$ 的一个直因子，且 $\gamma(\mathbf{P}_{\lambda}') \leqslant c$ 。证明 $\mathbf{P}$ 是诸 $\mathbf{P}_{\lambda}'$ 的直和（应用习题 14）。

(d) 由 (c) 推出，若一个 A-模 E 是子模族 $(\mathrm{M}_{\alpha})_{\alpha\in I}$ 的直和，使得 $\gamma(\mathrm{M}_{\alpha})\leqslant\mathfrak{c}$ ，那么 E 的每个直因子 P 也是子模族 $(\mathrm{N}_{\lambda})_{\lambda\in L}$ 的直和，使得 $\gamma(\mathrm{N}_{\lambda})\leqslant\mathfrak{c}$ .

## 解答

**(a)** 对 $\alpha\in I$，令 $C(\alpha)$ 为由 $\alpha$ 经有限条 $R$ 边可以到达的所有元素，包含 $\alpha$ 自身。每点的后继至多 $\mathfrak c$ 个，而 $\mathfrak c$ 无限，所以逐次求后继时每一层至多 $\mathfrak c$ 个。可数多个这样的层的并仍至多 $\mathfrak c$，故 $|C(\alpha)|\leq\mathfrak c$。该集合对再走一条 $R$ 边封闭。

良序 $I$，写作 $(\alpha_\xi)_{\xi<\theta}$。令 $L=\{\lambda:\lambda\leq\theta\}$，并取 $I_\lambda=\bigcup_{\xi<\lambda}C(\alpha_\xi)$。则 $I_0=\varnothing$、$I_\theta=I$，在后继步至多增加 $\mathfrak c$ 个元素，在极限步取并，并且每个 $I_\lambda$ 都对后继封闭。这给出全部五条性质。

**(b)** 对每个 $\alpha$ 取 $M_\alpha$ 的一个至多 $\mathfrak c$ 元生成系。每个生成元在 $f$ 下的像只有有限支撑。所有这些支撑之并至多有 $\mathfrak c$ 个指标，并包含 $f(M_\alpha)$ 的所有可能非零坐标。因此题给关系满足 (a) 的假设，所选的 $I_\lambda$ 对它封闭，从而 $f(E_\lambda)\subseteq E_\lambda$。

在后继步 $E_\lambda=E_{\lambda'}\oplus F_\lambda$，在极限步由于每个元素支撑有限，有 $E_\lambda=\bigcup_{\mu<\lambda}E_\mu$。由习题 14，$E$ 为这些 $F_\lambda$ 的直和。

**(c)** 因 $f$ 是投影且保持 $E_\lambda$，有 $P_\lambda=f(E_\lambda)$。事实上，$x\in P\cap E_\lambda$ 时有 $f(x)=x$。对后继指标 $\lambda$，以 $r\colon E_\lambda\to E_{\lambda'}$ 表示上述直和的投影。$f\circ r$ 限制于 $P_\lambda$ 后取值于 $P_{\lambda'}$，且在 $P_{\lambda'}$ 上为恒等，所以给出一个分裂和互补子模 $P_\lambda'$。

$f$ 在 $E_\lambda/E_{\lambda'}$ 上诱导投影，其像为 $(P_\lambda+E_{\lambda'})/E_{\lambda'}\simeq P_\lambda/P_{\lambda'}\simeq P_\lambda'$。而 $E_\lambda/E_{\lambda'}\simeq F_\lambda$，所以 $P_\lambda'$ 同构于 $F_\lambda$ 的直因子。$F_\lambda$ 是至多 $\mathfrak c$ 个至多 $\mathfrak c$ 元生成的模的直和，故 $\gamma(F_\lambda)\leq\mathfrak c$。投影生成系得到 $\gamma(P_\lambda')\leq\mathfrak c$。在极限步 $P_\lambda=\bigcup_{\mu<\lambda}P_\mu$，且 $\bigcup_\lambda P_\lambda=P$。再用习题 14 得 $P=\bigoplus P_\lambda'$。

**(d)** 对给定直因子 $P$，选择 $E$ 到 $P$ 的投影，应用 (c)，把各 $P_\lambda'$ 作为所求子模。

---
