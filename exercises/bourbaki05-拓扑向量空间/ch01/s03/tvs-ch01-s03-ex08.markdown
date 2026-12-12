## 题面

设 E 是非离散赋值除环 K 上的一个 Banach 空间。我们称 E 的向量子空间 M 是强仿完备的，如果 M 上存在一个范数 $\|x\|_{M}$，使得 M 关于它是一个 Banach 空间，且 M 到 E 中的典范单射连续。

**a)** 证明：若 $\mathbf{M}$ 与 $\mathbf{N}$ 是 $\mathbf{E}$ 的两个强仿完备子空间，则 $\mathbf{M} + \mathbf{N}$ 与 $\mathbf{M} \cap \mathbf{N}$ 也是强仿完备子空间。（在 $\mathbf{M} + \mathbf{N}$ 上考虑范数 $\|x\|_{\mathbf{M} + \mathbf{N}} = \inf (\|u\|_{\mathbf{M}} + \|v\|_{\mathbf{N}})$，其中下确界取遍所有对 $(u, v)$（满足 $x = u + v$、$u \in \mathbf{M}$、$v \in \mathbf{N}$）。）

**b)** 设 M、N 是 E 的两个强仿完备子空间，且 N 与 $M + N$ 都是闭的。证明 $\overline{M} = M + (\overline{M} \cap \overline{N})$ 及 $\overline{M} \cap \overline{N} = \overline{M} \cap N$（利用 exerc. 7, a)）。

## 解答

**a)** $M\times N$ 用和范数。在其中令 $D=\{(u,v):u+v=0\}$；加法到 $E$ 连续，故 $D$ 闭，其商是 Banach 空间。商范数正是题给的下确界；加法诱导从商到 $E$ 的连续单射，因而在像 $M+N$ 上给所需范数。对交空间则以闭子空间 $\{(u,v):u=v\}$ 的范数，经共同坐标识别即可。

**b)** 因 $M+N$ 闭，$\overline M\subset M+N$。若 $x=m+n\in\overline M$，则 $n=x-m\in\overline M\cap N$；反向包含显然。因此 $\overline M=M+(\overline M\cap N)$。又 $N=\overline N$，正是两个所求等式。

---
