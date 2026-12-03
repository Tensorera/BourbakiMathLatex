## 题面

设 E、F 是两个 Hausdorff 拓扑向量空间，X（相应地 Y）是 E（相应地 F）中的紧凸集。设 f 是定义在 $X \times Y$ 中的实值函数，具有下列性质：

**(i)** 对所有 $x \in \mathbf{X}$，映射 $y \mapsto f(x, y)$ 在 $\mathbf{Y}$ 中下半连续，且对所有 $c \in \mathbf{R}$，由 $y \in \mathbf{Y}$（满足 $f(x, y) \leqslant c$ 的）所成之集是凸的。

**(ii)** 对所有 $y \in \mathbf{Y}$，映射 $x \mapsto f(x, y)$ 在 $\mathbf{X}$ 中上半连续，且对所有 $c \in \mathbf{R}$，由 $x \in \mathbf{X}$（满足 $f(x, y) \geqslant c$ 的）所成之集是凸的。

证明：在这些条件下，我们有

$$
\sup _ {x \in X} (\inf _ {y \in Y} f (x, y)) = \inf _ {y \in Y} (\sup _ {x \in X} f (x, y)).
$$

（用反证法论证，假设存在一个数 $c$，使得

$$
\sup _ {x \in \mathbf {X}} (\inf _ {y \in \mathbf {Y}} f (x, y)) <   c <   \inf _ {y \in \mathbf {Y}} (\sup _ {x \in \mathbf {X}} f (x, y)).
$$

对所有 $x \in X$（相应地所有 $y \in Y$），设 $A_{x}$ 是由 $y \in Y$（满足 $f(x, y) > c$ 的）所成之集（相应地设 $B_{y}$ 是由 $x \in X$（满足 $f(x, y) < c$ 的）所成之集），它在 Y 中（相应地在 X 中）是开的；当 x 在 X 中变化（相应地 y 在 Y 中变化）时，诸 $A_{x}$（相应地诸 $B_{y}$）构成 Y（相应地 X）的一个覆盖。证明：存在两个有限集 $X_{0} \subset X$、$Y_{0} \subset Y$，使：$1^{\circ}$ 对属于凸包 $B_{0}$（$Y_{0}$ 的）的每个 y，存在 $x \in X_{0}$，使 $f(x, y) > c$，且 $X_{0}$ 对该性质是最小的；$2^{\circ}$ 对属于凸包 $A_{0}$（$X_{0}$ 的）的每个 x，存在 $y \in Y_{0}$，使 $f(x, y) < c$，且 $Y_{0}$ 对该性质是最小的。然后，对所有 $y \in Y_{0}$，设 $C_{y}$ 是由 $x \in A_{0}$（满足 $f(x, y) \geqslant c$ 的）所成之集；利用 II, 第 79 页, 习题 21, a) 证明：诸 $C_{y}$（$y \in Y_{0}$ 的）之交非空。在 $B_{0}$ 中同样进行，并得出矛盾。）

## 解答

---
