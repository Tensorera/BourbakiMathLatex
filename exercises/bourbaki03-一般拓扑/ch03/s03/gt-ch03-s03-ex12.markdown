## 题面

a) 设 $G'$ 是一个完备豪斯多夫群；设 $G_{0}$ 是 $G'$ 的一个稠密子群，异于 $G'$ ；并设 G 是给 $G_{0}$ 赋以离散拓扑所得到的拓扑群。则恒等映射 $G \rightarrow G_{0}$ 是一个双射连续同态，但它的连续扩张 $\hat{G} \rightarrow \hat{G}_{0}$ 不是满射的。

\* b) 设 G 是群 $\mathbf{Q}^2$ ，$\theta$ 是一个无理数，$u$ 是 G 到 R 中的连续同态 $(x,y)\to x + \theta y$ ，并设 $\mathrm{G}' = u(\mathrm{G})$ 。则 $u: \mathrm{G}\to \mathrm{G}'$ 是双射的，但它的连续扩张 $\hat{\mathrm{G}}\to \hat{\mathrm{G}}'$ 不是单射的。

c) 由 a) 与 b) 构造一个双射连续同态 $\mathbf{G} \to \mathbf{G}'$ （豪斯多夫交换群之间的）的例子，其连续扩张 $\hat{\mathbf{G}} \to \hat{\mathbf{G}}'$ 既非单射也非满射*。

## 解答

**a)** 离散拓扑使恒等映射 $G\to G_0$ 连续，且 $G$ 自身完备。$G_0$ 稠密嵌入完备 Hausdorff 群 $G'$，故其完备化为 $G'$。所给映射的延拓仍是从离散的 $G_0$ 到 $G'$ 的包含，其像 $G_0$ 为真子群，故不满射。

**b)** $\theta$ 无理使 $x+\theta y=0$ 对有理 $x,y$ 只有零解，所以 $u$ 到其像双射。$\widehat G=\mathbb R^2$，而像因含 $\mathbb Q$ 在 $\mathbb R$ 中稠密，故 $\widehat G'=\mathbb R$。延拓仍为 $(x,y)\mapsto x+\theta y$，其核是非零直线 $\{(-\theta y,y):y\in\mathbb R\}$，故不单射。

**c)** 在 a) 取 $G_0=\mathbb Q$、$G'=\mathbb R$，将该例的双射与 b) 的双射作积。于是
$$
\mathbb Q_{\rm disc}\times\mathbb Q^2\longrightarrow
\mathbb Q\times(\mathbb Q+\theta\mathbb Q),\qquad
(q,x,y)\longmapsto(q,x+\theta y)
$$
连续且双射，右侧用 $\mathbb R$ 的子空间拓扑（各因子）。其完备化为 $\mathbb Q_{\rm disc}\times\mathbb R^2\to\mathbb R^2$ 上的同一公式。它有上述非平凡核，且像的第一坐标只能为有理数，故既非单射也非满射。

---
