## 题面

设 X、Y 是两个度量空间，$(f_{n})$ 是 X 到 Y 中的 $\alpha$ 类波莱尔映射的一个序列（第 IX 章，§ 6，习题 16）。

a) 假设序列 $(f_{n})$ 逐点收敛于映射 f: X → Y。证明 f 是 $\alpha + 1$ 类的。[若 U 是 Y 的开子集，注意 $\overline{f}^{1}(U) = \bigcup_{n \geqslant 1} \left( \bigcap_{k \geqslant 0} \overline{f}_{n+k}^{1}(U) \right)$ ，并利用第 IX 章，§ 6，习题 4。]

b) 假设序列 $(f_n)$ 一致收敛于 $f$ 。证明 $f$ 是 $\alpha$ 类的。[设 $\mathbf{F}$ 是 $\mathbf{Y}$ 的一个闭子集，且对每个整数 $n > 0$ ，设 $\mathbf{V}_n$ 是 $\mathbf{Y}$ 中与 $\mathbf{F}$ 的距离 $\leqslant 1/n$ 的点所成之集。证明存在整数的一个递增序列 $n \to m(n)$ 使得 $\overline{f}^1(\mathbf{F}) = \bigcap_{n} \overline{f}_{m(n)}^1(\mathbf{V}_n)$ 。]

c) 假设 Y 是可数型的。证明若 $f: X \to Y$ 是 $\alpha > 0$ 类的波莱尔函数，则存在波莱尔函数的一个序列 $g_{n}: X \to Y$ ，它们是 $<\alpha$ 类的，使得 $(g_{n})$ 逐点收敛于 f。[证明可取 $g_{n}$ 为只取有限多个值的函数；利用第 IX 章，§ 6 的习题 4 h) 与 16 c)。]

## 解答

把第 IX 章 §6 第 4、16 题中令闭集原像落入的类记为 \(\mathcal M_\alpha\)（乘法类），令开集原像落入的类记为 \(\mathcal A_\alpha\)（加法类），并记 \(\Delta_\alpha=\mathcal A_\alpha\cap\mathcal M_\alpha\)。补集交换两类，\(\mathcal M_\alpha\) 对可数交封闭，\(\mathcal A_\alpha\) 对可数并封闭。若 \(\alpha>0\)，\(\mathcal A_\alpha\) 中每个集合是可数个较低乘法类集合的并，\(\mathcal M_\alpha\) 中每个集合是可数个较低加法类集合的交。这些事实由该节第 4 题的定义和类的嵌套性得到。每个 \(\Delta_\alpha\) 对有限布尔运算封闭。

**(a)** 对开集 \(U\ne Y\)，令 \(F_m=\{y:d(y,Y\setminus U)\ge1/m\}\) 为闭集。则
\[
 f^{-1}(U)=\bigcup_{m\ge1}\bigcup_{N\ge1}
          \bigcap_{n\ge N} f_n^{-1}(F_m).
\]
若 \(f(x)\in U\)，其到补集的距离为正，故最终各 \(f_n(x)\) 落在某个 \(F_m\) 内。若右边条件成立，闭性使极限也在 \(F_m\)。各内层交属于 \(\mathcal M_\alpha\)，故原像在 \(\mathcal A_{\alpha+1}\)，得到所求。题面提示中的 \(U\) 必须改用如上离边界为正距离的闭集，直接使用 \(U\) 会把 \(0\) 误计入例子 \(f_n(x)=1/n,\ U=(0,\infty)\)。

**(b)** 对闭集 \(F\)，取严格递增的整数 \(m(n)\) 使 \(d(f_{m(n)}(x),f(x))<1/n\) 对所有 \(x\)。令 \(V_n=\{y:d(y,F)\le1/n\}\)，则
\[
 f^{-1}(F)=\bigcap_{n\ge1} f_{m(n)}^{-1}(V_n).
\]
若 \(f(x)\in F\)，各条件成立。若各条件成立，则 \(d(f(x),F)\le2/n\) 对所有 \(n\)，故 \(f(x)\in F\)。交集仍属 \(\mathcal M_\alpha\)，故保类。

**(c)** 题述在 \(\alpha=1\) 时一般失败。取 \(X=\mathbf R,\ Y=\{0,1\}\) 离散，及 \(f=\mathbf 1_{[0,\infty)}\)。两个纤维同时为 \(F_\sigma\) 及 \(G_\delta\)，所以 \(f\) 属类 \(1\)，但所有连续映射 \(\mathbf R\to Y\) 都恒定，恒定序列的逐点极限仍恒定。

对每个 \(\alpha>1\)，题设给出的有限值结论可证如下。令 \(\epsilon_k=2^{-k}\)。对每个 \(k\ge1\)，以可数个半径 \(\epsilon_k\) 的开球覆盖 \(Y\)，其原像属于 \(\mathcal A_\alpha\)。把这些原像分别写成较低乘法类的可数并，得到覆盖 \(X\) 的表 \((B_{ki})_{i\ge1}\)，每个 \(B_{ki}\) 配以原球的中心 \(a_{ki}\)。在 \(B_{ki}\) 上有 \(d(f(x),a_{ki})<\epsilon_k\)。

当 \(\alpha\) 为极限序数，直接令测试集合 \(B_{ki}^{(n)}=B_{ki}\)。任何有限个测试都属于某个公共的 \(\Delta_\rho\)，\(\rho<\alpha\)，因为可以对最高的涉及类升一级。当 \(\alpha=\beta+1\)，此处 \(\beta\ge1\)，每个 \(B_{ki}\in\mathcal M_\beta\)，可写为一列 \(\Delta_\beta\) 集的递减交：先写成较低加法类的可数交，再取有限初段交。令 \(B_{ki}^{(n)}\) 为这列的第 \(n\) 项。此时任何有限个测试同属 \(\Delta_\beta\)。

在第 \(n\) 步，对 \(1\le k\le n\)，若 \(x\) 属于前 \(n\) 个测试之一，暂取最小合格 \(i\le n\) 所对应的中心 \(a_{ki}\)。从 \(k=1\) 开始接受这些暂选中心，当某层无暂选中心或其暂选中心与此前一层已接受中心的距离超过 \(2\epsilon_{k-1}\) 时停止。输出最后接受的中心，若没有则输出固定的 \(y_0\in Y\)。这定义一个有限值 \(g_n\)。其每个纤维由有限个测试作有限布尔运算形成，所以 \(g_n\) 的类严格小于 \(\alpha\)。

固定 \(x,k\)。令 \(i\) 为第一个真正满足 \(x\in B_{ki}\) 的指标。所有较小指标的假阳性最终消失，因此第 \(k\) 层的暂选中心最终就是 \(a_{ki}\)，距 \(f(x)\) 小于 \(\epsilon_k\)。固定任意 \(K\)，当 \(n\) 充分大时，前 \(K\) 层都暂选真实中心，相邻距离小于 \(\epsilon_{k-1}+\epsilon_k<2\epsilon_{k-1}\)，所以全部被接受。此后接受的所有变化之和至多 \(2\sum_{k\ge K}\epsilon_k\)。于是最终
\[
 d(g_n(x),f(x))\le \epsilon_K+2\sum_{k\ge K}\epsilon_k.
\]
令 \(K\to\infty\) 得逐点收敛。若 \(Y\) 为空，存在 \(f\) 已迫使 \(X\) 为空，结论平凡。

---
