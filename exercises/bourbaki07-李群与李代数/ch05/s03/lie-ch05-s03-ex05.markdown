## 题面

**第 5 题** ¶

设 V 是一个有限维实向量空间，W 是 GL(V) 的一个由反射生成的有限子群，C 是 W 的一个室，S 是 C 的墙的集合。若 J ⊂ S，设 W\_J 是 W 中由 H ∈ J 的诸 s\_H 生成的子群，并设 $\varepsilon(J) = (-1)^{\operatorname{Card}(J)}$。证明

$$
\frac {1}{\operatorname{Card} (\mathrm{W})} = \sum_ {\mathrm{J} \subset \mathrm{S}} \frac {\varepsilon (\mathrm{J})}{\operatorname{Card} (\mathrm{W} _ {\mathrm{J}})}.\tag{(*)}
$$

（设 $(x|y)$ 是 V 上在 W 下不变的内积，$\Sigma$ 是 V 的单位球面，$\mu$ 是 $\Sigma$ 上在 W 下不变且总质量为 1 的正测度。若 $H \in S$，设 $D_{H}$ 是由 H 决定且包含 C 的开半空间。设 $E_{H} = D_{H} \cap \Sigma$。则

$$
(- \overline {{C}}) \cap \Sigma = \bigcap_ {H \in S} (\Sigma - E _ {H}),
$$

于是

$$
\begin{array}{l} \frac {1}{\operatorname{Card} (\mathrm{W})} = \mu (\overline {{C}} \cap \Sigma) = \int_ {\Sigma} \prod_ {\mathrm{H} \in \mathrm{S}} (1 - \varphi_ {\mathrm{E} _ {\mathrm{H}}}) d \mu \\ = \sum_ {\mathrm{J} \subset \mathrm{S}} \varepsilon (\mathrm{J}) \mu \left(\bigcap_ {\mathrm{H} \in \mathrm{J}} \mathrm{E} _ {\mathrm{H}}\right). \end{array}
$$

最后注意 $\bigcap_{H\in J}E_H$ 是 $\Sigma$ 与 $W_J$ 的一个室的交，故其测度等于 $1 / \mathrm{Card}(W_J)$，由此即得结论。）

借助 Chap. IV, §1 的 Exerc. 26 e) 重新得到公式 (*)（在所考虑的习题中证明的恒等式里取 t = 1）。

## 解答

取 \(W\)-不变内积和相应的归一化球面面积测度 \(\mu\)，于是反射超平面与球面的交为零测集，诸室由 \(W\) 简单传递地置换。故 \(\mu(C\cap\Sigma)=1/|W|\)，且 \(\mu(-C\cap\Sigma)=\mu(C\cap\Sigma)\)。若 \(J\subset S\)，取对应面的相对内部点，\(W_J\) 是其稳定子。此点附近只出现过该点的反射墙，其全体就是 \(W_J\) 的反射墙。故 \(C\) 的局部室只由 \(J\) 中墙的半空间给定，平移至该点并沿射线伸展，知 \(\bigcap_{H\in J}D_H\) 是 \(W_J\) 的一室。它与球面相交的测度为 \(1/|W_J|\)。在
\[
(-\overline C)\cap\Sigma=\bigcap_{H\in S}(\Sigma\setminus E_H)
\]
上用容斥，得到所求交错和。零维情形群平凡，等式直接成立。

另由 IV §1 习题 26 e)，\(t^{l(w_0)}=\sum_{J\subset S}(-1)^{|J|} W(t)/W_J(t)\)。令 \(t=1\)，以 \(W(1)=|W|\)、\(W_J(1)=|W_J|\)，再除以 \(|W|\)。

---
