## 题面

¶ a) 环 A 上的两个半绝对值 $w_1, w_2$ 称为等价的，如果伪度量 $w_1(x - y), w_2(x - y)$ 是等价的。证明：若 $w$ 是 A 上的一个半绝对值，则 $aw$ 与 $w^{1/a}$ 是等价于 $w$ 的半绝对值（对每个实数 $a \geqslant 1$ ）。

b) 若 $w_{i}$ （ $1 \leqslant i \leqslant n$ ）是环 A 上的半绝对值，则函数 $w = \sum_{i} w_{i}$ 与 $w' = \sup_{i} w_{i}$ 是 A 上两个等价的半绝对值。若

$$
\mathfrak {a} _ {i} = \overline {{{w}}} _ {i} ^ {1} (\mathrm{0}) \quad \text { and } \quad \mathfrak {a} = \overline {{{w}}} ^ {1} (\mathrm{0}),
$$

则有 $\mathfrak{a} = \bigcap_{i} \mathfrak{a}_{i}$ 。若 $A_i$ 表示商环 $A/a_i$ （赋以与 $w_i$ 相伴的豪斯多夫半绝对值）的完备化，证明 $A/a_i$ （赋以与 $w$ 相伴的豪斯多夫半绝对值）同构于乘积环 $\prod_{i} A_i$ 的一个子环；证明（假设 $A$ 有单位元 $1$ ）这个环在 $\prod_{i} A_i$ 中稠密，当且仅当诸 $w_i$ 满足下列条件：对每个 $\varepsilon > 0$ 及每个指标 $i$ ，存在一个元素 $x_i \in A$ ，使得 $w_i(1 - x_i) \leqslant \varepsilon$ ，且 $w_k(x_i) \leqslant \varepsilon$ 对每个指标 $k \neq i$ 成立。

## 解答

**a)** 对 $a\ge1$，次乘性给出 $aw(xy)\le a w(x)w(y)\le (aw(x))(aw(y))$。而 $r=1/a\in]0,1]$ 时 $(s+t)^r\le s^r+t^r$，故 $w^r$ 次可加；次乘性由取幂保留。两种变换都在零点连续且严格递增，能以任意小正阈值控制原值与变换值，故伪度量一致结构相同。

**b)** 有限和与最大值均保持次可加、次乘性。例如 $\sum_i w_i(x)w_i(y)\le(\sum_iw_i(x))(\sum_iw_i(y))$，最大值也满足对应不等式。又 $w'\le w\le nw'$，所以等价，且 $\ker w=\bigcap_i\ker w_i$。题面中赋以 $w$ 的伴随半绝对值的商应为 $A/\mathfrak a$。对角映射 $A\to\prod_i A_i$ 的核正是 $\mathfrak a$，其拉回的一致结构由 $\max_i w_i$ 给出。因此它把 $A/\mathfrak a$ 同构并一致嵌入到乘积的一个子环。

若像稠密，取对第 $i$ 个坐标为 $1$、其余为 $0$ 的点 $e_i$ 的任意小邻域，即得所述 $x_i$。反过来，条件保证每个 $e_i$ 属于对角像的闭包。此闭包是子环，故它包含每个 $e_i$ 乘对角像得到的轴上子环，再按闭性包含整个第 $i$ 轴，因为 $A/\mathfrak a_i$ 在 $A_i$ 中稠密。有限个坐标轴的和就是整个乘积，因此对角像稠密。即使某个商为零环，该坐标的轴和条件也照样成立。

---
