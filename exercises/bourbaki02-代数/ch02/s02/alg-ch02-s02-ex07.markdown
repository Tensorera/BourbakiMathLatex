## 题面

(a) 若 $u$ 是 A-模 $\mathbf{E}$ 的一个满射自同态，则 $u$ 在 $\operatorname{End}_{\mathbf{A}}(\mathbf{E})$ 中不是右零因子。反之，若对于每个子模 $\mathbf{F} \neq \mathbf{E}$ （ $\mathbf{E}$ 的）存在一个线性形式 $x^{*} \in \mathbf{E}^{*}$ ，它在 $\mathbf{F}$ 上为零且是满射的，则 $\operatorname{End}_{\mathbf{A}}(\mathbf{E})$ 中每个不是右零因子的元素都是满射自同态。

(b) 若 E 是习题 6(c) 中定义的 Z-模，证明每个自同态 $\neq 0$ （E 的）都是满射的，尽管在 E 上不存在线性形式 $\neq 0$ 。

(c) 证明若 E 是自由 Z-模 $\neq0$ ，则存在 E 的非满射自同态，它们在 $\operatorname{End}_{\mathbf{Z}}(\mathbf{E})$ 中不是右零因子。

## 解答

**(a)** $u$ 满射时 $vu=0$ 蕴含 $v=0$。若 $F=u(E)\subsetneq E$，取题设的满射线性形式 $x^*$，并固定非零 $y\in E$。$v(z)=x^*(z)y$ 在 $F$ 上为零且非零，因为可选 $z$ 使 $x^*(z)=1$。故 $vu=0$，从而 $u$ 是右零因子。

**(b)** 满射性见习题 6(c)。$U_p$ 的每个元素有有限阶，因而在无挠群 $\mathbb Z$ 中的像只能为零。

**(c)** 在非零自由模 $E$ 上取 $u=2\,\mathrm{id}_E$。任一基向量都不在 $u$ 的像中。但 $vu=0$ 给出 $2v(x)=0$ 对所有 $x$ 成立，由 $E$ 无挠得 $v=0$。

---
