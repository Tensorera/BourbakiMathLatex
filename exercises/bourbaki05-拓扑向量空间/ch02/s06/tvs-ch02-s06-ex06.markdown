## 题面

设 F、G 是处于分离对偶中的两个向量空间，A 是 F 中一个弱紧凸集。设 C 是 G 中一个以 0 为顶点且弱闭的凸锥。假设对一切 $y \in \mathbf{C}$ ，存在 $x \in \mathbf{A}$ 使 $\langle x, y \rangle \geqslant 0$ 。证明：存在 $x_0 \in \mathbf{A}$ ，使 $\langle x_0, y \rangle \geqslant 0$ 对一切 $y \in \mathbf{C}$ 成立（对 A 与 $\mathbf{C}^\circ$ 应用 II, 第 38 页, prop. 4）。

## 解答

若 $A\cap C^\circ=\varnothing$，弱紧凸集 $A$ 与弱闭凸锥 $C^\circ$ 可严格分离且有正间隙。可取 $y\in G$，使
$$
\sup_{x\in A}\langle x,y\rangle
<\inf_{z\in C^\circ}\langle z,y\rangle.
$$
右端有限，故齐次性和 $0\in C^\circ$ 给出它为零，且 $y\in(C^\circ)^\circ=C$（由于 $C$ 弱闭）。于是所有 $x\in A$ 在此 $y$ 上的配对严格为负，与假设矛盾。故有 $x_0\in A\cap C^\circ$，即所求。

---
