## 题面

**第 17 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

假设 $k$ 代数闭。设 $\mathfrak{g}$ 是李代数，$\mathfrak{h}$ 是其嘉当子代数，A 是 $\mathfrak{h}$ 的中心的子集。用 $\mathrm{E}_{\mathfrak{g}}$ 表示 $\operatorname{Aut}(\mathfrak{g})$ 的第 2 节中记作 E 的子群。证明：若 $s$ 是 $\operatorname{Aut}(\mathfrak{g})$ 的元素且 $s\mathrm{A} = \mathrm{A}$ ，则存在 $t \in \mathrm{E}_{\mathfrak{g}}$ 使得 $t\mathfrak{h} = \mathfrak{h}$ 且 $t|\mathrm{A} = \mathrm{Id}_{\mathrm{A}}$ ；特别地，$ts|_{\mathrm{A}} = s|_{\mathrm{A}}$ 。（设 $\mathfrak{a}$ 是 A 在 $\mathfrak{g}$ 中的交换子；由于 $\mathfrak{h}$ 与 $sh$ 都是 $\mathfrak{a}$ 的嘉当子代数，存在 $\theta \in \mathrm{E}_{\mathfrak{a}}$ 使得 $\theta(s\mathfrak{h}) = \mathfrak{h}$ ；把 $t$ 取为 $\mathrm{E}_{\mathfrak{g}}$ 中开拓 $\theta$ 的一个元素。）

## 解答

要得到题中提示的结论，应写 $t(s\mathfrak h)=\mathfrak h$，即 $ts$ 正规化 $\mathfrak h$。若按题面只要求 $t\mathfrak h=\mathfrak h$ 且逐点固定 $A$，取恒等即可；下面证明提示给出的更强结论。

令 $\mathfrak a=Z_{\mathfrak g}(A)$。因为 $A\subseteq Z(\mathfrak h)$ 且 $sA=A$，$\mathfrak h,s\mathfrak h$ 都在 $\mathfrak a$ 内，也都是 $\mathfrak a$ 的 Cartan 子代数（自正规化性从 $\mathfrak g$ 限制）。由本节共轭定理，有 $\theta\in E_{\mathfrak a}$ 把 $s\mathfrak h$ 送至 $\mathfrak h$。以 $\mathfrak h$ 为基准，$E_{\mathfrak a}$ 的生成指数来自 $\mathfrak a^\lambda(\mathfrak h)$ 的非零权。而 $\mathfrak a^\lambda(\mathfrak h)\subseteq\mathfrak g^\lambda(\mathfrak h)$，故同一指数在 $\mathfrak g$ 上属于 $E_{\mathfrak g}$，且限制到 $\mathfrak a$ 给出原指数。取这些指数乘积 $t$，得到 $\theta$ 的开拓。每个指数来自 $\mathfrak a$，所以逐点固定 $A$。于是 $t(s\mathfrak h)=\mathfrak h$ 且 $ts|_A=s|_A$。

---
