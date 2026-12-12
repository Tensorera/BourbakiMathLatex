## 题面

让 $\gamma$ 为一个序数 $>1$ ，并且对于每个序数 $\alpha$ ，让 $\mathbf{L}(\alpha)$ 表示指数 $\lambda_{i}$ （在如练习12（a）中所给出的表达式 $\alpha$ 中）所成的集合。

(a) 证明 $\lambda_{i} \leqslant \alpha$ 对于每一个 $\lambda_{i} \in \mathbf{L}(\alpha)$ ，以及 $\lambda_{i} = \alpha$ （对这些序数之一而言）仅当 $\alpha = 0$ 或者 $\alpha$ 是关于 $\xi^{\eta}$ 的临界序数时成立（练习14（c））。

(b) 通过对 n 进行归纳，定义 $\mathbf{L}_{n}(\alpha)$ 如下： $\mathbf{L}_{1}(\alpha)=\mathbf{L}(\alpha)$ ，而 $\mathbf{L}_{n}(\alpha)$ 是诸集合 $\mathbf{L}(\beta)$ （当 $\beta$ 遍历 $\mathbf{L}_{n-1}(\alpha)$ 时）的并集. 证明存在一个整数 $n_{0}$ 使得 $\mathbf{L}_{n+1}(\alpha)=\mathbf{L}_{n}(\alpha)$ 对每个 $n\geqslant n_{0}$ 成立，并且 $\mathbf{L}_{n}(\alpha)$ 的这些元素要么是0，要么是关于 $\xi^{\eta}$ 的临界序数（用反证法论证：对每个 n，考虑集合 $\bar{\mathbf{M}}_{n}(\alpha)$ 的元素 $\beta\in\mathbf{L}_{n}(\alpha)$ （即满足 $\beta\notin\mathbf{L}(\beta)$ 的元素），并假设 $\mathbf{M}_{n}(\alpha)$ 对任意 n 均非空；利用 (a) 得出矛盾。

## 解答

**(a)** 对 $\lambda\in L(\alpha)$，有 $\lambda\le\gamma^\lambda\le\alpha$。若 $\lambda=\alpha>0$，便有 $2^\alpha\le\gamma^\alpha=\alpha$，反向不等式 $2^\alpha\ge\alpha$ 总成立，故 $2^\alpha=\alpha$。由第 14 题 (c)，它是临界序数。此外 $\alpha=\gamma^\alpha$ 的唯一展开只有首幂 $\gamma^\alpha$，故此时 $L(\alpha)=\{\alpha\}$。零序数按空展开令 $L(0)=\varnothing$。

**(b)** 从根 $\alpha$ 出发，把节点 $\beta$ 的子节点标为 $L(\beta)$ 中的元素；同一标号在不同枝条不必识别。每节点只有有限个子节点。若有边不下降，则由 (a) 它是自同一标号的边，且它的节点只有这一种子标号，从此一直不变。只考虑尚未到这类节点或零的有限路径。若它们的长度无界，由有限分支性可逐步选择一个仍有任意深后代的孩子，得到无限路径；这条路径上的标号严格下降，矛盾。所以经过统一有限层数以后，每条未消失的路径皆到一个固定标号。遇到零的路径下一步消失，固定标号不变，故 $L_n(\alpha)$ 最终稳定，剩下的标号均为临界序数（若约定零保留自身，还可有零）。

---
