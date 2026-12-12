## 题面

试证拓扑群 G 的下列条件等价：

α) G 上的左一致结构与右一致结构相同。

$\beta)$ 若 $\mathbf{V}$ 是 $e$ 在 $\mathbf{G}$ 中的任一邻域，则存在一个邻域 $\mathbf{W}$ （$e$ 的），使得 $x\mathbf{W}x^{-1} \subset \mathbf{V}$ 对一切 $x \in \mathbf{G}$ 成立。

$\gamma)$ 对称 $x \to x^{-1}$ 是 $\mathbf{G}_d$ 到 $\mathbf{G}_d$ 上（或 $\mathbf{G}_s$ 到 $\mathbf{G}_s$ 上）的一致连续映射。

$\delta)$ 映射 $(x,y)\to xy$ 是四个空间 $\mathbf{G}_d\times \mathbf{G}_d,\mathbf{G}_s\times \mathbf{G}_s,\mathbf{G}_d\times \mathbf{G}_s,\mathbf{G}_s\times \mathbf{G}_d$ 之一到两个空间 $\mathbf{G}_d,\mathbf{G}_s.$ 之一中的一致连续映射。

## 解答

用 $L_V$、$R_V$ 表示上一题的基本一致邻域。若左、右一致结构相同，对每个 $V$ 可取 $W$ 使 $L_W\subset R_V$；代入 $y=xw$ 即得 $xWx^{-1}\subset V$，证明 $\alpha)\Rightarrow\beta)$。反过来，这一包含及其把 $x$ 换成 $x^{-1}$ 的形式说明 $L_W\subset R_V$、$R_W\subset L_V$，得到 $\alpha)$。

取逆总把左、右一致结构互换，且是两者之间的一致同构。若二者相同，它自然在各自空间上一致连续。反过来，若取逆在同一侧一致连续，因它是对合便在该侧为一致同构，与其交换两侧的性质合起来，得到两侧相同。这证明与 $\gamma)$ 的等价。

若 $\beta)$ 成立，可把 $W$ 换成所有 $xWx^{-1}$ 的并，得到共轭不变且包含在 $V$ 的单位元邻域。因此可取对称共轭不变邻域 $B$ 使 $B^2\subset V$。若 $x^{-1}x',y^{-1}y'\in B$，则
$$
(xy)^{-1}x'y'=y^{-1}(x^{-1}x')y\,(y^{-1}y')\in B^2.
$$
所有左右一致结构相同，故乘法在题列的所有组合中都一致连续。若反过来只知其中一种组合一致连续，而某个输入坐标与输出使用不同的一侧，固定另一输入为 $e$ 就使两侧之间的身份映射一致连续；用取逆交换两侧后得到反向一致连续，所以两侧相同。剩下输入、输出都用左侧，或都用右侧。在前者取点对 $(e,y),(w,y)$，由一致连续得对所有 $y$ 及足够小的 $w$，$y^{-1}wy\in V$；在后者取 $(x,e),(x,w)$，得 $xwx^{-1}\in V$。两者都给出 $\beta)$。

---
