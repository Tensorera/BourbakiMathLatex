## 题面

a) 试给出连续映射 $f: \mathbf{X} \to \mathbf{Y}$、$g: \mathbf{Y} \to \mathbf{Z}$ 的例子，使得 $g \circ f$ 是逆紧的，$f$ 不是满射，且 $g$ 不是逆紧的。

b) 试给出两个逆紧映射 $f: \mathbf{X} \to \mathbf{Y}$ 与 $g: \mathbf{X} \to \mathbf{Z}$（其中 $\mathbf{X}, \mathbf{Y}, \mathbf{Z}$ 是拟紧的）的例子，使得 $x \to (f(x), g(x))$ 不是 $\mathbf{X}$ 到 $\mathbf{Y} \times \mathbf{Z}$ 中的逆紧映射。

## 解答

正文明示逆紧等价于连续、闭且各纤维拟紧。

**(a)** 取 $X$、$Z$ 均为单点，$Y=\mathbb R$，$f$ 选定 $0$，$g$ 为到单点的常值映射。$gf$ 为同胚，$f$ 非满射，且 $g$ 的唯一纤维 $\mathbb R$ 并不拟紧。

**(b)** 取 $X=Y=Z$ 为二点不分离空间，令 $f=g=\mathrm{id}$. 两者均逆紧，三空间拟紧；结合映射是对角嵌入，其像在不分离的四点积中非闭，故不逆紧。

---
