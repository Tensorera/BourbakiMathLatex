## 题面

¶ 设 X 是一个分配格（《集合论》，第三章，§ 1，习题 16），它有一个最小元 0。

a) 若 $a$ 是 $\mathbf{X}$ 的一个既约元（《集合论》，第三章，§ 4，习题 7），试证 $a$ 的一切上界所成的集是一个素预滤子。给出一个素预滤子的例子，它不是 $\mathbf{X}$ 的既约元的上界集[参见习题 17 d)]。

b) 试证 X 上每个极大预滤子都是素的[用习题 17f)]。给出分配格上的素而非极大的预滤子的一些例子[习题 17d)]。

c) 试证每个预滤子 F 都是包含 F 的素预滤子的交[若 $a \notin F$，试证包含 F 但不含 $a$ 的预滤子所成的集中的一个极大元 U 是素的，这要用习题 17f)]。

d) 设 $\Omega$ 是 X 上素预滤子所成的集。对每个 $x \in \mathbf{X}$，使对应于子集 $\mathbf{A}_x$（$\Omega$ 中由满足 $x \in \mathbf{F}$ 的素预滤子 F 组成的子集）。试证映射 $x \to \mathbf{A}_x$（X 到 $\mathfrak{P}(\Omega)$ 中的映射）是单射且保序，$\mathbf{A}_{\mathrm{inf}(x,y)} = \mathbf{A}_x \cap \mathbf{A}_y$，并且

$$
\mathbf {A} _ {\sup (x, y)} = \mathbf {A} _ {x} \cup \mathbf {A} _ {y}.
$$

## 解答

**(a)** 对非零的析取既约元 $a$，若 $a\le x\vee y$，则 $a=(a\wedge x)\vee(a\wedge y)$，所以 $a=a\wedge x$ 或 $a=a\wedge y$。故主上集 $\uparrow a$ 是素预滤子。若“既约元”约定允许 $0$（$0$ 确满足析取既约等式），须加 $a\ne0$，因为 $\uparrow0$ 是全格。例 $(0,1]$ 在 $[0,1]$ 中为素预滤子但无最小元。

**(b)** 设 $F$ 极大而 $x,y\notin F$。由习题 17(f) 分别有 $u,v\in F$ 满足 $x\wedge u=0=y\wedge v$。令 $w=u\wedge v\in F$。若 $x\vee y\in F$，则 $(x\vee y)\wedge w=0$ 属于 $F$，矛盾。三点链最高元的主上集说明素者可以非极大。

**(c)** 固定 $a\notin F$，在含 $F$ 且避开 $a$ 的预滤子中取 Zorn 极大元 $U$（链并仍避开 $a$）。若 $x,y\notin U$ 而 $x\vee y\in U$，则分别有 $u,v\in U$ 使 $x\wedge u\le a$、$y\wedge v\le a$：由习题 17(f) 添入该元素生成的预滤子必须含 $a$，若不能生成，则有相应合取为 $0$。分配律给 $(x\vee y)\wedge u\wedge v\le a$，左边属于 $U$，于是 $a\in U$，矛盾。因此 $U$ 素，并且每个不在 $F$ 的点都可被这样的 $U$ 排除，得到交公式。

**(d)** 向上封闭给保序，合取封闭及向上封闭给 $A_{x\wedge y}=A_x\cap A_y$，素性及向上封闭给 $A_{x\vee y}=A_x\cup A_y$。若 $x\not\le y$，则 $x\ne0$，主预滤子 $\uparrow x$ 排除 $y$；由 (c) 有素预滤子包含 $x$ 而排除 $y$，故 $A_x\not\subset A_y$。因此嵌入反映序，尤其单射。

---
