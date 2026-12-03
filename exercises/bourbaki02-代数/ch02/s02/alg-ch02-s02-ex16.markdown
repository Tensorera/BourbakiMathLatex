## 题面

A-模 F 的子模 E 称为关于 F（或在 F 中）不可约的，如果 $E \neq F$ 且 E 不是 F 的两个不同于 E 的子模的交集。

(a) A-模 F 是其每个子模 $\neq \{0\}$ 的本性扩张的充要条件是： $\{0\}$ 关于 F 是不可约的。

(b) 设 $(\mathbf{E}_{\lambda})_{\lambda \in L}$ 是 A-模 $\mathbf{F}$ 的一族子模。称 $(\mathbf{E}_{\lambda})_{\lambda \in L}$ 为 $\{0\}$ 在 $\mathbf{F}$ 中的一个既约不可约分解，如果每个 $\mathbf{F}_{\lambda}$ 都在 $\mathbf{F}$ 中不可约，诸 $\mathbf{E}_{\lambda}$ 的交集化为 0，并且没有哪个 $\mathbf{E}_{\lambda}$ 包含诸 $\mathbf{E}_{\mu}$ （ $\mu \neq \lambda$ ）的交集。在此情形下，证明 $\mathbf{F}$ 到 $\bigoplus_{\lambda \in L} (\mathbf{F} / \mathbf{E}_{\lambda})$ 中的典范同态是本性的（若 $\mathbf{E}_{\lambda}' = \bigcap_{\mu \neq \lambda} \mathbf{E}_{\mu}$ ，注意像 $\mathbf{F}_{\lambda}'$ （ $\mathbf{E}_{\lambda}'$ 在 $\mathbf{F} / \mathbf{E}_{\lambda}$ 中的）非零，且 $\mathbf{F}$ 在 $\bigoplus_{\lambda \in L} (\mathbf{F} / \mathbf{E}_{\lambda})$ 中的像包含 $\bigoplus_{\lambda \in L} \mathbf{F}_{\lambda}'$ ；然后应用习题 15(c)）。反之，若 $(\mathbf{E}_{\lambda})_{\lambda \in L}$ 是 $\mathbf{F}$ 的子模的一个族，在 $\mathbf{F}$ 中不可约，且典范同态 $\mathbf{F} \to \bigoplus_{\lambda \in L} (\mathbf{F} / \mathbf{E}_{\lambda})$ 是本性的，则族 $(\mathbf{E}_{\lambda})$ 是 $\{0\}$ 在 $\mathbf{F}$ 中的一个既约不可约分解。

## 解答

**(a)** 对 $F\ne0$，两个非零子模的交都非零正是 $0$ 不可约，也正是 $F$ 为每个非零子模的本性扩张。若 $F=0$，本性扩张条件真空成立，$0$ 却不是 $F$ 的真子模，故需要排除。

**(b)** 题中的 $F_\lambda$ 按定义读为 $E_\lambda$。当 $L$ 无限时，典范映射总进入直积，进入直和则需另假设每个 $x\in F$ 只在有限多个商中有非零像。例如 $F=\mathbb F_2^{\mathbb N}$、$E_i$ 为自然坐标的核时，分解既约不可约，而全 $1$ 向量的像不在直和。以下证明在确能映入直和时的结论，特别包括有限分解。

$F/E_\lambda$ 的零子模不可约。令 $E'_\lambda=\bigcap_{\mu\ne\lambda}E_\mu$，既约性使它在 $F/E_\lambda$ 的像 $F'_\lambda$ 非零，因此由 (a) 该像本性。典范映射的核为 $\bigcap E_\lambda=0$，像包含每个单坐标 $F'_\lambda$，故包含其直和。由习题 15(c) 这直和在目标中本性，从而典范映射本性。

反向本性蕴含单射，故交为零。像与每个非零坐标因子有非零交，意味着有 $x$ 属于其余所有 $E_\mu$，却不属于 $E_\lambda$，正是既约性。

---
