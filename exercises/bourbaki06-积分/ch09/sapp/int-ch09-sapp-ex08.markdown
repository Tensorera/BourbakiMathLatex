## 题面

设 E 与 F 是两个实 Hilbert 空间。在 $E \otimes F$ 上存在一个 Hausdorff 准 Hilbert 空间结构，使得 $(x_{1} \otimes y_{1}|x_{2} \otimes y_{2}) = (x_{1}|x_{2}) \cdot (y_{1}|y_{2})$（对 E 中的 $x_{1}, x_{2}$ 与 F 中的 $y_{1}, y_{2}$）。用 $E \otimes_{2} F$ 表示 $E \otimes F$ 的 Hilbert 空间完备化。

**a)** 若 $\mathbf{E}'$（相应地，$\mathbf{F}'$）是 $\mathbf{E}$（相应地，$\mathbf{F}$）的一个闭线性子空间，证明 $\mathbf{E}' \otimes_2 \mathbf{F}'$ 可以等同于 $\mathbf{E} \otimes_2 \mathbf{F}$ 中由元素 $x \otimes y$（满足 $x \in \mathbf{E}'$ 与 $y \in \mathbf{F}'$）生成的闭线性子空间。

**b)** 假设 E（相应地，F）是闭线性子空间族 $(\mathrm{E}_{\alpha})_{\alpha\in\mathbf{A}}$（相应地，$(\mathrm{F}_{\beta})_{\beta\in\mathbf{B}}$）的 Hilbert 和（TVS, V, §2, No. 2, Def. 2）。证明 $E\otimes_{2}F$ 是闭线性子空间族 $(\mathrm{E}_{\alpha}\otimes_{2}\mathrm{F}_{\beta})_{(\alpha,\beta)\in\mathbf{A}\times\mathbf{B}}$ 的 Hilbert 和。

**c)** 若 $(e_i)_{i\in \mathbf{I}}$（相应地，$(f_j)_{j\in \mathbf{J}})$）是 E（相应地，F）的标准正交基，则族 $(e_i\otimes f_j)_{(i,j)\in \mathbf{I}\times \mathbf{J}}$ 是 $\mathbf{E}\otimes_2\mathbf{F}$ 的标准正交基。

**d)** 设 $\mathbf{G}$ 是一个实 Hilbert 空间。定义从 $\mathbf{E} \otimes_{2} \mathbf{F}$ 到 $\mathbf{F} \otimes_{2} \mathbf{E}$ 上以及从 $(\mathbf{E} \otimes_{2} \mathbf{F}) \otimes_{2} \mathbf{G}$ 到 $\mathbf{E} \otimes_{2} (\mathbf{F} \otimes_{2} \mathbf{G})$ 上的典范同构。

**e)** 设 $E_{1}$ 与 $F_{1}$ 是两个实 Hilbert 空间，$u:E\to E_{1}, v:F\to F_{1}$ 是连续线性映射。证明 $u\otimes v$ 可以由连续性延拓为连续线性映射 $u\otimes_{2}v$（$E\otimes_{2}F$ 到 $E_{1}\otimes_{2}F_{1}$ 中的），且 $\|u\otimes_{2}v\|=\|u\|\cdot\|v\|$。

## 解答

先在代数张量积上由双线性延拓定义内积。给定任一张量，取包含其各表达式所用因子的有限维子空间，各选标准正交基。张量在乘积基下的内积平方等于实系数平方和，故正定且与表达式无关，并有 $\|x\otimes y\|=\|x\|\|y\|$。

**a)** 自然映射 $E'\otimes F'\to E\otimes F$ 保持该内积，从而是等距嵌入。经完备化仍等距，像恰是代数简单张量所张成空间的闭包。

**b)** 两种不同 $(\alpha,\beta)$ 对应的子空间两两正交，因为至少有一个因子正交。对 $x\in E,y\in F$，分别用有限多个分量的和 $x_0,y_0$ 逼近，则
\[
\|x\otimes y-x_0\otimes y_0\|
\le\|x-x_0\|\|y\|+\|x_0\|\|y-y_0\|.
\]
由此这些子空间的代数和稠密，故为 Hilbert 正交和。

**c)** 直接计算知各 $e_i\otimes f_j$ 标准正交；用 **b)** 于一维分解，或以有限基展开逼近两因子，可知族完备。

**d)** $x\otimes y\mapsto y\otimes x$ 保持内积并有逆，故延拓为典范等距同构。类似地，在两种括号各自的稠密线性子空间之间，$(x\otimes y)\otimes z\mapsto x\otimes(y\otimes z)$ 保持内积，因为两边配对均等于三个因子内积的乘积。其像稠密，故延拓为所求同构。

**e)** 用 $F$ 上有限标准正交族把有限张量写成 $t=\sum_i x_i\otimes f_i$，则 $\|t\|^2=\sum_i\|x_i\|^2$，而 $(u\otimes1)t$ 的平方范数至多 $\|u\|^2\sum_i\|x_i\|^2$。对 $1\otimes v$ 同理，复合得 $\|u\otimes v\|\le\|u\|\|v\|$，故唯一延拓。取单位向量 $x,y$，利用延拓在 $x\otimes y$ 上取得范数 $\|ux\|\|vy\|$，再对 $x,y$ 取上确界给反向不等式。若某映射定义域为零空间，则等式两侧均为零。

---
