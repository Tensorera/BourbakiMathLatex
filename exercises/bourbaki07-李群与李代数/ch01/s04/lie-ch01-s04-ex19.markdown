## 题面

**第 19 题**

第 4 节的约定除非另有说明均有效。

**(a)** 令$\mathfrak{g}$为李代数。令$\mathfrak{S}$为$\mathfrak{g}$的导子李代数。$\mathfrak{g}^{[k]}$的特征理想（在$\mathfrak{g}$中）按如下归纳方式定义：$\mathfrak{g}^{[0]} = \mathfrak{g}$，且$\mathfrak{g}^{[k+1]}$是由$\mathfrak{g}$中的 Dx 生成的子空间（$\mathrm{D} \in \mathfrak{S}, x \in \mathfrak{g}^{[k]}$）。以下条件等价：(1)$\mathfrak{g}$的每个导子都是幂零的；(2)当$\mathfrak{g}^{[k]} = \{0\}$在$k$充分大时成立；(3)$\mathfrak{g}$的全纯代数是幂零的。若这些条件成立，则$\mathfrak{g}$称为特征幂零。这样的代数是幂零的。

**(b)** 验证下述乘法表定义了一个 8 维李代数：

$$
\begin{array}{r} \left[ x _ {1}, x _ {2} \right] = x _ {3}, \quad \left[ x _ {1}, x _ {3} \right] = x _ {4}, \quad \left[ x _ {1}, x _ {4} \right] = x _ {5}, \quad \left[ x _ {1}, x _ {5} \right] = x _ {6} \\ \left[ x _ {1}, x _ {6} \right] = x _ {8}, \quad \left[ x _ {1}, x _ {7} \right] = x _ {6}, \quad \left[ x _ {2}, x _ {3} \right] = x _ {5}, \quad \left[ x _ {2}, x _ {4} \right] = x _ {6} \\ \left[ x _ {2}, x _ {5} \right] = x _ {7}, \quad \left[ x _ {2}, x _ {6} \right] = 2 x _ {8}, \quad \left[ x _ {3}, x _ {4} \right] = - x _ {7} + x _ {8}, \quad \left[ x _ {3}, x _ {5} \right] = - x _ {8} \end{array}
$$

且$[x_i, x_j] = 0$在$i + j > 8$时成立；证明

$$
\begin{array}{c c} \mathcal {C} ^ {2} \mathfrak {g} = \sum_ {i = 3} ^ {8} \mathrm{K} x _ {i}, & \mathcal {C} ^ {3} \mathfrak {g} = \sum_ {i = 4} ^ {8} \mathrm{K} x _ {i}, \\ & \mathcal {C} ^ {6} \mathfrak {g} = \mathrm{K} x _ {8}, \quad \mathcal {C} ^ {7} \mathfrak {g} = \{0 \}, \end{array} \quad \begin{array}{c c} \mathcal {C} ^ {4} \mathfrak {g} = \sum_ {i = 5} ^ {8} \mathrm{K} x _ {i}, & \mathcal {C} ^ {5} \mathfrak {g} = \sum_ {i = 6} ^ {8} \mathrm{K} x _ {i}, \\ & [ \mathcal {C} ^ {2} \mathfrak {g}, \mathcal {C} ^ {2} \mathfrak {g} ] = \mathrm{K} x _ {7} + \mathrm{K} x _ {8}, \end{array}
$$

并且$\mathcal{C}^2\mathfrak{g}$到$\mathcal{C}^4\mathfrak{g}$的输运子空间是$\sum_{i=2}^{\infty}\mathrm{Kx}_i$。推出每个$\mathfrak{g}$的导子$\mathrm{D}x_i = \sum_{j=1}^{8}u_{ij}x_j$均由公式定义。再证明：当 K 的特征不为 2 时，$u_{ii} = 0$对所有$i$均成立，从而$\mathfrak{g}$是特征幂零的。

**(c)** 若 K 的特征为$\neq2$，证明 (b) 中的李代数 g 不是任何李代数的导代数。（若 g = Dh，先证明 h 是幂零的。注意$\dim g/Dg = 2$；结合习题 7 (c) 得到矛盾。）

## 解答

**(a)** $\mathfrak g^{[k]}$ 依定义对所有导子稳定，迭代时可用 $E(Dv)=[E,D]v+D(Ev)$ 归纳验证，故这些空间是特征理想。若每个导子在 $\mathfrak g$ 上幂零，由 Engel 定理，所有导子关于同一完整旗严格三角，故任何足够长的导子复合为零，给出 $(1)\Rightarrow(2)$；逆命题由 $D^k(\mathfrak g)\subseteq\mathfrak g^{[k]}$ 得到。若全纯代数幂零，任意导子作为其中元素在理想 $\mathfrak g$ 上的伴随作用幂零，故 $(3)\Rightarrow(1)$。

