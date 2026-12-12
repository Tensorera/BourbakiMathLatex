## 题面

**第 18 题**

**(a)** 设 A 是一个环，F 与 G 是 A 的左理想的两个拓扑化集（习题 16）。用 F.G 表示 A 的满足如下条件的左理想 l 组成的集合：存在左理想 n ∈ G 使 n/l 是 F-可忽略的。证明 F.G 是拓扑化的；为使一个 A-模 M 是 F.G-可忽略的，充分必要条件是存在 M 的一个 F-可忽略子模 M' 使 M/M' 是 G-可忽略的。证明 A 的左理想的拓扑化集全体上的合成规律 (F,G) → F.G 是结合的。

称 $\mathcal{F}$ 是幂等的，如果 $\mathcal{F}.\mathcal{F} = \mathcal{F}$ 。

**(b)** 证明 $\mathcal{F}.\mathcal{G}$ 包含所有形如 $\mathfrak{m}.\mathfrak{n}$ 的理想，其中 $\mathfrak{m}\in\mathcal{F}$ ，$\mathfrak{n}\in\mathcal{G}$ 。

**(c)** 设 K 是一个交换域，B 是系数在 K 中、无穷多个未定元 $(\mathbf{X}_{i})$ ( $i \geqslant 0$ ) 上的多项式环。设 b 是 B 的由诸元素 $X_{i}X_{j}$ ( $i \neq j$ ) 生成的理想；设 A 是环 B/b，$\xi_{i}$ 是 $X_{i}$ 模 b 的类，m 是 A 的由诸 $\xi_{i}$ 生成的理想；取 F 为包含 m 的某个幂的那些理想组成的集合。证明 F 是拓扑化的且包含 F 中任意两个理想之积，但不是幂等的。

**(d)** 假设 A 是交换的，F 是 A 的理想的一个拓扑化集，使得每个理想 $m \in F$ 都包含一个有限生成理想 $n \in F$ 。证明若 F 中两个理想之积属于 F，则 F 是幂等的。

## 解答

**(a)** 写 $\mathcal T_{\mathcal F}$ 为 $\mathcal F$-可忽略模。条件 $\mathfrak l\in\mathcal F\mathcal G$ 中应取 $\mathfrak l\subseteq\mathfrak n$；它恰等价于循环模 $A/\mathfrak l$ 是一个 $\mathcal G$-可忽略模由 $\mathcal F$-可忽略模作核的扩张。令 $\mathcal T$ 为所有有这种扩张结构的模。$\mathcal T$ 对子模、商模和有限直和稳定：取子模时与扩张中间的 $\mathcal F$-可忽略子模相交，取商时取其像，取直和时取对应直和。于是循环模判准给出拓扑化集条件。上闭来自取商，有限交来自 $A/(\mathfrak l_1\cap\mathfrak l_2)$ 嵌入 $(A/\mathfrak l_1)\oplus(A/\mathfrak l_2)$，冒号理想条件来自 $A/(\mathfrak l:a)\simeq A(a+\mathfrak l)\subseteq A/\mathfrak l$。

若 $M\in\mathcal T$，每个循环子模都属于 $\mathcal T$，故 $M$ 是 $\mathcal F\mathcal G$-可忽略的。反之，任一循环子模 $Ax$ 有这种扩张，其 $\mathcal F$-可忽略部分可扩大为 $Ax\cap t_{\mathcal F}(M)$，所以 $x$ 模 $t_{\mathcal F}(M)$ 的循环子模是 $\mathcal G$-可忽略的。于是整个商 $M/t_{\mathcal F}(M)$ 为 $\mathcal G$-可忽略。三族的任一括号次序对应同一类有三步过滤的模，三个连续商依次为 $\mathcal F$、$\mathcal G$、第三族可忽略：在一次扩张中取下层过滤，或从上层商拉回过滤，均得到这种三步过滤。再对循环模使用判准，得结合性。

**(b)** 对 $\mathfrak m\in\mathcal F$、$\mathfrak n\in\mathcal G$，有 $\mathfrak m\mathfrak n\subseteq\mathfrak n$，且 $\mathfrak n/\mathfrak m\mathfrak n$ 中每个元素均被 $\mathfrak m$ 湮灭，故 $\mathfrak m\mathfrak n\in\mathcal F\mathcal G$。

**(c)** $\mathfrak m^r$ 的上闭族对有限交稳定，交换性使冒号条件成立，因为 $(\mathfrak l:a)$ 包含 $\mathfrak l$。两个此类理想的积包含相应两幂的积，故仍在 $\mathcal F$ 中。取 $\mathfrak l=(\xi_i^{\,i+2}:i\ge0)$。任一 $x\in\mathfrak m$ 仅涉及有限个指标，且不同指标的正次幂相乘为零，故有某个 $r$ 使 $\mathfrak m^r x\subseteq\mathfrak l$。所以 $\mathfrak m/\mathfrak l$ 为 $\mathcal F$-可忽略的，$\mathfrak l\in\mathcal F\mathcal F$。然而每个固定 $r$ 可取 $i+2>r$，则 $\xi_i^r\notin\mathfrak l$，故 $\mathfrak l\notin\mathcal F$。

**(d)** 若 $\mathfrak l\in\mathcal F\mathcal F$，取 $\mathfrak n\in\mathcal F$ 包含 $\mathfrak l$ 且使 $\mathfrak n/\mathfrak l$ 可忽略。再取有限生成的 $\mathfrak n_0\subseteq\mathfrak n$ 属于 $\mathcal F$。在 $\mathcal F$ 中将其各生成元模 $\mathfrak l$ 的零化子取交，得 $\mathfrak m$ 使 $\mathfrak m\mathfrak n_0\subseteq\mathfrak l$（交换性保证可作用于所有线性组合）。由乘积假设和上闭性，$\mathfrak l\in\mathcal F$。反之 $\mathfrak l\in\mathcal F$ 时可在定义中取 $\mathfrak n=\mathfrak l$。故幂等。

---
