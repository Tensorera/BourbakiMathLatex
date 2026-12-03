## 题面

¶ 设 M 为一个左 A-模。称长度为 n 的表示，或 M 的 n-表示，为一个正合列

$$
\mathrm{L} _ {n} \rightarrow \mathrm{L} _ {n - 1} \rightarrow \dots \rightarrow \mathrm{L} _ {1} \rightarrow \mathrm{L} _ {0} \rightarrow \mathrm{M} \rightarrow 0
$$

其中 $L_{i}$ 是自由左 A-模（ $0 \leqslant i \leqslant n$ ）。称该表示为有限的，如果所有 $L_{i}$ 都是有限生成的自由模。

如果 M 是一个有限生成的左 A-模，则用 $\lambda(M)$ （有限或等于 $+\infty$ ）表示整数 $n \geqslant 0$ （M 对之具有有限 $n$ -表示）的上确界。如果 M 不是有限生成的，则令 $\lambda(M) = -1$ 。

a) 设 $0 \to \mathbf{P} \to \mathbf{N} \to \mathbf{M} \to 0$ 为左 A-模的一个正合列。则有 $\lambda(\mathbf{N}) \geqslant \inf (\lambda(\mathbf{P}), \lambda(\mathbf{M}))$ 。

b) 设 $L_{n} \xrightarrow{d_{n}} L_{n-1} \to \cdots \to L_{0} \to M \to 0$ 为 M 的一个有限 n-表示；如果 $\lambda(M) > n$ ，证明 Ker $(d_{n})$ 是有限生成的 A-模（利用习题 5，b））。

c) 证明：在 a) 的假设下，有

$$
\lambda (\mathbf {M}) \geqslant \inf \left(\lambda (\mathbf {N}), \lambda (\mathbf {P}) + 1\right).
$$

$(\mathrm{If} n \leqslant \inf (\lambda(\mathbf{N}), \lambda(\mathbf{P}) + 1)$ ，通过对 $n$ 作归纳证明 $\lambda(\mathbf{M}) \geqslant n$ ，推理方式如同在 $a$ 中并使用 $b)$ 。）

d) 证明：在 a) 的假设下，有

$$
\lambda (\mathbf {P}) \geqslant \inf \left(\lambda (\mathbf {N}), \lambda (\mathbf {M}) - 1\right).
$$

（方法与 c）相同。）由此推出，若 $\lambda(\mathbf{N}) = +\infty$ ，则 $\lambda(\mathbf{M}) = \lambda(\mathbf{P}) + 1$ 。

e) 由 a)、c) 和 d) 推出，若 $\mathbf{N} = \mathbf{M} \oplus \mathbf{P}$ ，则有

$$
\lambda (\mathbf {N}) = \inf \left(\lambda (\mathbf {M}), \lambda (\mathbf {P})\right).
$$

特别地，为使 N 具有有限表示，必要且充分的是 M 与 P 也具有有限表示。f) 设 $N_{1}$ , $N_{2}$ 为 A-模 M 的两个子模。假设 $N_{1}$ 与 $N_{2}$ 都具有有限表示。为使 $N_{1} + N_{2}$ 具有有限表示，必要且充分条件是 $N_{1} \cap N_{2}$ 是有限生成的。

## 解答

写 $FP_n$ 表示具有有限 $n$-表示，$FP_{-1}$ 对所有模成立。取有限自由满射 $L\to X$ 时，若 $n\ge1$，$X\in FP_n$ 等价于此满射的核属于 $FP_{n-1}$。可从某一表示直接得到一个这样的满射；换成其他有限自由满射时用习题 5 a)。这里与有限自由模作直和保持且反映 $FP_j$：对 $j=0$ 由投影，对 $j>0$ 将自由恒等满射添到一方，再较低次数归纳。也可同时用习题 5 b) 比较两个部分表示的最后一个核。

a) 对 $P,M$ 各取所需长度的有限自由表示。把 $M$ 的零次自由满射提升到 $N$，与 $P$ 的零次满射合并。所得零次核位于这两个原零次核的短正合列中，由蛇形引理。继续在三个核上迭代，得到有限自由表示。

b) 取另一个可延长到 $n+1$ 的有限 $n$-表示，比较两者加上最后一个核的长度 $n+1$ 的分解。由习题 5 b)，所问的核加有限自由模与一个有限生成模同构，故所问的核有限生成。

c) 若 $N\in FP_n$ 且 $P\in FP_{n-1}$，取 $N$ 的有限自由零次满射 $L\to N$，合成至 $M$。若 $n\ge1$，其核是 $P$ 关于 $\ker(L\to N)$ 的扩张，二者都属于 $FP_{n-1}$，由 a) 可对其作有限自由表示。$n=0$ 时直接使用满射。

d) 若 $N\in FP_n$ 且 $M\in FP_{n+1}$，取有限自由满射 $F\to M$，令其核为 $K$。拉回 $N\times_M F$ 一方面是 $P\oplus F$，另一方面是 $N$ 关于 $K$ 的扩张。因 $K\in FP_n$，由 a) 得 $P\oplus F\in FP_n$，故 $P\in FP_n$。当 $\lambda(N)=\infty$，c) 与 d) 给出所述相等，包括无穷情形。

e) 对每个 $n$，$X\oplus Y\in FP_n$ 蕴含两项属于 $FP_n$。对 $n=0$ 用投影。给两项各取有限自由零次满射，其直和的核属于 $FP_{n-1}$，故两个核由归纳都属于 $FP_{n-1}$。于是得一边，另一边用 a)。

f) 对 $0\to N_1\cap N_2\to N_1\oplus N_2\to N_1+N_2\to0$，已知中项属于 $FP_1$。c) 与 d) 给出末项属于 $FP_1$ 当且仅当首项属于 $FP_0$。

---
