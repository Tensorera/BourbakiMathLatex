## 题面

除另有说明外，在本节的各习题中，E 表示一个复希尔伯特空间。

设 E 是复希尔伯特空间，a 是 E 的正自同态。我们记 $\|x\|_{a} = \langle x | a(x) \rangle$ ；它是 E 上的半范数。我们同样用 $\|u\|_{a}$ 表示 E 赋有该半范数时其自同态 u 的半范数。

我们称函数 $f \colon \mathbf{R}_+^* \to \mathbf{R}_+^*$ 为插值函数，如果对每个复希尔伯特空间 E、E 的每个正自同态 $a$ 以及每个 $u \in \mathcal{L}(\mathrm{E})$ ，条件 $\| u \| \leqslant 1$ 与 $\| u \|_a \leqslant 1$ 蕴含 $\| f(u) \|_a \leqslant 1$ 。

**a)** 函数 $f \colon \mathbf{R}_+^* \to \mathbf{R}_+^*$ 是插值函数，当且仅当对每个复希尔伯特空间 E、E 的每个正自同态 $a$ 以及每个 $u \in \mathcal{L}(\mathrm{E})$ ，条件 $u^*u \leqslant 1_{\mathrm{E}}$ 与 $u^*au \leqslant a$ 蕴含 $u^*f(a)u \leqslant f(a)$ 。

**b)** $R_{+}^{*}$ 上的任何勒夫纳函数都是插值函数。（给定 E 以及 $u \in \mathcal{L}(E)$ （范数 $\leqslant 1$ ），令 $w = \sqrt{1_{E} - u^{*}u}$ ，$w' = \sqrt{1_{E}-uu^{*}}$ ；考虑 $F = E \oplus E$ ，并注意由 $v(x,y) = (u(x)+w'(y), -w(x)+u(y))$ 定义的 F 的自同态 v 是等距的；然后考虑 $a' \colon (x,y) \mapsto (a(x),0)$ ，并把上一个习题的 b) 应用于以 $E \oplus \{0\}$ 为像的正交投影算子。）

**c)** 每个插值函数都是 $\mathbf{R}_{+}^{*}$ 上的勒夫纳函数。（设 $0 \leqslant u \leqslant v$ 是复希尔伯特空间 E 的自同态且 $v$ 可逆；令 $\mathrm{F} = \mathrm{E} \oplus \mathrm{E}$ ，考虑 F 的自同态 $a = u \oplus v$ 以及自同态 $w$ ，它由矩阵 $\left( \begin{array}{cc}0 & 1_{\mathrm{E}}\\ v^{-1/2}u^{1/2} & 0 \end{array} \right)$ 表示；证明 $w^{*}w \leqslant 1_{\mathrm{F}}$ 且 $w^{*}aw \leqslant a$ 。）

**d)** 设 f 是插值函数。设 E 是复希尔伯特空间；我们记 $\mathcal{R}(u)=\frac{1}{2}(u+u^{*})$ 对所有 $u\in\mathcal{L}(\mathrm{E})$ 。对 $\mathcal{L}(\mathrm{E})$ 中的 u 与 v，证明：$e^{-tv^{*}}\circ u\circ e^{-tv}\leqslant u$ 对所有 $t\in R_{+}$ 成立当且仅当 $\mathcal{R}(u\circ v)\geqslant0$ 。（对给定的 $x\in E$，计算函数 $t\mapsto\langle e^{-tv}x|(ue^{-tv})x\rangle$ 的导数。）

由此推出：对 E 的所有自同态 $u$ 与 $v$ ，当条件

$$
u \geqslant 0, \quad \mathcal {R} (v) \geqslant 0, \quad \mathcal {R} (u v) \geqslant 0
$$

得到满足时，我们有 $\mathcal{R}(f(u)v) \geqslant 0$ 。

## 解答

a) 半范数应为 $\|x\|_a=\langle x,ax\rangle^{1/2}$，定义的结论应为 $\|u\|_{f(a)}\le1$。对任意 $x$ 取两个范数的平方，分别得到 $u^*u\le1$、$u^*au\le a$ 和 $u^*f(a)u\le f(a)$，正是等价性。

b) 这里按定义取值为正的 Löwner 函数，它在 $0+$ 有有限非负极限。习题 25 b) 令 $\varepsilon\downarrow0$，给等距压缩 Jensen 不等式 $V^*f(b)V\le f(V^*bV)$，其中 $Vx=(ux,(1-u^*u)^{1/2}x)$。取 $b=a\oplus \delta1$，把左边第二项 $f(\delta)(1-u^*u)$ 去掉，再令 $\delta\downarrow0$，得 $u^*f(a)u\le f(u^*au)\le f(a)$。连续延拓至零时函数演算的范数连续性使极限成立；对严格正的谱原本即有定义。

c) 对 $0<u\le v$、$v$ 可逆，题给 $w$ 的 $w^*w$ 对角块是 $u^{1/2}v^{-1}u^{1/2}$ 与 $1$，故 $w^*w\le1$。直接计算 $w^*(u\oplus v)w=u\oplus u\le u\oplus v$。用 a) 再比较第二对角块，即得 $f(u)\le f(v)$。这已覆盖在定义区间内的正谱。

d) 在 $u$ 自伴时，$t$ 导数为
$$
-2\langle e^{-tv}x,\mathcal R(uv)e^{-tv}x\rangle .
$$
故右侧的正性推出所有 $t$ 的收缩不等式；反向对 $t=0$ 取右导数。对 $u=1$ 与给定的正 $u$ 分别应用，题中三条件使 $e^{-tv}$ 对两种半范数皆为收缩。插值性质再给它对 $f(u)$ 的收缩性，而在 $t=0$ 求导即得 $\mathcal R(f(u)v)\ge0$。

---
