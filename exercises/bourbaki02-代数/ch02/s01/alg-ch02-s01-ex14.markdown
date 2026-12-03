## 题面

设 L 是一个良序集，E 是一个 A-模，且 $(\mathbf{E}_{\lambda})_{\lambda \in L}$ 是 E 的子模的一个递增族，使得：（1）存在 $\lambda \in L$ 使得 $E_{\lambda} = \{0\}$ ； (2) E 是诸 $E_{\lambda}$ （ $\lambda \in L$ ）的并； (3) 如果 $\lambda \in L$ 使得 $\mu < \lambda$ 的集合具有最大元 $\lambda'$ , $E_{\lambda}$ 是 $E_{\lambda'}$ 与一个子模 $F_{\lambda}$ 的直和；（4）若 $\lambda \in L$ 是 $\mu < \lambda$ 的集合的上确界，则 $E_{\lambda}$ 是诸 $E_{\mu}$ （ $\mu < \lambda$ ）的并。在这些条件下，证明 E 是诸 $F_{\lambda}$ 的直和。（用超限归纳法证明每个 $E_{\lambda}$ 是诸 $F_{\mu}$ 的直和，其中 $\mu \leqslant \lambda$ 。)

## 解答

将 $F_\lambda$ 只在有直接前驱的指标处计入，也可在其余指标置 $F_\lambda=0$。最小指标处的模为零，因为族递增且至少有一项为零。

超限归纳证明 $E_\lambda=\bigoplus_{\mu\leq\lambda}F_\mu$。若 $\lambda$ 有前驱 $\lambda'$，由题设的 $E_\lambda=E_{\lambda'}\oplus F_\lambda$ 和归纳假设立即成立。若 $\lambda$ 是非零极限指标，则 $E_\lambda=\bigcup_{\mu<\lambda}E_\mu$。以前所得的直和递增，每个元素在某个较早阶段已是有限和。任一有限的线性关系又落在共同的较早阶段，故其中各分量均为零。因此该并是全部较早因子的直和。

最后 $E=\bigcup_{\lambda\in L}E_\lambda$。同样用有限个分量落在共同阶段可得 $E=\bigoplus_{\lambda\in L}F_\lambda$。

---
