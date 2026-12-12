## 题面

¶ 设 X 是紧可度量化空间，$\Gamma$ 是 X 的所有同胚所成的群，G 是 $\Gamma$ 的一个在 X 上传递作用的子群。若 H 是 G 在 $\Gamma$ 中的中心化子，证明 H 是等度连续的。[用归谬法论证，假设 H 在某点 $a \in \mathbf{X}$ 处不是等度连续的；推出存在点的序列 $x_n \in \mathbf{X}$ 与元素的序列 $u_n \in \mathbf{H}$ 使得

$$
\lim _ {n \rightarrow \infty} x _ {n} = a, \quad \lim _ {n \rightarrow \infty} u _ {n} (a) = b, \quad \lim _ {n \rightarrow \infty} u _ {n} (x _ {n}) = c,
$$

其中 $b \neq c$ 。由此证明序列 $(u_n)$ 在 $X$ 中逐点收敛，但没有一个 $X$ 的点是该序列的一致收敛点；这与 § 1 的习题 9 矛盾。]

## 解答

若 \(H\) 在 \(a\) 不等度连续，由度量化可取 \(x_n\to a\) 与 \(u_n\in H\)，使 \(d(u_n(x_n),u_n(a))\) 有同一个正下界。由紧度量性取子列，使 \(u_n(a)\to b,\ u_n(x_n)\to c\)，其中 \(b\ne c\)。

任取 \(x\in X\)，由传递性有 \(g\in G\) 使 \(x=ga\)。于是 \(u_n(x)=g u_n(a)\to gb\)，故 \((u_n)\) 逐点收敛。同时 \(gx_n\to x\)，而 \(u_n(gx_n)=g u_n(x_n)\to gc\ne gb\)。若 \(x\) 是第 1 节第 9 题意义下的一致收敛点，取一个足够靠后的固定 \(u_p\) 在 \(x\) 的邻域上一致控制 \(u_n\)，再用 \(u_p\) 在 \(x\) 的连续性，就会有 \(d(u_n(gx_n),u_n(x))\to0\)。所以没有任何一致收敛点。紧豪斯多夫空间是 Baire 空间，而第 1 节第 9 题给出一致收敛点的补集为第一纲，矛盾。

---
