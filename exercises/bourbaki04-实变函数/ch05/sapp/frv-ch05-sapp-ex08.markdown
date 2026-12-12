## 题面

a) 设 $(f_{n})$ 是属于 $\mathcal{H}(\mathfrak{F},\mathbf{R})$ 的递增连续函数序列，且对每个 n 有 $f_{n} \ll f_{n+1}$ 。证明存在一个连续、递增、属于 $\mathcal{H}(\mathfrak{F},\mathbf{R})$ 的函数 f，使对每个 n 有 $f \gg f_{n}$ （归结为 $f_{n} \leqslant f_{n+1}$ 的情形，并定义 f 使 $f_{n}(x) \leqslant f(x) \leqslant f_{n+1}(x)$ （对 $n \leqslant x \leqslant n+1$ ））。

b) 设 $(f_n)$ 是属于 $\mathcal{H}(\mathfrak{F},\mathbf{R})$ 的递增连续函数序列，且 $1\ll f_{n + 1}\ll f_n$ 对每个 $n$ 成立。证明存在一个函数 $f$ ，连续、递增、属于 $\mathcal{H}(\mathfrak{F},\mathbf{R})$ ，使 $1\ll f\ll f_n$ 对每个 $n$ 成立（归结为 $f_{n + 1}\leqslant f_n$ 的情形，并证明可以定义一个递增的实数序列 $(x_{n})$ 与一个连续递增函数 $f$ ，使 $f_{n + 1}(x)\leqslant f(x)\leqslant f_n(x)$ （对 $x_{n}\leqslant x\leqslant x_{n + 1}$ ））。

c) 设 $(f_n), (g_n)$ 是两个属于 $\mathcal{H}(\mathfrak{F}, \mathbf{R})$ 的连续递增函数序列，满足 $f_n \ll f_{n+1}$ 、 $g_m \gg g_{m+1}$ 且 $f_n \ll g_m$ （对所有 $m$ 与 $n$ ）；证明存在一个函数 $h$ ，连续、递增、属于 $\mathcal{H}(\mathfrak{F}, \mathbf{R})$ ，使 $f_n \ll h \ll g_m$ （对所有 $m$ 与 $n$ ）（类似的方法）。

特别地，证明存在一个连续递减函数 $f$ （属于 $\mathcal{H}(\mathfrak{F},\mathbf{R})$ ），使任何对数判别法都不能判定积分 $\int_{a}^{+\infty}f(t)dt$ 收敛或为无穷（“杜·布瓦–雷蒙定理”）。

## 解答

以下函数只需在一个共同的尾区间上定义。所用序关系取题意的渐近比较，遇到最终为零的函数可直接略去相应的零序列。

**a)** 若 $f_n$ 一致有界，可取 $f(x)=x$。否则有发散到 $+\infty$ 的 $f_n$；从首个这样的指标起，各项最终均正且发散。选 $x_n\uparrow\infty$，使在 $x\ge x_n$ 有 $f_n\le f_{n+1}\le f_{n+2}$，并使已有的每个比较最终成立（具体可要求 $f_{n+1}\ge n f_i$ 对 $i\le n$）。在 $[x_n,x_{n+1}]$ 取 $f_{n+1},f_{n+2}$ 的线性权重插值，权重从前者过渡到后者。所得函数连续非减，因为两个函数均非减且后者处处更大。由 $f\ge f_{n+1}$ 得所有要求。若所有 $f_n$ 各自有界而无共同界，$f(x)=x$ 对每个固定 $n$ 仍然适用。

**b)** 取 $x_n\uparrow\infty$，使在 $x\ge x_n$ 有 $f_{n+1}\le f_n$、$f_n\le f_i/n$（$i<n$），且 $f_n(x_n)\ge n$。再要求 $f_{n+1}(x_{n+1})\ge f_n(x_n)$。在 $[x_n,x_{n+1}]$ 令
$$
f(x)=\max(f_{n+1}(x),f_n(x_n)).
$$
两端分别取值 $f_n(x_n), f_{n+1}(x_{n+1})$，拼接连续非减。区间上 $f_{n+1}\le f\le f_n$，故 $f\to\infty$ 且 $f/f_i\to0$ 对每个 $i$ 成立。

**c)** 若各 $g_n\to+\infty$ 而各 $f_n$ 有有限极限，应用 b) 即可。否则在无界正函数的情形，选 $x_n$ 使在 $x\ge x_n$ 有
$$
L_n=f_{n+1}\le L_{n+1}\le U_{n+1}=g_{n+2}\le U_n=g_{n+1},
$$
并使 $f_i/L_n\le1/n$、$U_n/g_i\le1/n$ 对 $i\le n$ 成立。可在区间 $[x_n,x_{n+1}]$ 定义 $h$ 为 $L_n,U_n$ 与连接 $L_n(x_n),L_{n+1}(x_{n+1})$ 的非减仿射函数三者的中值。中值连续非减，两端为所列端值，且始终位于 $[L_n,U_n]$，从而给出结论。若有 $g_n$ 有限，则其后各 $g_n$ 及各 $f_i$ 都趋零；非零的这些递增函数最终为负。对其负倒数运用正函数情形，交换上、下两列，再取负倒数得 $h$。若有某 $g_n$ 最终为零，则各 $f_i$ 最终也为零，直接取 $h=0$。

最后令 $l_j$ 为迭对数，设 $u_n=1/(x l_1\cdots l_{n-1}l_n^2)$、$v_n=1/(x l_1\cdots l_n)$。则 $u_n\ll u_{n+1}\ll v_m$ 对各固定 $m,n$ 成立，且 $v_{n+1}\ll v_n$。对倒数应用 c)，再取倒数得连续递减正函数 $u_n\ll f\ll v_m$。任一固定 $n$，它大过该阶每个可积比较函数（取比 $n$ 大的 $u_k$），又小于每个发散比较函数（用 $v_n$）。因此任何有限阶对数判别都无法决定其积分。

---
