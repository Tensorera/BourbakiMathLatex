## 题面

设 G 是一个格序群，其正元素之集为 P。P 的两个元素 x 与 y 称为等价的，如果与其中一个互素的任何元素也与另一个互素；此关系下的等价类称为 P 的线程；设 $\bar{x}$ 表示包含 x 的线程。

a) 设 $\overline{a}$ 与 $\overline{b}$ 是线程；设 $x, x_1$ 是 $\overline{a}$ 的元素，$y, y_1$ 是 $\overline{b}$ 的元素；证明如果与 $x$ 互素的每个元素也与 $y$ 互素，则与 $x_1$ 互素的每个元素也与 $y_1$ 互素。按此方式在 $\overline{a}$ 与 $\overline{b}$ 之间定义一个关系，记作 $\overline{a} \geqslant \overline{b}$ ；证明这是线程之集 F 的一个序。

b) 证明 $\mathbf{F}$ 在此序下是一个格，并且

$$
\inf (\bar {a}, \bar {b}) = \overline {{\inf (a , b)}}, \quad \sup (\bar {a}, \bar {b}) = \overline {{\sup (a , b)}} = \overline {{a + b}}
$$

（利用 VI 第 15 页的推论 3）。证明 F 有一个最小元素，即线程 $\overline{0} = \{0\}$ 。

c) 称两个线程 $\overline{a}$ , $\overline{b}$ 互素，如果 $\inf (\overline{a},\overline{b}) = \overline{0}$ 。证明如果 $\overline{a}$ 与 $\overline{b}$ 是两个 $\neq \overline{0}$ 的线程，且若 $\overline{a} < \overline{b}$ , 则存在一个线程 $\overline{c}$ ，与 $\overline{a}$ 互素，使得 $\overline{c} < \overline{b}$ 。

d) 称一个线程 $\bar{m} \neq \bar{0}$ 不可约，如果它是 $\neq \bar{0}$ 的线程所成之集的极小元素。证明一个不可约线程是全序的（如果 $a$ 与 $b$ 是 $\bar{m}$ 的两个元素，考虑包含 $a - \inf(a, b)$ 与 $b - \inf(a, b)$ 的线程，并利用 $b$ ）。再证明 $\bar{m}, -\bar{m}$ 与 $\{0\}$ 的并集是一个全序子群 $\mathrm{H}(\bar{m})$ ，即 $\mathbf{G}$ 的一个子群。

e) 给定 G 的互不相同的不可约线程的族 $(\bar{m}_{\iota})$ ，证明由这些 $\bar{m}_{\iota}$ 的并集生成的子群 H 同构于这些群 $\mathrm{H}(\bar{m}_{\iota})$ 的直和（化归到有限族的情形，并用归纳法论证）。

f) 证明：在非零全序群的乘积（相应地，直和）中，不可约线程的元素恰是那些除一个坐标（为正的）外其余坐标全为零的元素。由此推出，一个序群至多以一种方式表示为非零全序群的乘积（相应地，直和）（换言之，因子是唯一确定的）。

## 解答

对 $a\in P$，记 $D(a)=\{t\in P:t\wedge a=0\}$。

**a)** 等价类恰由相等的 $D(a)$ 决定，因此关系 $\bar a\ge\bar b\Longleftrightarrow D(a)\subset D(b)$ 与代表元无关，且因集合包含关系而自反、传递、反对称。若 $a\le b$，则 $D(b)\subset D(a)$，故 $a\mapsto\bar a$ 保持顺序。

**b)** 由互素对和的保持，以及 $a,b\le a+b$，得 $D(a+b)=D(a)\cap D(b)$。而 $a,b\le a\vee b\le a+b$，故 $D(a\vee b)=D(a+b)$。依反包含序，这给出上确界。$\overline{a\wedge b}$ 是 $\bar a,\bar b$ 的一个下界。若 $\bar c$ 是另一个下界，$D(a),D(b)\subset D(c)$。取 $t\wedge a\wedge b=0$，令 $z=t\wedge c$。于是 $z\wedge a\in D(b)\subset D(c)$，而 $z\wedge a\le c$，故 $z\wedge a=0$。再用 $z\in D(a)\subset D(c)$ 与 $z\le c$，得 $z=0$。这证明 $D(a\wedge b)\subset D(c)$，即下确界公式。$D(0)=P$，而若 $D(a)=P$，把 $a$ 自身代入得 $a=0$，故 $\bar0=\{0\}$ 是最小元。

**c)** 由严格包含 $D(b)\subsetneq D(a)$，取 $t\in D(a)\setminus D(b)$，令 $c=t\wedge b$。则 $c>0$、$c\wedge a=0$、$\bar c\le\bar b$。若 $\bar c=\bar b$，因 $\bar a\le\bar b$ 且 $\bar a>0$，$\bar c$ 不可能与 $\bar a$ 互素。故 $\bar c<\bar b$。

**d)** 对 $a,b\in\bar m$，令 $u=a-(a\wedge b)$、$v=b-(a\wedge b)$。它们非负且互素，线程都不超过 $\bar m$。若两者都非零，不可约性使两个线程都等于 $\bar m$，这与互素矛盾。故 $a,b$ 可比较。正元相加仍在 $\bar m$，由上确界公式可见；两个可比较的 $\bar m$ 元素的非零正差不超过较大者，因极小性也在 $\bar m$ 中。所以 $\bar m\cup(-\bar m)\cup\{0\}$ 对差封闭，是子群，且其中每个元素可与零比较，故全序。

**e)** 两个不同的不可约线程的下确界为零，故取自不同线程的正元互素。对有限支撑的族 $h_i\in H(\bar m_i)$，令 $u=\sum_i h_i^+$、$v=\sum_i h_i^-$。不同指标间来自正、负部分的各项互素，同一指标中至少一项为零；由有限族的互素推论得 $u\wedge v=0$。若 $\sum_i h_i\ge0$，则 $u\ge v$，从而 $v=0$，每个 $h_i^-=0$。逆向推论显然。故求和同态既反映序又保持序；若和为零，对该族及其相反数应用上述结论得各项为零，故同态是单射。其像按定义是 $H$。

**f)** 对乘积或直和中的正元 $a$，$D(a)$ 恰由那些支撑与 $a$ 的支撑不交的正元组成。用只有一个坐标非零的元素测试可知，线程恰由支撑决定，并按支撑包含排序。最小非空支撑恰是单点，给出所述不可约线程。每个非零全序因子在给定分解下正是其对应的内在子群 $H(\bar m)$，故这些因子由序群本身确定，至多相差排列和相应的因子同构。

---
