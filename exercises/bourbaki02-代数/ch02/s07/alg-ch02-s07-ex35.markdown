## 题面

¶ (a) 设 K 为一个域，E 为一个 (K, K)-双模。假设 E 作为 K 上的左向量空间和右向量空间的维数都等于同一个有限数 n。证明存在 E 的 n 个元素的一个族 $(e_{i})$ ，它对于 E 上的两种向量空间结构中的每一种都是基。（注意，若 $(b_{j})_{1\leq j\leq m}$ 是 E 的一个由 m&lt; n 个元素组成的族，它对于 E 上的两种向量空间结构中的每一种都是自由的，而 V 是由 $(b_{j})$ 生成的左向量子空间，W 是右向量子空间，则要么 $V+W\neq E$ ，要么 $V\cap CW$ 和 $W\cap CV$ 都非空；在后一情形，若 $y\in V\cap CW$ , $z\in W\cap CV$ , 则 $y+z$ 与 $b_{j}$ 一起构成 $m+1$ 个元素的一个族，它对于 E 上的两种向量空间结构中的每一种都是自由的。）

(b) 设 F 是 E 的一个子双模，其在 K 上的两种向量空间结构具有相同的维数 p &lt; n.～证明存在 E 的元素的一个族 $(e_{i})_{1 \leqslant i \leqslant n}$ ，它对于 E 的每一种向量空间结构都是 E 的一组基，并且使得 $(e_{i})_{1 \leqslant i \leqslant p}$ 是 F 在其两种向量空间结构下的基（方法相同）。

(c) 设 $(b_{j})_{1\leqslant j\leqslant n - 1}$ 是 $n - 1$ 个元素（属于 $\mathbf{E}$ ）的一个族，它对于 $\mathbf{E}$ 上的两种向量空间结构中的每一种都是自由的。设 $\mathbf{V}$ （相应地，W）是 $(b_{j})$ 在 $\mathbf{E}$ （视为左（相应地，右）向量空间）中生成的超平面。

证明：若 $\mathbf{V} \subset \mathbf{W}$ （相应地， $\mathbf{W} \subset \mathbf{V}$ ），则必然 $\mathbf{V} = \mathbf{W}$ （注意，若 $a \notin \mathbf{W}$ ，则 $\lambda \in \mathbf{K}$ 中使 $\lambda a \in \mathbf{W}$ 的那些 λ 所成的集是一个左理想）。

## 解答

**(a)** 若已选的 $b_1,\ldots,b_m$ 左右都线性无关，且 $m<n$，设其左张成空间为 $V$、右张成空间为 $W$，二者均是底层加法群的真子群。两个真子群的并不会等于整个群：若一方包含另一方显然；否则取 $y\in V\setminus W$、$z\in W\setminus V$，则 $y+z$ 不在两者中。故可取 $b_{m+1}\notin V\cup W$，它同时维持两种线性无关性。由空族起迭代到 $n$ 个向量，因左右维数均为 $n$，所得族左右都是基。

**(b)** 先用 (a) 在子双模 $F$ 中取共同的 $p$ 元基。视其为 $E$ 的左右无关族，再重复 (a) 的延长步骤即可。

**(c)** 假设 $V\subseteq W$。因 $W$ 由 $b_j$ 右生成，而且 $\lambda b_j\in V\subseteq W$，对任意 $w=\sum_j b_j\mu_j\in W$ 及 $\lambda\in K$ 有 $\lambda w=\sum_j(\lambda b_j)\mu_j\in W$，用的是双模的两作用可交换。因此 $W$ 也是左子空间。作为真子空间，它包含左超平面 $V$，故只能等于 $V$。反向假设 $W\subseteq V$ 时左右互换。

---
