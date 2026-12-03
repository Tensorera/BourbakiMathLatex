## 题面

¶ 设 G 是一个具有表现 (t, r) 的群，其中 $\mathbf{t} = (t_{i})_{i \in I}$ 与 $\mathbf{r} = (r_{j})_{j \in J}$ ；令 $\mathrm{F}((\mathrm{T}_{i})_{i \in I})$ 表示自由群 $\mathrm{F}(I)$，并令 $\mathbf{T} = (\mathrm{T}_{i})$ 。另一方面，设 $x = (x_{\alpha})_{\alpha \in A}$ 是 G 的一个生成族；记

$$
\mathrm{F} (\mathbf {A}) = \mathrm{F} ((\mathbf {X} _ {\alpha}) _ {\alpha \in A}),
$$

$\mathbf{X} = (\mathbf{X}_{\alpha})$ ，而 $\mathbf{R}_{\mathbf{x}}$ 表示 $\mathbf{x}$ 的关系子集；它是 $\mathrm{F(A)}$ 的一个正规子群。对所有 $i \in \mathbf{I}$ ，设 $\phi_i(\mathbf{X})$ 为 $\mathrm{F(A)}$ 中使 $t_i = \phi_i(\mathbf{x})$ 在 $\mathbf{G}$ 中成立的元素；对所有 $\alpha \in \mathbf{A}$ ，设 $\psi_{\alpha}(\mathbf{T})$ 为 $\mathrm{F(I)}$ 中使 $x_{\alpha} = \psi_{\alpha}(\mathbf{t})$ 在 $\mathbf{G}$ 中成立的元素。证明 $\mathbf{R}_{\mathbf{x}}$ 是 $\mathrm{F(A)}$ 中由元素 $\mathbf{X}_{\alpha}^{-1} \psi_{\alpha}(\phi_i(\mathbf{X})_{i \in I}), \alpha \in \mathbf{A}$ 与 $r_j(\phi_i(\mathbf{X})_{i \in I}) j \in J$ 生成的正规子群。（若 $\mathbf{R}_{\mathbf{x}}'$ 表示 $\mathrm{F(A)}$ 中由上述元素生成的正规子群，则 $\mathbf{R}_{\mathbf{x}}' \subset \mathbf{R}_{\mathbf{x}}$ ；另一方面，证明同态 $\mathrm{F(I)} \to \mathrm{F(A)}$ （由诸 $\phi_i$ 所定义）在过渡到商时给出一个同态 $\mathrm{G} \to \mathrm{F(A)} / \mathrm{R}_{\mathbf{x}}'$ ，它是典范同态 $\mathrm{F(A)} / \mathrm{R}_{\mathbf{x}}' \to \mathrm{F(A)} / \mathrm{R}_{\mathbf{x}} = \mathrm{G}$ 的逆。）

## 解答

记 $\Phi:F(I)\to F(A)$ 为 $T_i\mapsto\phi_i(\mathbf X)$ 的同态，$N$ 为题列两类元素的正规闭包。代入 $\mathbf x$ 时，第一类取值 $x_\alpha^{-1}\psi_\alpha(\mathbf t)=1$，第二类取值 $r_j(\mathbf t)=1$，故 $N\subseteq R_{\mathbf x}$。设 $Q=F(A)/N$，得到满射 $\pi:Q\to G$。

由于 $\Phi(r_j)\in N$，同态 $F(I)\to Q$ 借给定表现降为 $\theta:G\to Q$，满足 $\theta(t_i)=\overline{\phi_i(\mathbf X)}$，其中上横线表示在 $Q$ 中的像。于是 $\pi\theta$ 在所有 $t_i$ 上是恒等。对每个 $\alpha$，
$$
\theta\pi(\overline{X_\alpha})=\theta(x_\alpha)
=\overline{\psi_\alpha(\phi_i(\mathbf X)_{i\in I})}
=\overline{X_\alpha},
$$
末一步使用第一类关系。故 $\theta\pi$ 也是恒等，$\pi$ 是同构。这等价于 $R_{\mathbf x}=N$。

---
