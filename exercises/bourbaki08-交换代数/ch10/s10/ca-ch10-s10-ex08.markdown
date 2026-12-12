## 题面

**第 8 题**

沿用上一习题的记号，并进而假设环 A 是 Noether 的。用 x 表示由 x 生成的理想。

**a)** 设 m 为整数。证明存在整数 $n_{0} \geqslant m$，使得当 $n \geqslant n_{0}$ 时，态射 $\boldsymbol{\Lambda}(\Delta(\mathbf{x})^{n-m}) : \mathbf{K}_{\bullet}(\mathbf{x}^{n}, \mathrm{A}) \longrightarrow \mathbf{K}_{\bullet}(\mathbf{x}^{m}, \mathrm{A})$ 在次数 $\geqslant 1$ 的同调上诱导 0（注意有 $\boldsymbol{\Lambda}^{p}(\Delta(\mathbf{x}^{n-m}))(\mathbf{K}_{p}(\mathbf{x}^{n}, \mathrm{A})) \subset x^{n-m}\mathbf{K}_{p}(\mathbf{x}^{m}, \mathrm{A})$；由 Artin–Rees 引理推出存在整数 $n_{0}$，使 $Z_{p}(\mathbf{x}^{m}, \mathrm{A}) \cap x^{n_{0}}\mathbf{K}_{\bullet}(\mathbf{x}^{m}, \mathrm{A})$ 包含于 $x^{rm}Z_{p}(\mathbf{x}^{m}, \mathrm{A})$，从而包含于 $B_{p}(\mathbf{x}^{m}, \mathrm{A})$）。

**b)** 定义一个从 $\varinjlim_{n}\mathrm{Ext}_{\mathrm{A}}^{p}(\mathrm{A}/x^{n},\mathrm{M})$ 到 $\mathrm{H}^p (\mathbf{x}^\infty ,\mathrm{M})$ 上的典范同构（化为证明 $\mathrm{H}^p (\mathbf{x}^\infty ,\mathrm{M})$ 在 $p\geqslant 1$ 且 M 内射时为零；在这一情形注意 $\mathrm{H}^p (\mathbf{x}^\infty ,\mathrm{M})$ 与 $\mathrm{Hom}_{\mathrm{A}}(\mathrm{H}_p(\mathbf{x}^n,\mathrm{M}))$ 的归纳极限等同，并利用 $a)$）。特别地，若 A 是局部的且 $x$ 是 A 的定义理想，则分次 A-模 $\mathrm{H}_{\mathrm{A}}(\mathrm{M})$ 典范同构于 $\mathrm{H}^{\bullet}(\mathbf{x}^{\infty},\mathrm{M})$。

**c)** 假设环 A 是维数 $d$ 的局部 Noether 环；设 $\mathbf{x} = (x_{1},\ldots ,x_{d})$ 为 $\mathfrak{m}_{\Lambda}$ 中元素的一个极大割序列。证明 A-模 $\mathrm{H}_{\mathrm{A}}^{d}(\mathrm{M})$ 与 A-模的归纳系统 $(\mathrm{M}_p,u_{qp})$ 的极限等同，其中 $\mathrm{M}_p$ 为商模 $\mathrm{M} / (x_1^p\mathrm{M} + \dots +x_d^p\mathrm{M})$，而 $u_{qp}:\mathrm{M}_p\to \mathrm{M}_q$（$q\geqslant p$）是由比率为 $(x_{1}\dots x_{d})^{q - p}$ 的乘法映射诱导的同态。

## 解答

**a)** 每个 $x_i^m$ 零化 $H_p(K_\bullet(\mathbf x^m,A))$，链同伦由与 $e_i$ 的外积给出。若 $r$ 是序列长度，$(\mathbf x)^{rm}\subset(x_1^m,\ldots,x_r^m)$，故 $(\mathbf x)^{rm}$ 将全部循环送入边界。对循环子模 $Z_p\subset K_p$ 用 Artin–Rees，可取 $b$ 使 $Z_p\cap(\mathbf x)^bK_p\subset(\mathbf x)^{rm}Z_p$。从 $n$ 到 $m$ 的链映射在次数 $p\ge1$ 逐基乘 $x_J^{n-m}\in(\mathbf x)^{n-m}$，故只要 $n-m\ge b$，其循环像是边界。对有限多个正次数统一取界即可。

**b)** 习题 7 的极限复形逐项是局部化的有限直和，对模的短正合列逐项正合。零次同调为所有被每个 $x_i$ 的某个幂杀掉的元素，等于 $\Gamma_{(\mathbf x)}(M)$。若 $M$ 内射，Koszul 余链第 $p$ 上同调规范为 $\operatorname{Hom}_A(H_p(K_\bullet(\mathbf x^n,A)),M)$。由 a) 它的正次归纳极限为零。于是极限上同调是 $\Gamma_{(\mathbf x)}$ 的右导出函子，即习题 1(a) 的 Ext 极限，给规范同构。若 $(\mathbf x)$ 为定义理想，其幂与极大理想的幂共尾，故得题末断言。

**c)** 在第 $p$ 个阶段，Koszul 余链的 $d$ 次上同调是 $M/(x_1^p,\ldots,x_d^p)M$。最高外幂上的过渡映射乘 $(x_1\cdots x_d)^{q-p}$。有限局部环的极大割序列生成定义理想，这里由参数系性质得到。结合 b) 及极限正合性即可。

---