反过来，若（1）成立，对全纯代数中的元素 $x+D$，其伴随在 $\mathfrak g$ 上是 $\operatorname{ad}x+D$，它是导子，故幂零。在商 $\operatorname{Der}\mathfrak g$ 上，作用是 $[D,-]$，由于 $D$ 是幂零算子、其左乘与右乘可交换并且幂零，此交换子算子也幂零。因此整个伴随作用幂零，由 Engel 定理得（3）。$\mathfrak g$ 本身作为其子代数幂零。

**(b)** 扫描原文中 $[x_1,x_7]=x_8$。题面所写的 $x_6$ 会使三元组 $x_1,x_2,x_5$ 的 Jacobi 和含 $x_6$ 分量，故必须改用原文值。改正后，在两两不同的基向量中，只有指标组 $(1,2,3),(1,2,4),(1,2,5),(1,3,4)$ 可能给出有非零项的 Jacobi 和。按循环形式 $[x_i,[x_j,x_k]]+\cdots$ 分别为 $x_6-x_6$、$x_8-x_7+(x_7-x_8)$、$x_8-2x_8+x_8$、$-x_8+x_8$，全为零。

从表中逐个取括号，得各阶 $2,3,4,5,6,7$ 的下中心项分别为 $\langle x_3,\ldots,x_8\rangle,\langle x_4,\ldots,x_8\rangle,\langle x_5,\ldots,x_8\rangle,\langle x_6,x_7,x_8\rangle,Kx_8,0$，并有 $[\mathcal C^2,\mathcal C^2]=\langle x_7,x_8\rangle$，后者由 $-x_7+x_8,-x_8$ 张成。若元素的 $x_1$ 系数非零，其与 $x_3$ 的括号有非零 $x_4$ 系数，故不在传送子中；其余基向量与 $\mathcal C^2$ 的括号均在 $\mathcal C^4$，所以传送子为 $\langle x_2,\ldots,x_8\rangle$。下中心项、传送子及其余所列括号空间都是特征理想，给出完整旗，故 $Dx_i=\sum_{j\ge i}u_{ij}x_j$。

令 $d_i=u_{ii}$。比较非零表项的首坐标，在依次使用 $[x_1,x_2]$、$[x_1,x_3]$、$[x_1,x_4]$、$[x_1,x_5]$、$[x_2,x_3]$、$[x_2,x_5]$ 时得到
$$
d_3=d_1+d_2,\quad d_4=d_1+d_3,\quad d_5=d_1+d_4=d_2+d_3,\quad
d_6=d_1+d_5,\quad d_7=d_2+d_5.
$$
故 $d_i=i d_1$ 对 $2\le i\le7$ 成立。再比较 $(x_1,x_2)$ 的 $x_4$ 项、$(x_1,x_3)$ 的 $x_5$ 项、$(x_1,x_4)$ 与 $(x_2,x_3)$ 的 $x_6$ 项，得到 $u_{34}=u_{23},\ u_{45}=u_{12}+u_{34},\ u_{56}=u_{12}+u_{45}=u_{34}$。因此 $2u_{12}=0$；又 $(x_1,x_5)$ 的 $x_7$ 项给 $u_{67}=u_{12}$。在特征非二时这两项为零，于是由 $(x_1,x_6)$、$(x_1,x_7)$ 得
$$
d_8=d_1+d_6+2u_{12}+u_{67}=7d_1,\qquad d_8=d_1+d_7=8d_1.
$$
故所有 $d_i=0$，所有导子严格三角，从而幂零。

**(c)** 若 $\mathfrak g=\mathcal D\mathfrak h$，对任意 $z\in\mathfrak h$，其伴随限制于 $\mathfrak g$ 是导子，故幂零；在 $\mathfrak h/\mathfrak g$ 上为零。因此 $\operatorname{ad}_{\mathfrak h}z$ 幂零，Engel 定理给出 $\mathfrak h$ 幂零。由于 $\mathcal D\mathfrak h=\mathfrak g$ 不交换，由第 7 题（c）取 $i=1$ 得 $\dim(\mathfrak g/\mathcal D\mathfrak g)\ge3$，但表给出该维数为 $2$，矛盾。

---
