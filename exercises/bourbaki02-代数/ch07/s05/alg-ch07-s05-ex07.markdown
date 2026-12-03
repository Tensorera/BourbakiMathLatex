## 题面

本节中的所有域，除非另有明确说明，均为交换域。

设 $A$ 是一个 $m$ 行 $n$ 列、秩为 $r$ 的矩阵，定义在域 $K$ 上。若 $P$ 是一个 $m$ 阶方阵而 $Q$ 是一个 $n$ 阶方阵（均在 $K$ 上），使得 $PAQ = A$ ，证明存在一个矩阵 $P'$ 与 $P$ 相似，以及一个矩阵 $Q'$ 与 $Q$ 相似，使得

$$
P ^ {\prime} = \left( \begin{array}{c c} R & S \\ 0 & U \end{array} \right), \quad Q ^ {\prime} = \left( \begin{array}{c c} R ^ {- 1} & 0 \\ S ^ {\prime} & U ^ {\prime} \end{array} \right)
$$

其中R是一个r阶可逆方阵，U（相应地 $U'$ ) 是 m - r 阶（相应地，n - r 阶）方阵，而 S（相应地， $S'$ ）是一个具有 r 行和 m - r 列（相应地，n - r 行和 m 列）的矩阵。

## 解答

分别更换源和目标的基使 $A$ 成为 $J=\left(\begin{smallmatrix}I_r&0\\0&0\end{smallmatrix}\right)$，这对 $P,Q$ 分别施加相似变换。分块后 $P'JQ'=J$ 给出 $P_{11}'Q_{11}'=I_r,\ P_{21}'Q_{11}'=0,\ P_{11}'Q_{12}'=0$，故前两对角块互逆，且 $P_{21}'=Q_{12}'=0$。其余块任意。按块的尺寸，$S'$ 是 $(n-r)\times r$，题面所写 $m$ 列应为 $r$ 列。

---
