## 题面

**第 14 题**

令 $\mathfrak{a}_1$ 为交换李代数 $\mathbf{R}^4$, 将其识别为 $\mathbf{C}^2$. 令 $\mathfrak{a}_2$ 为交换李代数 $\mathbf{R}$. 令 $\phi$ 为从 $\mathfrak{a}_2$ 到 $\mathrm{Der}(\mathfrak{a}_1)$ 的同态, 将 1 映到导子 $(z_1, z_2) \mapsto (iz_1, i\sqrt{2}z_2)$. 令 $\mathfrak{a}$ 为由  相应的 $\mathfrak{a}_2$ 与 $\mathfrak{a}_1$ 的半直积.$\phi$

**(a)** 证明 (Int a) | $a_{1}$ 对所有 $\phi \in R$ 都包含自同构

$$
\left(z _ {1}, z _ {2}\right) \mapsto \left(e ^ {i \phi} z _ {1}, e ^ {i \sqrt {2} \phi} z _ {2}\right).
$$

**(b)** 证明 (Int a) | a₁ 在 GL(a₁) 中的闭包 G 对所有 (φ, φ') ∈ R² 都包含自同构 (z₁, z₂) ↦ (eⁱΦz₁, eⁱΦ'z₂).

**(c)** 证明 $\mathbf{L}(\mathbf{G})$ 包含  的自同态 $u: (z_1, z_2) \mapsto (z_1, 0)$, 且不存在 $\mathfrak{a}_1$$x \in \mathfrak{a}$ 使 $u = (\operatorname{ad} x) \mid \mathfrak{a}_1$.

**(d)** 推出 $\operatorname{Int}(\mathfrak{a})$ 在 $\operatorname{Aut}(\mathfrak{a})$ 中不是闭的.

## 解答

记 $D(z_1,z_2)=(iz_1,i\sqrt2 z_2)$，$e$ 为 $\mathfrak a_2$ 的生成元。对 $(x,t)\in\mathfrak a_1\rtimes\mathbb Re$，其伴随作用限制在 $\mathfrak a_1$ 上正为 $tD$。

**(a)** 取内部自同构 $\exp(\phi\operatorname{ad}e)$，其限制为 $\exp(\phi D)$，就是题列的两路旋转。

**(b)** 各内部自同构的限制均为这种形式，因为任一 $\exp(\operatorname{ad}(x+t e))$ 在 $\mathfrak a_1$ 上的限制为 $e^{tD}$，而这些限制乘积仍同型。该一参数群在二维环面中稠密：取 $t=2\pi n$，第一坐标固定，第二坐标因 $\sqrt2$ 无理而稠密；同时第一投影满射。因此闭包 $G$ 恰为独立两路旋转组成的环面。

**(c)** $L(G)$ 中所求元应写作 $u(z_1,z_2)=(iz_1,0)$，来自曲线只旋转第一路。题面无 $i$ 的实倍伸缩不在旋转群的切代数中。若 $u=tD$，比较第一坐标得 $t=1$，但第二坐标非零，矛盾。因此没有所求的 $x$ 给出这个 $u$。

**(d)** 上述 $\exp(t\operatorname{ad}e)$ 在整个 $\mathfrak a$ 上固定 $e$，并在 $\mathfrak a_1$ 上为两路旋转。取 $t=2\pi n$ 的子序列，使第二路趋于一个不在可数集 $\{e^{2\pi i\sqrt2 n}:n\in\mathbb Z\}$ 中的圆上点，第一路始终为一。极限在 $\operatorname{Aut}(\mathfrak a)$ 中（它保 $D$ 且固定 $e$），但其限制不是任何 $e^{tD}$，故不是内部自同构。由此得到不闭性。

---
