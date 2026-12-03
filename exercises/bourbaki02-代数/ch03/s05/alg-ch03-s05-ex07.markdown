## 题面

设 E 是域 K 上维数为 n 的向量空间。对每个整数 $r \geqslant 1$ ，对称群 $S_{r}$ 线性地作用于张量积 $E^{\otimes r}$ 上，其作用为 $(\sigma, z) \mapsto \sigma \cdot z$ ，使得

$$
\sigma . \left(x _ {1} \otimes x _ {2} \otimes \dots \otimes x _ {r}\right) = x _ {\sigma^ {- 1} (1)} \otimes x _ {\sigma^ {- 1} (2)} \otimes \dots \otimes x _ {\sigma^ {- 1} (r)}
$$

对于每个由 $r$ 个向量组成的序列 $(x_i)_{1 \leqslant i \leqslant r}$ ，诸向量属于 $\mathbf{E}$ 。设 $u_{\sigma}(z) = \sigma, z$ 。证明：对每个序列 $(v_i)_{1 \leqslant i \leqslant r}$ （由 $r$ 个 $\mathbf{E}$ 的自同态组成），

$$
\operatorname{Tr} (u _ {\sigma} \circ (v _ {1} \otimes v _ {2} \otimes \dots \otimes v _ {r})) = \operatorname{Tr} (w _ {1}) \operatorname{Tr} (w _ {2}) \dots \operatorname{Tr} (w _ {k})\tag{*}
$$

其中 $w_{j}$ 是 $\mathbf{E}$ 的自同态，定义如下：把 $\sigma^{-1}$ 分解为轮换， $\sigma^{-1} = \lambda_1\lambda_2\ldots \lambda_k$ ，并且若 $\lambda_{j} = (i_{1}i_{2}\dots i_{h})$ ，则记

$$
w _ {j} = v _ {i _ {1}} \circ v _ {i _ {2}} \circ \dots \circ v _ {i _ {h}}.
$$

（把它化为计算 (\*) 的左端，其中每个 $v_{i}$ 都形如 $x \mapsto \langle x, a_{h}^{*} \rangle a_{k}$ ，这里 $(a_{j})_{1 \leqslant j \leqslant n}$ 是 E 的一个基，而 $(a_{j}^{*})_{1 \leqslant j \leqslant n}$ 是对偶基。）

## 解答

取 $E$ 的基并记 $v_i$ 的矩阵在行 $a$、列 $b$ 的系数为 $(v_i)_{ab}$。在张量基上取迹，得到
$$
\sum_{j_1,\ldots,j_r}\prod_{i=1}^{r}(v_i)_{j_{\sigma(i)},j_i}.
$$
每个指标只和同一轮换中的指标出现于同一因子，因此和式按 $\sigma^{-1}$ 的轮换分解为若干独立的和的乘积。若 $\lambda=(i_1\,\ldots\,i_h)$ 是其中一个轮换，则 $\sigma(i_{k+1})=i_k$，下标循环。相应的和为
$$
\sum_{j_{i_1},\ldots,j_{i_h}}
(v_{i_2})_{j_{i_1},j_{i_2}}\cdots
(v_{i_h})_{j_{i_{h-1}},j_{i_h}}
(v_{i_1})_{j_{i_h},j_{i_1}}
=\operatorname{Tr}(v_{i_2}\cdots v_{i_h}v_{i_1}).
$$
由迹的循环不变性，该因子等于 $\operatorname{Tr}(w_j)$，乘起来即得题式。

---
