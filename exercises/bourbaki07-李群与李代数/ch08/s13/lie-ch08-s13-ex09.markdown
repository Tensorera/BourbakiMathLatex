## 题面

**第 9 题**

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

记号沿用第3节.VII，$C_l$ 型（$l \geq 1$）。特别地，我们把 $\mathrm{Aut}_e(\mathfrak{g})$ 与 $\mathbf{Sp}(\varPsi)/\{\pm 1\}$ 的一个子群等同起来。证明辛平延（《代数学》第IX章§4习题6）在 $\mathbf{Sp}(\varPsi)/\{\pm 1\}$ 中的像属于 $\mathrm{Aut}_e(\mathfrak{g})$。由此推出 $\mathrm{Aut}_e(\mathfrak{g}) = \mathbf{Sp}(\varPsi)/\{\pm 1\}$（《代数学》第IX章§5习题11），并且 $\mathrm{Aut}(\mathfrak{g})/\mathrm{Aut}_e(\mathfrak{g})$ 可以与 $k^*/k^{*2}$ 等同起来。

## 解答

辛横截元为 $v\mapsto v+c\Psi(u,v)u$。它是 $I+N=\exp N$，其中秩一 $N\in\mathfrak{sp}$ 且 $N^2=0$，故伴随像为 $\exp(\operatorname{ad}N)$。辛群由这些横截元生成，因此其模 $\{\pm I\}$ 的像正是初等群。全部自同构由辛相似群模标量给出；相似因子取遍 $k^\times$（在一对互为对偶的最大各向同性空间之一上乘任意比例），而标量矩阵的因子为平方。因此余群是 $k^\times/k^{\times2}$。

---
