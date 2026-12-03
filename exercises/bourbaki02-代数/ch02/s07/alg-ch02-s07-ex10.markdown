## 题面

设 E 是域 K 上的向量空间。证明 E 的每个自同态 u 要么是自同构，要么可以写成 u = v - w，其中 v 和 w 是 E 的自同构。（注意，u 总可以换成 $s_{1} \circ u \circ s_{2}$ ，其中 $s_{1}$ 和 $s_{2}$ 是 E 的两个自同构。区分两种情形，视 $\dim(\text{Ker}(u)) \leqslant \dim(\text{Coker}(u))$ 还是 $\dim(\text{Ker}(u)) > \dim(\text{Coker}(u))$ 而定；当 $\text{rg}(u)$ 有限时，第一种情形总成立。当

$$
\dim (\operatorname{Ker} (u)) \leqslant \dim (\operatorname{Coker} (u)),
$$

它可以简化为以下情形： $\operatorname{Ker}(u) \cap \operatorname{Im}(u) = \{0\}$ ；若

$$
\dim (\operatorname{Ker} (u)) = \dim (\operatorname{Coker} (u)),
$$

还可以假设 $\operatorname{Im}(u) + \operatorname{Ker}(u) = \mathbf{E}$ ，然后应用习题 9 (c)。若 $\dim (\operatorname {Ker}(u)) < \dim (\operatorname {Coker}(u))$ ，则在 $\mathbf{E}$ 中存在 $\operatorname {Ker}(u)$ 的一个形如 $\mathbf{W} \oplus \operatorname{Im}(u)$ 的补子空间，满足 $\dim (\mathbf{W}) = \dim (\operatorname {Im}(u)) = \dim (\mathbf{E})$ ；应用开头的注记并取 $s_1(u(\operatorname {Im}(u))) = \operatorname{Im}(u)$ ，并利用习题 9 (a) 和 (c)。当 $\dim (\operatorname {Ker}(u)) > \dim (\operatorname {Coker}(u))$ 时，可化归于 $\operatorname{Ker}(u) \subset \operatorname{Im}(u)$ 的情形；这次取 $s_1(\operatorname{Ker}(u)) = u(\operatorname{Ker}(u))$ ，并利用前面诸情形及习题 9 的结果。）

## 解答

记 $r=\operatorname{rg}(u)$、$\kappa=\dim\ker u$、$\gamma=\dim\operatorname{coker}u$。取定义域的核及其补空间、值域的像及其补空间的基，便知在前后复合自同构的等价关系下，这三个基数完全决定 $u$。因为可以对核、补空间分别匹配基，再把补空间的像基及像的补基匹配。且如果一个等价代表为两个自同构之差，前后复合相应的自同构后仍如此。

下文设 $u$ 非自同构。若 $\kappa=\gamma$，它等价于在一个 $r$ 维空间上取恒等、在一个 $\kappa$ 维空间上取零的直和。零块可写作 $1-1$，恒等块由习题 9(c) 处理，除非 $r=1$ 且 $K=\mathbf F_2$。在这个例外里，因 $u$ 非自同构必有 $\kappa=\gamma\ge1$。取一维恒等块和一个一维零块组成的二维块，把它换成等价的秩一幂零映射 $N$（把第二基元送到第一基元，第一送到零）。它可写为 $(1+N)-1$，因为 $N^2=0$。其余零块照旧。

若 $\kappa<\gamma$，由 $r+\kappa=r+\gamma=\dim E$ 及无限基数加法知 $r=\dim E$ 是无限的，且 $r\ge\gamma$。若 $\gamma$ 无限，置 $d=\gamma$；若 $\gamma$ 有限，置 $d=\gamma-\kappa$。这样 $d>0$ 且 $d+\kappa=\gamma$。取 $d$ 个习题 9(a) 的双边移位差块的直和，得到核为零、余核维数为 $d$、秩为 $d\aleph_0\le r$ 的映射。若这一秩小于 $r$，再直和一个 $r$ 维的恒等块，仍保持余核且把秩补为 $r$。最后加入 $\kappa$ 维零块，得到核维数 $\kappa$、余核维数 $d+\kappa=\gamma$。每个直和块都是两个自同构之差，所以整个代表也是。

若 $\kappa>\gamma$，对称地 $r=\dim E$ 无限且 $r\ge\kappa$。用习题 9(b) 的满射移位差块取得核维数 $\kappa$、余核零（$\kappa$ 有限时取 $\kappa-\gamma$ 个）。按同样方法补秩为 $r$，再加 $\gamma$ 维零块。所得代表的三个基数为 $r,\kappa,\gamma$，且同样是两个自同构之差。

---
