## 题面

\* a) 设 $\mathcal{U}$ 表示实直线 $\mathbf{R}$ 上的加法一致结构，$\mathcal{U}_1$ 表示 $\mathbf{R}$ 上由扩充实直线 $\overline{\mathbf{R}}$ 的一致结构诱导的一致结构，$\mathcal{U}_2$ 表示 $\mathbf{R}$ 上由单点紧化 $\tilde{\mathbf{R}} = \mathbf{P}_1(\mathbf{R})$（$\mathbf{R}$ 的）的一致结构诱导的一致结构。证明 $\mathcal{U}$ 比 $\mathcal{U}_1$ 严格细，$\mathcal{U}_1$ 比 $\mathcal{U}_2$ 严格细，且这三个一致结构诱导的拓扑相同；又 $\mathbf{R}$ 关于这三个一致结构的完备化分别是 $\mathbf{R}$、$\overline{\mathbf{R}}$ 与 $\tilde{R}$。R 的恒等映射由连续性延拓为一个单而非满的映射 $R \rightarrow \overline{R}$ 以及一个满而非单的映射 $\overline{R} \rightarrow \tilde{R}$。

b) 由 a) 推出一个例子：两个 Hausdorff 一致空间 X、Y 以及一个一致连续双射 $u: X \rightarrow Y$，其连续延拓 $\overline{u}: \hat{X} \rightarrow \hat{Y}$ 既非单又非满。*

## 解答

**(a)** $\overline{\mathbf R}$ 可通过 $\arctan$ 与一个闭实区间同胚，因此在 $\mathbf R$ 上诱导的 $\mathcal U_1$ 可用距离 $|\arctan x-\arctan y|$ 表示。因 $\arctan$ Lipschitz，通常一致结构 $\mathcal U$ 比 $\mathcal U_1$ 细。取 $x_n=n,y_n=n+1$ 可见反向不存在一致控制，所以严格。把 $\overline{\mathbf R}$ 的两个无穷端点合为一点，所得是 $\widetilde{\mathbf R}$；这个映射连续且源紧，故一致连续，得到 $\mathcal U_1$ 比 $\mathcal U_2$ 细。取 $x_n=n,y_n=-n$，在一点紧化中它们趋于同一点，而在两点紧化中趋于不同端点，故此处也严格。

三个空间在 $\mathbf R$ 上都诱导通常拓扑，且 $\mathbf R$ 在各自所列的完备空间中稠密，所以完备化分别为 $\mathbf R,\overline{\mathbf R},\widetilde{\mathbf R}$。两次恒等映射的延拓正是 $\mathbf R\hookrightarrow\overline{\mathbf R}$ 和合并两个端点的 $\overline{\mathbf R}\to\widetilde{\mathbf R}$，具有题述单射、满射性质。

**(b)** 在第一份 $\mathbf R$ 上取从 $\mathcal U$ 到 $\mathcal U_1$ 的恒等映射，在第二份 $\mathbf R$ 上取从 $\mathcal U_1$ 到 $\mathcal U_2$ 的恒等映射。对两份作不交和：可把各一致度量截断到 $1$，并令不同份之间距离为 $2$，给出相应不交和一致结构。合起来的映射是一致连续双射。Cauchy 滤子最终在某一份中，所以完备化和延拓逐份计算。第一份的延拓漏掉两个无穷端点，第二份的延拓把两个无穷端点合并，因此合起来既不单射也不满射。

---
