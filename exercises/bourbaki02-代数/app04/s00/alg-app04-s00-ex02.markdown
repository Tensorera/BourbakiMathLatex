## 题面

¶ 保留上一个习题的记号。若 V 与 W 是 E 的子空间，则我们用 V $\prec$ W 表示关系“W 在 V + W 中具有有限余维数”。

a) 设 V 是 E 的一个子空间。我们用 $\mathfrak{A}$（相应地 $\mathfrak{a},\mathfrak{b}$）表示 V 的自同态 $u$ 中满足 $u(\mathrm{V})\prec \mathrm{V}$（相应地 $u(\mathrm{E})\prec \mathrm{V}$、$u(\mathrm{V})\prec 0$）者所成的集合。证明 $\mathfrak{A}$ 是 $\operatorname{End}_{\mathrm{K}}(\mathrm{E})$ 的一个 K-子代数，$\mathfrak{a}$ 与 $\mathfrak{b}$ 是 $\mathfrak{A}$ 的两个双边理想，其和为 $\mathfrak{A}$，且我们有 $\mathfrak{a} \cap \mathfrak{b} \subset \operatorname{End}_{\mathrm{K}}^{\mathrm{pf}}(\mathrm{E})$。

b) 设 $u, u'$ 是 $\mathfrak{A}$ 中可交换的元素；我们可以写 $u = a + b$ 与 $u' = a' + b'$，其中 $a, a'$ 属于 $\mathfrak{a}$，$b, b'$ 属于 $\mathfrak{b}$。证明元素 $[a, a'] = aa' - a'a$（$\mathfrak{A}$ 中的）属于 $\mathfrak{a} \cap \mathfrak{b}$，且它的迹不依赖于 $u$ 与 $u'$ 的分解的选取；我们把它记作 $\langle u, u' \rangle$。

c) 设 A 是 $\mathfrak{A}$ 的一个交换子代数。证明存在唯一的 K-线性映射 $\operatorname{Res}:\Omega_{\mathrm{K}}(\mathrm{A})\to \mathrm{K}$，使得 $\operatorname{Res}(udv) = \langle u,v\rangle$（对 A 中所有的 $u,v$）（利用恒等式 $[u,vw] + [v,wu] + [w,uv] = 0$）。

d) 设 $u, v \in A$；假设 $v(V) \subset V$。设 $\pi$ 是 E 的以 V 为像的投影。证明等式 $\operatorname{Res}(u dv) = \operatorname{Tr}[\pi u, v]$。由此推出，若 $u(V) \subset V$，则我们有 $\operatorname{Res} u dv = 0$（注意自同态 $[\pi u, v]$ 的平方为零）。

e) 设 $u \in \mathrm{A}$，$n \in \mathbf{N}$。证明我们有 $\operatorname{Res} u^n du = 0$。若 $u$ 在 $\mathrm{A}$ 中可逆，则我们有 $\operatorname{Res} u^{-n} du = 0$（对 $n \geqslant 2$）；若此外 $u(\mathrm{V}) \subset \mathrm{V}$，则我们有 $\operatorname{Res} u^{-1} du = \dim_{\mathrm{K}} \mathrm{V} / u(\mathrm{V})$。

$f)$ 取 $\mathrm{E} = \mathrm{K}((\mathrm{X}))$（IV, §4, No. 9, 第 38 页），$\mathrm{V} = \mathrm{K}[[\mathrm{X}]]$，并让 $\mathrm{A} = \mathrm{E}$ 通过位似作用在自身上。证明 $c)$ 的假设被满足。设 $f(\mathrm{X}) = \sum_{n} a_{n} \mathrm{X}^{n} d\mathrm{X}$ 是 $\mathrm{K}((\mathrm{X}))$ 的一个元素。证明 $\operatorname{Res} f(\mathrm{X}) d\mathrm{X}$ 等于 $a_{-1}$。由此推出：若 $g$ 是 $\mathrm{K}[[\mathrm{X}]]$ 的一个元素，满足 $g(0) = 0$ 且 $g'(0) \neq 0$，则 $\mathrm{X}^{-1}$ 在 $f(\mathrm{X})$ 与 $f(g(\mathrm{X})) g'( \mathrm{X})$ 的形式级数展开中的系数相同。

## 解答

