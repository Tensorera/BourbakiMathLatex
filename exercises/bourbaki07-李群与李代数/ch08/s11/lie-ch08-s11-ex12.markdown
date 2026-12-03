## 题面

**第 12 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

假设 g 是半单的。令 $x \in g$，并令 s（分别地 n）为 x 的半单（分别地幂零）分量。令 $a_{x}$（分别地 $a_{s}$）为 x（分别地 s）在 g 中的交换子。

**a)** 证明 $n$ 是半单代数 $\mathcal{D}(\mathfrak{a}_s)$ 的幂零元素，且 $n$ 在 $\mathfrak{a}_s$ 中的交换子等于 $\mathfrak{a}_x$。由此推出 $\dim \mathfrak{a}_x < \dim \mathfrak{a}_s$（若 $n \neq 0$，即若 $x$ 不是半单的）。

**b)** 证明 $\dim \mathfrak{a}_x = \mathrm{rk}(\mathfrak{g})$ 当且仅当 $n$ 是 $\mathcal{D}(\mathfrak{a}_s)$ 的主幂零元素。

**c)** 置 $\mathrm{G} = \mathrm{Aut}_{e}(\mathfrak{g})$。证明对所有 $\lambda \in k$，存在 $\sigma_{\lambda} \in G$ 使得 $\sigma_{\lambda}x = s + \lambda^{2}n$。（证明：若 $n \neq 0$，则存在一个 $sl_{2}$ 三元组（在 $a_{s}$ 中），其第一分量为 n，由此得到一个同态 $\varphi : \mathbf{SL}(2, k) \to \mathbf{G}$；取 $\sigma_{\lambda}$ 为在 $\varphi$ 下 $\mathbf{SL}(2, k)$ 的适当对角元素的像。）由此推出 s 属于 G.x 在 Zariski 拓扑中的闭包。

$d$ ) 证明，若 $x$ 不是半单的，则 $x$ 不属于 G.s 在 Zariski 拓扑中的闭包（利用不等式 $\dim \mathfrak{a}_x < \dim \mathfrak{a}_s$，参见 $a$ )）。

**e)** 假设 $k$ 代数闭。证明下列性质等价：

**(i)** $x$ 是半单的；

**(ii)** G.x 在 g 中是 Zariski 拓扑意义下闭的。

（蕴含关系 (ii) $\Longrightarrow$ (i) 由 c) 得到。若 (i) 成立且 $x'$ 属于 G.x 的闭包，则§8的习题15表明 $s'$（$x'$ 的半单分量）属于 G.x，于是 $x'$ 属于 G. $s'$ 的闭包；对 $x'$ 与 $s'$ 应用 d) 即得结论。）

$f$ ) 假设 $k$ 代数闭。令 $\mathrm{F}_x$ 为由元素 $y\in \mathfrak{g}$（满足 $f(x) = f(y)$，对每个不变多项式函数 $f$（$\mathfrak{g}$ 上的））组成的集合；我们有 $y\in \mathrm{F}_x$ 当且仅当 $y$ 的半单分量 G-共轭于 $s$（§8习题17）。证明 $\mathrm{F}_x$ 是 G 的有限多条轨道的并，且轨道条数 $\leq 3^{l(x)}$，其中 $l(x)$ 是 $\mathcal{D}(\mathfrak{a}_s)$ 的秩。这些轨道中只有一条是闭的：$s$ 的轨道；只有一条在 $\mathrm{F}_x$ 中是开的：由元素 $y\in \mathrm{F}_x$（满足 $\dim \mathfrak{a}_y = \operatorname {rk}(\mathfrak{g})$）组成的那条。

## 解答

---
