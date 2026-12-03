## 题面

设 E 是一个带有合成律 $(x, y) \mapsto xy$ （不一定结合）的格，使得对所有 $a \in E$ ，映射 $x \mapsto ax$ 与 $x \mapsto xa$ 都是 E 的序自同构。设 $x_{a}$ （相应地 $_{a}x$ ）表示由 $(x_{a})a = x$ （相应地 $a(_{a}x) = x$ ）定义的 E 的元素，并假设对每个 $a \in E$ ，映射 $x \mapsto a_{x}$ 与 $x \mapsto_{x} a$ 是从 E 的序到相反序的同构。证明：对任意的 x, y, z，

$$
\left(z _ {\inf (x, y)}\right) \cdot x = \left(z _ {y}\right) \cdot \sup (x, y).
$$

## 解答

右除映射 $t\mapsto z_t$ 反转格序，故 $z_{x\wedge y}=z_x\vee z_y$。右乘 $x$ 保持上确界，得
$$
(z_{x\wedge y})x=z\vee(z_y)x.
$$
因为 $z=(z_y)y$，左乘 $z_y$ 同样保持上确界，右边便等于 $(z_y)(y\vee x)$。整个计算只用各个平移为序自同构。

---
