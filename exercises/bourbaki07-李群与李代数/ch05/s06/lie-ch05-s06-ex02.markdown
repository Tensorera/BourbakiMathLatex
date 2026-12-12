## 题面

**第 2 题**

在下面的习题中（Exerc. 3 除外），假设与记号均取自 §6。

假设 W 不可约。设 C 是相对于 W 的一个室，$(\mathrm{H}_{1},\ldots,\mathrm{H}_{l})$ 是它的墙，$e_{i}$ 是与 $H_{i}$ 正交的一个非零向量。假设 $e_{1},\ldots,e_{r}$（相应地，$e_{r+1},\ldots,e_{l}$）两两正交（cf.~no. 2）。对所有 $u\in Z$，定义 $H_{u}$ 与 $s_{u}$ 如下：$H_{u}=H_{k}$（若 $u\equiv k\pmod{l}$），且 $s_{u}=s_{H_{u}}$。

**a)** 证明 $\mathfrak{H}$ 的元素正是诸 $s_1 s_2 \ldots s_{u-1} H_u$，其中 $u = 1, 2, \ldots, lh/2$。

**b)** 设 $s' = s_1 \ldots s_r$，$s'' = s_{r+1} \ldots s_l$，于是 $c = s's''$ 是与有序室 C 相伴的 Coxeter 变换。设 $w_0$ 是 W 中把 C 变到 -C 的元素（cf.~§4, Exerc. 2）。证明：若 $h$ 为奇数，则

$$
w _ {0} = \underbrace {s ^ {\prime} s ^ {\prime \prime} s ^ {\prime} \ldots s ^ {\prime \prime} s ^ {\prime}} _ {h \text {terms}} = \underbrace {s ^ {\prime \prime} s ^ {\prime} s ^ {\prime \prime} \ldots s ^ {\prime} s ^ {\prime \prime}} _ {h \text {terms}} = s ^ {\prime \prime} c ^ {(h - 1) / 2} = c ^ {(h - 1) / 2} s ^ {\prime}.
$$

**c)** 置 $S = \{s_1, \ldots, s_l\}$。偶 (W,S) 是一个 Coxeter 系统。若 $w \in W$，用 $l_S(w)$ 表示 $w$ 关于 S 的长度（Chap. IV, §1, no. 1）。证明

$$
l _ {\mathrm{S}} (s ^ {\prime}) = r, l _ {\mathrm{S}} (s ^ {\prime \prime}) = l - r, l _ {\mathrm{S}} (c) = l.
$$

在 b) 的假设下，由此推出

$$
l _ {\mathrm{S}} (w _ {0}) \leqslant r + \frac {h - 1}{2} l \text { and } l _ {\mathrm{S}} (w _ {0}) \leqslant (l - r) + \frac {h - 1}{2} l.
$$

另一方面，证明 $l_{S}(w_0) = \mathrm{Card}(\mathfrak{H}) = hl / 2$（使用 Chap. IV, §1 的 Exerc. 22）。由此推出 $r = l / 2$，且 $(s_1, s_2, \ldots, s_{lh / 2})$ 是 $w_0$ 的一个约化分解。

$d)$ 证明：若 $h$ 为偶数，则 $(s_1,\ldots ,s_{lh / 2})$ 是 $w_{0} = c^{h / 2}$ 的一个约化分解。（方法同上。）

## 解答

秩 \(1\) 时 \(h=2,w_0=s_1\)，各有关结论直接成立。以下设秩至少 \(2\)。

b) 用本节 no. 2 的 Coxeter 平面 \(P\)。取角坐标，使 \(s''|P\) 的轴在 \(0\)，\(s'|P\) 的轴在 \(\theta=\pi/h\)，且 \(P\cap C\) 为角度 \((0,\theta)\) 的开扇形。于是 \(c|P\) 是转角 \(2\theta\)。若 \(h=2k+1\)，两个交错 \(h\) 项的词为 \(c^k s'\) 和 \(s''c^k\)。它们把角 \(\phi\in(0,\theta)\) 都送到 \(\pi+\theta-\phi\)（模 \(2\pi\)），即对侧扇形。故它们把 \(C\) 送到 \(-C\)，由室的简单传递性皆等于 \(w_0\)。

c) \(s',s'',c\) 的列词各自没有重复字母，故由删除性质都是约化词（同习题 1）。经 b) 的两种分解，得到所给两条上界。另一方面，\(C,-C\) 被每个反射墙分开，故 \(\ell_S(w_0)=|\mathfrak H|=hl/2\)，最后一步用本节定理 1。两上界迫使 \(l/2\le r\) 且 \(l/2\le l-r\)，即 \(r=l/2\)。于是 \(c^ks'\) 正是周期词的前 \(hl/2\) 项，且其字长已达到最短。

d) 若 \(h\) 偶，\(c^{h/2}\) 在 \(P\) 上是转角 \(\pi\)，也把 \(P\cap C\) 送到 \(-P\cap(-C)\) 的对侧扇形，即 \((-C)\cap P\)，故 \(c^{h/2}=w_0\)。将这一幂展开为周期词有 \(hl/2=\ell_S(w_0)\) 项，因而约化。

a) 由 c)、d)，周期词的这段前缀是 \(w_0\) 的约化分解。依次附加右边一个生成元所得室的廊，每一步跨过 \(s_1\cdots s_{u-1}H_u\)。最短廊恰逐一跨过分隔端室的反射墙，而端室 \(C,-C\) 被所有反射墙分隔。故所得墙正好穷尽 \(\mathfrak H\)。

---
