## 题面

设 K 是交换域，E、F 是两个中心包含

K 的域，M 是 E 上的左向量空间，N 是 F 上的左向量空间；设 $G = E \otimes_{K} F$ 。

(a) 设 $x \neq 0$ 是 $\mathbf{M}$ 的一个元素，$y \neq 0$ 是 $\mathbf{N}$ 的一个元素。证明 $x \otimes y$ 在 G-模 $\mathbf{M} \otimes_{\mathbb{K}} \mathbf{N}$ 中是自由的（利用习题 1(d) 以及 $\operatorname{End}_{\mathbf{E}}(\mathbf{M})$（相应地 $\operatorname{End}_{\mathbf{F}}(\mathbf{N})$）在 $\mathbf{M}$（相应地 $\mathbf{N}$）中异于 0 的元素所成集合上的传递性）.

(b) 证明 $\mathbf{M} \otimes_{\mathbb{K}} \mathbf{N}$ 是自由 G-模。（若 $(m_{\alpha})$ 是 $\mathbf{M}$ 在 $\mathbf{E}$ 上的一个基，$(n_{\beta})$ 是 $\mathbf{N}$ 在 $\mathbf{F}$ 上的一个基，则用与 (a) 类似的方法证明诸 G-模 $\mathrm{G}(m_{\alpha} \otimes n_{\beta})$ 之和是直和。）

## 解答

**(a)** 将非零的 $x,y$ 分别扩充为 $E$、$F$ 上的基。线性投影到 $Ex,Fy$ 后再分别识别为 $E,F$，给出到 $G$ 的 $G$-线性映射，且把 $x\otimes y$ 送到 $1$。因此若 $g(x\otimes y)=0$，应用此映射即得 $g=0$，故它是自由元素。

**(b)** 张量积对两边的直和均分配，所以
$$
M\otimes_K N
\simeq\bigoplus_{\alpha,\beta}(E m_\alpha\otimes_K F n_\beta).
$$
每一项为 $G$ 的一个自由秩一模，单位对应 $m_\alpha\otimes n_\beta$。这个同构保持 $G$ 的作用，故右侧各生成元组成所需的基。

---