a) 运算对象为 $E$ 的自同态。取补空间 $E=V\oplus W$，相应块矩阵 $u=\left(\begin{smallmatrix}a&b\\c&d\end{smallmatrix}\right)$。条件 $u(V)\prec V$ 恰是 $c$ 有限秩；$\mathfrak a$ 要求下排合计有限秩（$c,d$），$\mathfrak b$ 要求左列合计有限秩（$a,c$）。块乘法验证 $\mathfrak A$ 是子代数，且两者是双边理想。用到 $V$ 的投影 $\pi$，$u=\pi u+(1-\pi)u$ 给两理想之和。设 $I=\mathfrak a\cap\mathfrak b$。两个 $I$ 中元素的乘积有限秩：前者作用在 $V$ 上有限秩，而后者将像送到 $V$ 加有限维补空间。故 $I^2$ 由有限秩算子组成，且习题 1(b) 使迹在 $I$ 上线性。

b) $[a,a']\in\mathfrak a$，模 $\mathfrak b$ 等于 $[u,u']=0$，故在 $I$。改变 $a$ 或 $a'$ 只加 $t\in I$，可能的迹差为 $[t,a']$ 或 $[a,t]$ 的迹。$ta'$（或 $ta$）有限秩，因为 $a'$（或 $a$）的像在 $V$ 加有限维空间内，$t|_V$ 有限秩。习题 1(c) 说明交换两因子迹相同。由线性，差为零。故定义了双线性反对称配对。

c) 用 $a_u a_v$ 作为 $uv$ 的 $\mathfrak a$ 分量，这是允许的，因为模 $\mathfrak b$ 它等于 $uv$。由 $[a_u,a_v a_w]+[a_v,a_w a_u]+[a_w,a_u a_v]=0$，得 $\langle u,vw\rangle=\langle uv,w\rangle+\langle uw,v\rangle$；取单位两次也给 $\langle1,v\rangle=0$。这些正是 Kähler 微分的线性、Leibniz 和常数关系，故得到所求映射，而 $u\,dv$ 张成保证唯一。

d) 取 $a_u=\pi u,a_v=\pi v$，$b_v=(1-\pi)v$ 在 $V$ 上为零。$[\pi u,b_v]$ 的像在 $V$ 内，且消去 $V$，故平方零、迹为零；它也在 $I$，由 b) 得公式。若 $u$ 亦保持 $V$，$[\pi u,v]$ 同样像在 $V$ 且在 $V$ 上为零，故迹零。

e) 对 $n\ge1$，$u^n$ 可取 $\mathfrak a$ 分量 $a_u^n$，与 $a_u$ 交换，故所求为零；$n=0$ 用 c)。若 $u$ 可逆，用正幂公式于 $u^{-1}$，以及 $d(u^{-1})=-u^{-2}du$，得 $n\ge2$ 时消没。若 $uV\subset V$，由 d)
$$
\operatorname{Res}(u^{-1}du)=\operatorname{Tr}(\pi-u\pi u^{-1}).
$$
差的像在 $V$。$u\pi u^{-1}$ 在 $V$ 上投影到 $uV$，故在 $V$ 上的差投影到其补，维数为 $\dim V/uV$（有限，因为 $u^{-1}V\prec V$）。商 $E/V$ 上差为零，习题 1(a) 给该维数就是迹。

f) 每个 Laurent 乘子只把 $V$ 推入某个 $X^{-r}V$，故在 $\mathfrak A$ 中，且组成交换子代数。对 $f_+\in K[[X]]$，$f_+,X$ 都保持 $V$，故 $\operatorname{Res}(f_+\,dX)=0$。余下只有有限负幂，e) 使除 $X^{-1}dX$ 外的项全为零，而该项给 $1=\dim V/XV$。所以恰取 $X^{-1}$ 系数。

代换公式也可直接在形式级数上检验，避免假定对任意形式级数可在代数 Kähler 微分中逐项微分。写 $g=Xh$，$h(0)$ 为单位。$g'/g=X^{-1}+h'/h$，故一次负幂贡献 $1$；非负幂不会贡献。对整数 $j\le-2$，在特征零 $g^jg'=(g^{j+1})'/(j+1)$，其 $X^{-1}$ 系数为零。该系数是 $g$ 的有限多个系数及首项系数的逆的整系数多项式；非特征零时可先以整数上的独立系数作证明，再特化，仍为零。线性合并得任意 $f$ 的公式。

---
