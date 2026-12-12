## 题面

**第 4 题**

给出一个双射 A-线性映射 $u \colon \mathbf{E} \to \mathbf{F}$ 的例子，其中 $\mathbf{E}$ 和 $\mathbf{F}$ 是两个滤过 A-模，$u$ 与滤过相容，但 $\operatorname{gr}(u)$ 既非单射也非满射。（取 $\mathbf{E} = \mathbf{A}$、$\mathbf{F} = \mathbf{A}$ 但赋予另一滤过，并取 $u$ 为恒等映射。）

## 解答

取域 $K$ 及平凡环滤过（$K_n=K$ 对 $n\le0$，其余为零）。在同一个 $K$ 模 $K$ 上设 $E_n=K$ 对 $n\le0$，其余为零；设 $F_n=K$ 对 $n\le1$，其余为零。恒等映射 $u:E\to F$ 是相容的双射，因为 $E_n\subseteq F_n$。$\operatorname{gr}E$ 只有次数 $0$ 的一份 $K$，$\operatorname{gr}F$ 只有次数 $1$ 的一份 $K$，故次数零的分次同态 $\operatorname{gr}(u)$ 为零，既不单射也不满射。

---
