## 题面

设 G 是一个图，$(G_{1},\varphi_{1})$ 与 $(G_{2},\varphi_{2})$ 是图 G 的覆叠。

**a)** 设 $\psi\colon\mathrm{G}_{1}\to\mathrm{G}_{2}$ 是一个满足 $\varphi_{2}\circ\psi=\varphi_{1}$ 的图态射。证明有 $\psi(x\cdot\gamma)=\psi(x)\cdot\gamma$（对所有 $x\in\mathrm{Som}(\mathrm{G}_{1})$ 及每条箭 $\gamma$（属于 $\varpi_{\mathrm{G}}$，起点为 $\varphi_{1}(x)$））。

**b)** 设 $u \colon \operatorname{Som}(\mathrm{G}_1) \to \operatorname{Som}(\mathrm{G}_2)$ 是一个映射，满足 $u(x \cdot \gamma) = u(x) \cdot \gamma$（对所有 $x \in \operatorname{Som}(\mathrm{G}_1)$ 及每条箭 $\gamma$（属于 $\varpi_{\mathrm{G}}$，起点为 $\varphi_1(x)$））。证明存在唯一的图态射 $\psi \colon \mathrm{G}_1 \to \mathrm{G}_2$，使得 $\varphi_2 \circ \psi = \varphi_1$ 且 $\operatorname{Som}(\psi) = u$。

**c)** 设 X 是一个集合，$p: X \to \text{Som}(G)$ 是一个映射。假设给定了 $\varpi_{G}$ 相对于 p 在 X 上的一个作用。证明存在一个以 X 为顶点集的图 $G'$ 及一个图态射 $\varphi: G' \to G$，使得 $\text{Som}(\varphi) = p$，$(G', \varphi)$ 是 G 的一个覆叠，且 $\varpi_{G}$ 在 $\text{Som}(G')$ 上的作用与给定的作用一致。

## 解答

**a)** $\psi$ 把一条提升箭送成在目标覆叠中具有同一底箭、从 $\psi(x)$ 出发的箭。以唯一提升逐步应用，得到对所有道路类的等变性。

**b)** 公式中的右作用要求 $u$ 保纤维（取单位箭也能读出）。对 $G_1$ 中从 $x$ 出发的箭 $f$，令其像为 $\varphi_1(f)$ 从 $u(x)$ 出发的唯一提升。由等变性其终点是 $u(t(f))$，由唯一性兼容反箭，因此与 $u$ 一起构成图态射，且是唯一选择。

**c)** 顶点取 $X$，箭取满足 $o(f)=p(x)$ 的 $(x,f)$。起点为 $x$、终点为 $x\cdot[f]$，反箭为 $(x\cdot[f],\bar f)$；由作用的逆元律，这是反向的对合。投影在顶点为 $p$、在箭上取 $f$，对每个规定起点与底箭有恰一提升，所以是覆叠。诱导的作用在生成箭上与原作用相同，故全相同。

---
