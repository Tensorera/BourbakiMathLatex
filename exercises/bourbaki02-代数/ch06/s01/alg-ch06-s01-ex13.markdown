## 题面

a) 一个幺半群 $\mathbf{M}$ 称为下半格序的（或简称半格序的），如果它是一个序幺半群，如果 $\inf(x, y)$ 对所有 $x, y \in \mathbf{M}$ 存在，并且如果

$$
\inf (x + z, y + z) = \inf (x, y) + z
$$

对所有 $x, y, z \in \mathbf{M}$ 。证明恒等式：

$$
\inf (x, z) + \inf (y, z) = \inf (x + y, z + \inf (x, y, z))
$$

$$
\inf (x, y, z) + \inf (x + y, y + z, z + x) = \inf (x, y) + \inf (y, z) + \inf (z, x).
$$

由这些关系中的第一个，推导出 $x \leqslant z$ 与 $y \leqslant z$ 蕴含 $x + y \leqslant z + \inf(x, y)$ 。

证明命题 11 及其推论（VI，第 14-15 页）在半格序幺半群中成立。b) 设 M 为半格序幺半群，N 为子幺半群，使得 $\inf_{\mathbf{M}}(x,y) = \inf_{\mathbf{N}}(x,y)$ 对 $x,y\in \mathbf{N}$ 成立，且 N 的元素在 M 中可逆。证明由元素 $x - y$ （给定 $x,y\in \mathbf{N}$ ）组成的 M 的子群 G 是格序的。

## 解答

**a)** 平移保持下确界，所以可以逐个展开：
$$
(x\wedge z)+(y\wedge z)=(x+y)\wedge(x+z)\wedge(y+z)\wedge 2z
=(x+y)\wedge\bigl(z+(x\wedge y\wedge z)\bigr).
$$
第二条恒等式的两边都展开为同一组七项的下确界。这些项为 $x+y+z$，以及有序选择不同的两个 $u,v\in\{x,y,z\}$ 时的 $2u+v$。若 $x,y\le z$，第一式左边是 $x+y$，右边不超过 $z+(x\wedge y)$，得到题设不等式。

为推广命题 11，取 $x,y,z\ge0$。第一式表明 $(x\wedge y)+(x\wedge z)$ 为 $y+z$ 和 $x+(x\wedge y\wedge z)$ 的下确界。而 $x\wedge(y+z)$ 同时不超过这两项，所以
$$
x\wedge(y+z)\le (x\wedge y)+(x\wedge z).
$$
在两组中逐项迭代即得 $(\sum_i x_i)\wedge(\sum_j y_j)\le \sum_{i,j}(x_i\wedge y_j)$。称正元在下确界为零时互素。若 $x\wedge y=0$，上式和单调性给出 $x\wedge(y+z)=x\wedge z$，从而得到推论 1、2；如果还 $x\wedge z=0$，便得到推论 3。对两个有限族用命题不等式得到推论 4。

推论 5 中的正、负部分需要相应的差和取负有定义。若 $u\wedge v=0$，推论 4 给出 $nu\wedge nv=0$。应用于 $u=x^+$、$v=x^-$，在涉及的群运算及格运算有定义时，$nx=nu-nv$ 的正负部分分别为 $nu,nv$，并有 $|nx|=|n||x|$。这些结论所需的半格序幺半群形式即为倍数保持互素。

**b)** 对 $a=x-y,b=z-t$，各项取自 $N$，有
$$
a\wedge_M b=((x+t)\wedge_M(z+y))-(y+t).
$$
这是因为加上可逆元 $y+t$ 是序自同构。括号内的下确界属于 $N$，故该下确界属于 $G$。取负反转 $G$ 的序，因而任意两元素也有上确界，$G$ 是格序群。

---
