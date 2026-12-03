## 题面

**第 23 题**

第 6 节的约定除非另有说明均有效。

设 $\mathfrak{g}$ 为任意特征的域 $\mathbf{K}$ 上的 3 维非交换李代数。

**(a)** 若 $\mathfrak{g}$ 的中心 $\mathfrak{z} \neq \{0\}$，则 dim $\mathfrak{z} = 1$（第 1 节练习 2）且 dim $\mathcal{D}_{\mathfrak{g}} = 1$。若 $\mathfrak{z} \neq \mathcal{D}_{\mathfrak{g}}, \mathfrak{g}$ 是 $\mathfrak{z}$ 与 2 维非交换代数的乘积。若 $\mathfrak{z} = \mathcal{D}_{\mathfrak{g}}, \mathfrak{g}$ 是 3 维非交换幂零代数（第 4 节练习 9 (a)）。

**(b)** 若 $\mathfrak{z} = \{0\}$ 但 $\mathfrak{g}$ 中存在 2 维交换子代数，则该子代数唯一且等于 $\mathcal{D}_{\mathfrak{g}}$；对一切 $x \notin \mathcal{D}_{\mathfrak{g}}$，$u$（$ad x$ 在 $\mathcal{D}_{\mathfrak{g}}$ 上的限制）是该向量空间的一个双射，且在相差一个乘法常数下唯一确定。反之，每个自同构 $u$（2 维向量空间 $\mathrm{Ka} + \mathrm{Kb}$ 的）都在 $\mathfrak{g} = \mathrm{Ka} + \mathrm{Kb} + \mathrm{Kc}$ 上由条件 $[a, b] = 0$、$[c, a] = u(a)$、$[c, b] = u(b)$ 确定一个李代数结构。两个如此由自同构 $u_1, u_2$ 定义的李代数同构的充分必要条件是 $u_1$ 与 $u_2$ 的矩阵在相差一个标量因子下相似。

**(c)** 假设 g 中不存在维数 >1 的交换子代数。证明此时存在 $a \in g$，使 $a \notin (\operatorname{ad} a)g$（假设某元素 x 不具有此性质，利用 Jacobi 恒等式证明另一元素具有所需性质）。于是存在 g 的基 $(a, b, c)$，使 $[a, b] = c$、$[a, c] = \beta b$、$[b, c] = \gamma a$，其中 $\beta \neq 0$ 且 $\gamma \neq 0$，且 g 单。设 $\phi$ 为 g 到外幂 $\bigwedge^{2}\mathfrak{g}^{*}$（$\mathfrak{g}$ 的对偶空间的外幂）上的典范同构，它在相差一个可逆常数因子下确定（《代数》第 III 章第 8 节第 5 号）；设 $u$ 为 $\mathfrak{g}$ 到 $\mathfrak{g}^{*}$ 的、由条件 $\langle [x,y],u(z)\rangle = \langle x\wedge y,\phi (z)\rangle$ 定义的线性映射；双线性形式 $\Phi (x,y) = \langle x,u(y)\rangle$（在 $\mathfrak{g}\times \mathfrak{g}$ 上）对称且非退化，且 $2\Phi$ 是 $\mathfrak{g}$ 的 Killing 形式，相差一个 $\neq 0$ 的因子。K 上两个 3 维单李代数同构的充分必要条件是相应的双线性形式在相差一个 $\neq 0$ 的常数因子下等价。

**(d)** 若 $\mathbf{K}$ 的特征不是 2，则 (c) 中定义的单代数 $\mathfrak{g}$ 同构于李代数 $\mathfrak{o}(\Phi)$（即形式正交群 $\mathbf{G}(\Phi)$ 的李代数）（第 1 节练习 26 (a)）。要在 $\mathfrak{g}$ 中存在向量 $x$，使 ad $x$ 容许与 $x$ 不成比例的特征向量，其充分必要条件是 $\Phi$ 的指标 $>0$；此时 $\mathfrak{g}$ 容许一个基 $(a, b, c)$，使 $[a, b] = b$、$[a, c] = -c$、$[b, c] = a$。

**(e)** 若 K 的特征为 2，证明 g 上不存在 2-映射，因而 g 不是某个形式群的李代数。证明 g 容许非内导子的导子。

## 解答

---
