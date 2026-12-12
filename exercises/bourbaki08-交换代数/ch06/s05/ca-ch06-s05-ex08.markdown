## 题面

**第 8 题** ¶

(a) 设 K 为域，v 为 K 上的高度 1 赋值，A 为其环。令 H 为 K 的紧子集（带拓扑 $T_{v}$），令 $a \neq 0$ 为 K 的一点。证明存在无常数项的多项式 $f \in K[X]$，使得 $f(a) = 1$，$f(H) \subset A$。（证明 f 可取为如下形式的多项式

$$
1 - (1 - a ^ {- 1} \mathrm{X}) (1 - c _ {1} ^ {- 1} \mathrm{X}) ^ {n (1)} \dots (1 - c _ {r} ^ {- 1} \mathrm{X}) ^ {n (r)}
$$

其中  是  中适当选取的满足 $c_{i}$$\mathbf{H}$ 的元素，而  是充分大的整数 $v(c_{i}) < v(a)$$n(i)$。 $>0$。

**(b)** 令 X 为全不连通紧空间；赋予从 X 到 K 的连续映射环 $\mathcal{C}(\mathbf{X};\mathbf{K})$ 以一致收敛拓扑。令 B 为 $\mathcal{C}(\mathbf{X};\mathbf{K})$ 的包含常数且能分离 X 中各点的子环；证明 B 在 $\mathcal{C}(\mathbf{X};\mathbf{K})$ 中稠密（使用 (a) 及一般拓扑，第 X 章 §4，习题 21 (b)）。

## 解答

**(a)** 记 $H_-=\{h\in H:v(h)<v(a)\}$。由于赋值球 $\{v\ge v(a)\}$ 开闭，$H_-$ 紧。用球 $B(c)=\{h:v(h-c)>v(c)\}$（$c\in H_-$）覆盖 $H_-$，取有限个互不相交的代表球 $B(c_i)$；这族球只要相交即相同。在 $H\cap B(c_i)$ 上有 $v(h)=v(c_i)$。函数 $h\mapsto 1-h/c_i$ 的紧像位于极大理想内，故其值有统一的严格正下界 $\epsilon_i$：用正半径的开赋值球覆盖紧像，再取有限子覆盖。

令 $G=(1-X/a)\prod_i(1-X/c_i)^{n_i}$。在 $H\setminus H_-$ 上各因子的值均非负。在 $H\cap B(c_i)$ 上，$v(1-h/a)=v(c_i)-v(a)$，除第 $i$ 个因子之外，只有 $v(c_j)>v(c_i)$ 的那些因子有负值，此时恰为 $v(c_i)-v(c_j)$。按 $v(c_i)$ 从大到小选择 $n_i$，使
\[
n_i\epsilon_i+v(c_i)-v(a)+\sum_{v(c_j)>v(c_i)}n_j\bigl(v(c_i)-v(c_j)\bigr)\ge0.
\]
秩一值群的阿基米德性质保证每一步可行。于是 $G(H)\subset A$，所求 $f=1-G$ 满足 $f(0)=0$、$f(a)=1$ 及 $f(H)\subset A$。$H_-$ 为空时取空积。

**(b)** 记 $|\cdot|$ 为相应的非阿基米德绝对值。设 $U$ 为开闭子集。对 $x\in U$、$y\notin U$，取分离两点的 $b\in B$，以 (a) 的多项式作用在 $b-b(y)$ 上，得到 $g_{xy}\in B$，满足 $g_{xy}(x)=1$、$g_{xy}(y)=0$ 且 $|g_{xy}|\le1$。给定 $0<\varepsilon<1$，固定 $x$，有限多个这样的 $y$ 的 $|g_{xy}|<\varepsilon$ 邻域覆盖 $X\setminus U$。取相应函数之乘积 $p_x$，则 $|p_x|\le1$，它在 $x$ 的某邻域满足 $|p_x-1|<\varepsilon$，并在 $X\setminus U$ 满足 $|p_x|<\varepsilon$。有限个 $x$ 的上述邻域覆盖 $U$。用这些 $x$ 构造 $1-\prod_x(1-p_x)$，它同 $1_U$ 的一致距离小于 $\varepsilon$，由超度量乘积估计即得。若 $U$ 或其补集为空直接取常值。

紧全不连通 Hausdorff 空间有开闭基。用有限开闭分割可将任意连续函数一致逼近为常数的开闭指标函数之有限线性组合。上一步逼近每个指标函数，且 $B$ 含常数，故 $B$ 稠密。

---
