## 题面

设 X 是 Hausdorff 一致空间，它有一个一致邻域 V，使 $\mathbf{V}(x)$ 对每个 $x \in X$ 都是准紧的。证明完备化 $\hat{X}$ 是局部紧的且满足习题 9 的条件。[若 W 是 X 的对称开一致邻域，使 $\hat{W} \subset V$，证明闭包 $\overline{W}$（W 在 $\hat{X} \times \hat{X}$ 中的）满足：$\overline{W}(x)$ 对每个 $x \in \hat{X}$ 是紧的]。

## 解答

取 $\widehat X$ 的一个闭对称邻近集 $W$，使 $W^3\cap X^2\subseteq V$；这可先延伸 $X$ 的邻近集再连续缩小得到。给定 $x\in\widehat X$，选 $a\in X\cap W(x)$，由稠密性可选。若 $y\in W(x)$，则任意充分靠近 $y$ 的 $z\in X$ 可取在 $W(y)$ 中，于是 $(a,z)\in W^3\cap X^2\subseteq V$。故 $y\in\overline{V(a)}^{\,\widehat X}$。由 $V(a)$ 预紧且 $\widehat X$ 完备 Hausdorff，此闭包紧。于是 $W(x)$ 是该紧集的闭子集，也紧。每个 $W(x)$ 都是 $x$ 的邻域，所以 $\widehat X$ 局部紧，并有同一个 $W$ 使所有邻近球相对紧，满足习题 9 的条件。

---
