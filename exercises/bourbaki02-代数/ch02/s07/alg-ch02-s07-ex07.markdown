## 题面

设 S 是向量 K-空间 E 的一个非空有限子集，且不包含 0。假设存在一个整数 $k \geqslant 1$ 使得对于每个子集

S 的每个子集 T，有 $\text{Card}(T) \leqslant k.\text{rg}(T)$ 。证明存在将 S 分为 h 个自由子集的一个划分，其中某个整数 $h \leqslant k$ 。（证明 S 满足习题 6 的条件（ $^{**}$ ），对 $\text{Card}(S)$ 作归纳论证，并在所有子空间 $F_{r_{1}\ldots r_{m}}$ 中取一个维数尽可能小的子空间；若 G 是这样的子空间，且 j 是使 $\text{Card}(G \cap N_{j})$ 为最小的指标，则证明

$$
\begin{array}{r l} k. \operatorname{Card} (\mathrm{G} \cap \mathrm{N} _ {j}) & \leqslant \operatorname{Card} (\mathrm{G} \cap (\mathrm{S} - \{x \})) \\ & \leqslant \operatorname{Card} (\mathrm{G} \cap \mathrm{S}) \leqslant k. \operatorname{Card} (\mathrm{G} \cap \mathrm{N} _ {j}).) \end{array}
$$

## 解答

对 $|S|$ 归纳，单点情形成立，因为其元素非零。删除任意 $x$ 后仍满足秩不等式，故归纳告知 $S\setminus\{x\}$ 可分成至多 $k$ 个自由子集。这验证了习题 6 的条件 (*)。若有任何一次这样的分割使用少于 $k$ 组，则可令 $\{x\}$ 为新组，目标已经达到。故以下可假设所有待考察的分割恰用 $k$ 组。

固定 $x$ 和任一这样的分割 $N_i$。在所有 $F_{r_1\ldots r_m}$ 中取维数最小的 $G$。对任意 $j$，$\operatorname{span}(G\cap N_j)$ 包含于 $G$，且仍是可取的某个后续空间，故由最小性等于 $G$。因 $N_j$ 线性无关，便有 $|G\cap N_j|=\dim G$。相加得到
$$
|G\cap(S\setminus\{x\})|=k\dim G.
$$
而秩假设给出 $|G\cap S|\le k\,\operatorname{rg}(G\cap S)\le k\dim G$。故 $x$ 不在 $G$ 中，这验证了条件 (**)（也给出题示的首末相同的不等式）。由习题 6(b) 得到所求分割。

---
