## 题面

把球面 $\mathbf{S}_5$ 看作 $\mathbf{C}^3$ 的子空间，考察 $\mathbf{S}_5$ 到 $\mathbf{R}^7$ 中的映射，它把每个点 $x = (x_1, x_2, x_3)$ （属于 $\mathbf{S}_5$ ， $x_1, x_2, x_3$ 为复数）映到点 $y = (y_i)_{1 \leqslant i \leqslant 7}$ （属于 $\mathbf{R}^7$ ），其中

$$
\begin{array}{c} y _ {1} = | x _ {1} | ^ {2} - | x _ {2} | ^ {2}, \quad y _ {2} = \mathcal {R} (x _ {1} \overline {{x}} _ {2}), \quad y _ {3} = \mathcal {I} (x _ {1} \overline {{x}} _ {2}), \quad y _ {4} = \mathcal {R} (x _ {1} \overline {{x}} _ {3}), \\ y _ {5} = \mathcal {I} (x _ {1} \overline {{x}} _ {3}), \quad y _ {6} = \mathcal {R} (x _ {2} \overline {{x}} _ {3}), \quad y _ {7} = \mathcal {I} (x _ {2} \overline {{x}} _ {3}). \end{array}
$$

这个函数在两点 $\pmb{x}, \pmb{x}'$ （属于 $\mathbf{S}_5$ ，满足 $\pmb{x}' = \zeta \pmb{x}$ ，其中 $|\zeta| = 1$ ）处取相同的值。证明：通过取商，它诱导出 $\mathbf{P}_2(\mathbf{C})$ 到 $\mathbf{R}^7$ 的一个子空间上的一个同胚。

## 解答

各式在 $x$ 同乘单位复数时不变，故下降为射影空间上的连续映射。记 $d_j=|x_j|^2$。数据给出 $d_1-d_2$ 和 $|x_1\overline{x_2}|^2=d_1d_2$，由
\[
d_1+d_2=\sqrt{(d_1-d_2)^2+4d_1d_2}
\]
得到两个数各自，再由 $d_3=1-d_1-d_2$ 得第三个。故题中七坐标确定了整个 Hermite 矩阵 $xx^*$，包括对角和非对角项。

若 $xx^*=x'x'^*$，两矩阵的像是同一复直线，故 $x'=\zeta x$，又二者皆单位向量，故 $|\zeta|=1$。诱导映射因此单射。$\mathbf P_2(\mathbf C)$ 是紧球面的商，从紧空间到 Hausdorff 的 $\mathbf R^7$ 的连续单射是到其像的同胚。

---
