## 题面

记号与假设同上一习题。所谓 $(\mathbf{E},\mathfrak{T})$ 上的抽象测度，是指每个映射 $m$（从 $\mathfrak{T}$ 到 $\overline{\mathbf{R}}_+$ 中，且具有下列性质）：对每个序列 $(\mathrm{A}_n)_{n\in \mathbf{N}}$（由属于 $\mathfrak{T}$ 的集合组成，且两两不相交），有 $m\big(\bigcup_{n\in \mathbf{N}}\mathrm{A}_n\big) =$

$\sum_{n\in \mathbf{N}}m(\mathrm{A}_n)$。所谓 $(\operatorname {E},\mathfrak{T})$ 上的积分，是指 $\mathcal{M}$ 到 $\overline{\mathbf{R}}_+$ 中且满足下列条件的每个映射 J：

下列条件：$\alpha)$ $J(\lambda \cdot f) = \lambda \cdot J(f)$ 对 $\lambda \in \overline{\mathbf{R}}_{+}$ 与 $f \in \mathcal{M}$ 成立（按通常的约定 $0 \cdot (+\infty) = 0$）；$\beta)$ $J\big(\sum_{n \in \mathbf{N}} f_n\big) = \sum_{n \in \mathbf{N}} J(f_n)$ 对每个序列 $(f_n)_{n \in \mathbf{N}}$（由 $\mathcal{M}$ 的元素组成）成立。

**a)** 设 $J$ 是 $(\mathbf{E},\mathfrak{T})$ 上的一个积分；对每个子集 $A \in \mathfrak{T}$，置 $m_{J}(A) = J(\varphi_A)$；证明 $m_J$ 是一个抽象测度，且映射 $J \mapsto m_J$ 是 $(\mathbf{E},\mathfrak{T})$ 上积分所成的集合到 $(\mathbf{E},\mathfrak{T})$ 上抽象测度所成的集合上的一个双射（若 $m$ 是抽象测度，先定义 $J(f)$（按线性，对有限正 $\mathfrak{T}$ -阶梯函数），并利用 Exer. 3 e)）。若 $m$ 是抽象测度，我们将用 $m^*$ 表示对应的积分。

**b)** 设 $m$ 是 (E, T) 上的一个抽象测度。对 E 上的每个正函数 $f$（无论有限与否），置 $m^{*}(f) = \inf_{g \in \mathcal{M}, g \geqslant f} m^{*}(g)$。证明 $m^{*}$ 是 E 上的一个负担（模仿 Ch. IV, §1, No. 3 的 Th. 3 的证明）。对 E 的每个子集 A，置 $m^{*}(A) = m^{*}(\varphi_{A})$。

## 解答

**a)** 测度按通常约定须有 $m(\varnothing)=0$。若只取题面显示的可数可加公式，恒为 $+\infty$ 的映射也是形式上的例外，却不可能来自积分，因为 $J(0)=0$；一旦某集合有有限值，该公式即迫使 $m(\varnothing)=0$。

积分的正齐次性给 $J(0)=0$。对不交的 $A_n$，特征函数之和即其并的特征函数，因此可数可加性给出 $m_J$ 为抽象测度。反之，对有限值正阶梯函数 $s=\sum_i a_i\mathbf1_{A_i}$（$A_i$ 互不交）定义 $I(s)=\sum_i a_i m(A_i)$。细化共同划分知与表示无关，且正齐次、可加、单调。在所有非负可测 $f$ 上令 $J(f)=\sup_{s\le f}I(s)$。若 $f_n\uparrow f$，对任意此类 $s$、$0<\eta<1$，在各个正值块 $A_i$ 中，$A_i\cap\{f_n\ge(1-\eta)a_i\}\uparrow A_i$。用这些块定义阶梯下界，得
$$
\sup_nJ(f_n)\ge (1-\eta) I(s).
$$
令 $\eta\downarrow0$、再取 $s$ 的上确界，得 $J$ 对递增列连续。对 $f,g$ 分别用阶梯下界递增逼近，再取极限得有限可加，由递增连续性得可数可加。正齐次对有限系数由定义成立，对系数 $+\infty$ 用递增的有限系数即可。该积分在阶梯函数上的值已确定。任一满足题述条件的积分对递增列连续，因为可将极限写为首项和各个非负增量之和（若已为无穷的点此后增量置零）。由阶梯逼近即得唯一性。

**b)** 将 $\mathcal M$ 作为 §1 习题 6 的 $\mathcal I_+$，且 $M$ 取 a) 所构造的积分。由习题 3 和 a)，它对非负缩放、和、有限最大最小及递增极限封闭，积分可加且对递增列连续。故该题的上界构造给出 $\inf_{g\in\mathcal M,\ g\ge f}J(g)$ 为负荷。若 $f$ 可测，此扩张与 $J(f)$ 相同，因为 $f$ 本身是允许的上界而 $J$ 单调。特征函数的值即相应外测度。

---
