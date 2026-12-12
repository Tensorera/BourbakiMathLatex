## 题面

**第 9 题**

第 5 节的约定除非另有说明均有效。

设 $\mathfrak{g}$ 为李代数，$\mathfrak{r}$ 为其根基，$\mathfrak{n}$ 为其最大幂零理想，D 为 $\mathfrak{g}$ 的一个导子。证明 $\mathcal{D}\mathfrak{g} \cap \mathfrak{r} \subset \mathfrak{n}$。（设 $\mathfrak{d}$ 为 $\mathfrak{g}$ 的导子组成的李代数，$\mathfrak{r}'$ 为其根基。若 $x \in \mathfrak{g}$ 使得 $\mathrm{D}x \in \mathfrak{r}$，则

$$
\operatorname{ad} (\mathrm{D} x) = [ \mathrm{D}, \operatorname{ad} x ] \in \mathscr {D} \mathfrak {d} \cap \mathfrak {r} ^ {\prime}
$$

（命题 5 的推论 2），因而 $\operatorname{ad}(\mathbf{D}x)$ 幂零（定理 1），从而 $\mathbf{D}x \in \mathfrak{n}$。）

## 解答

题面正文中的 $\mathcal D\mathfrak g$ 若指导出代数，$\mathcal D\mathfrak g\cap\mathfrak r\subseteq\mathfrak n$ 就是 §5 定理 1 的结论。原题引入任意导子 $D$ 和提示中 $Dx$ 的目的，是证明更一般的 $D(\mathfrak g)\cap\mathfrak r\subseteq\mathfrak n$。

设 $\mathfrak d=\operatorname{Der}\mathfrak g$，其根基为 $\mathfrak r'$。因 $\mathfrak r$ 为特征理想，$[E,\operatorname{ad}r]=\operatorname{ad}(Er)$ 表明 $\operatorname{ad}\mathfrak r$ 是 $\mathfrak d$ 的可解理想，所以包含于 $\mathfrak r'$。若 $Dx\in\mathfrak r$，则
$$
\operatorname{ad}(Dx)=[D,\operatorname{ad}x]\in[\mathfrak d,\mathfrak d]\cap\mathfrak r'.
$$
把 §5 定理 1 应用于 $\mathfrak d$ 在 $\mathfrak g$ 上的自然表示，得 $\operatorname{ad}(Dx)$ 幂零。由于 $Dx$ 在 $\mathfrak r$ 内，最大幂零理想的判据（定理 1 的推论 7）给出 $Dx\in\mathfrak n$。

---
