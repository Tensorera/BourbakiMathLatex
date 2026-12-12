## 题面

**第 11 题** \*

令 $(\mathbf{W},\mathbf{S})$ 为 Coxeter 系统。令 $\Gamma_{\infty}$ 为顶点集是 $\mathbf{S}$ 的图；两个顶点 $s,s'$ 以一条边相连，当且仅当 $m(s,s')\neq \infty$。令 $\mathrm{S}_{\alpha}$ 为 $\Gamma_{\infty}$ 的连通分支。证明 $\mathbf{W}$ 可以认作各 $\mathrm{W}_{\mathrm{S}_{\alpha}}$ 的自由积。特别地，每个元素 $w\in \mathbf{W}$ 都能唯一地写成乘积 $w_{1}\ldots w_{h}$，其中 $w_{i}\neq 1$，$w_{i}$ 属于 $\mathrm{W}_{\mathrm{S}_{\alpha_i}}$，且有 $\alpha_{i}\neq \alpha_{i + 1}$（$1\leqslant i\leqslant h - 1$）；证明 $w$ 的长度等于各 $w_i$ 的长度之和。*

## 解答

不同连通分支之间的 $m(s,s')$ 都是无穷，Coxeter 表示无跨分支的关系。各分支的子表示定义对应的标准抛物子群，因此整个表示正是它们的自由积表示。自由积正规形给出所述唯一的交替分支乘积。对任何 $S$-词，先在同一分支内缩短并合并相邻的同分支块，删零块后反复做，直到得自由积正规形；操作不增加各块字长之和。因此任一表示的总长度至少为正规形各因子最短长度之和，拼接这些最短词给反向界。

---
