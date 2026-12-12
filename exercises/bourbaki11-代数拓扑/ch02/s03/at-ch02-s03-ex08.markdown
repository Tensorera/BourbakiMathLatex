## 题面

设 G 是一个连通图，$a$ 是 G 的一个顶点。

**a)** 设 $(\mathrm{G}_{1},\varphi_{1})$ 与 $(\mathrm{G}_{2},\varphi_{2})$ 是图 G 的覆叠。设 $u\colon\operatorname{Som}(\mathrm{G}_{1})\to\operatorname{Som}(\mathrm{G}_{2})$ 是一个满足 $u(x)\cdot\gamma=u(x\cdot\gamma)$ 的映射

（对所有 $\gamma \in \varpi_{\mathrm{G},a}$ 及每个顶点 $x$（属于 $\mathrm{G}_1$ 且满足 $\operatorname{Som}(\varphi_1)(x) = a$））。证明存在唯一的图态射 $\psi: \mathrm{G}_1 \to \mathrm{G}_2$ 使得 $\psi = \operatorname{Som}(u)$。

**b)** 设 X 是一个赋有群 $\varpi_{\mathrm{G},a}$ 的作用的集合。证明存在图 G 的一个覆叠 $(\mathrm{G}',\varphi)$，使得 $\operatorname{Som}(\varphi)^{-1}(a) = \mathrm{X}$，且 $\varpi_{\mathrm{G}}$ 在 $\operatorname{Som}(\mathrm{G}')$ 上的作用诱导出 $\varpi_{\mathrm{G},a}$ 在 X 上给定的作用。

## 解答

**a)** 规范说法是先给 $a$-纤维上的等变映射 $u_a$，再唯一扩张为覆叠态射。对每个底顶点 $v$ 选道路类 $c_v:a\to v$，取 $c_a=1$。在 $v$-纤维定义
$$
u_v(x)=u_a(x\cdot c_v^{-1})\cdot c_v .
$$
更换 $c_v$ 相当于在 $a$ 上用一个闭路，因等变而保持定义。若 $\gamma:v\to w$，在 $a$ 上应用等变性于 $c_v\gamma c_w^{-1}$，得到 $u_w(x\cdot\gamma)=u_v(x)\cdot\gamma$。由习题 7 得唯一覆叠态射。若题面已经把 $u$ 指定在所有顶点，只对 $a$ 纤维加条件，则不能保证这个全体映射被保留：以单边为底、取两个平凡二重覆叠，一端上的 $u$ 恒等而另一端交换两层，符合题面纤维条件却不延为覆叠态射。

**b)** 同样取 $c_v$，令 $v$ 上的纤维为 $X$ 的一份，且在 $a$ 标记为 $X$ 自身。定义
$$
(x,v)\cdot\gamma=\bigl(x\cdot(c_v\gamma c_w^{-1}),w\bigr),\qquad \gamma:v\to w .
$$
单位及结合由中间 $c_w^{-1}c_w$ 消去，且在 $a$ 恰为指定作用。习题 7(c) 构造所求覆叠。

---
