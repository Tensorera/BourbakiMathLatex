## 题面

¶ 设 S 是向量 K-空间 E 的一个非空有限子集，且不包含 0。假设存在一个整数 $k \geqslant 1$ 具有如下性质：(\*) 对所有 $x \in S$ ，存在 $S = \{x\}$ 到 $h$ 个自由子集的一个划分，其中 $h \leqslant k$ 。

对于这样的划分 $(\mathbf{N}_i)_{1\leqslant i\leqslant h}$ 与每个整数序列 $(r_j)_{1\leqslant j\leqslant m}$ （整数取自 $\{1,h\}$ ），子空间 $\mathrm{F}_{r_1r_2\dots r_m}$ （属于 $\mathbf{E}$ ）按对 $m$ 的归纳定义如下： $\mathrm{F}_{r_1}$ 是由 $\mathrm{N}_{r_1},\mathrm{F}_{r_1\dots r_p}$ 生成的子空间，后者为由 $\mathrm{F}_{r_1\dots r_{p-1}}$ 与 $\mathrm{N}_{r_p}$ 的交所生成的子空间。假设：

(\*\*) 对所有 $x \in S$ 以及每个划分 $(N_i)_{1 \leqslant i \leqslant h}$ （将 $S = \{x\}$ 分为至多 $k$ 个自由子集），至少存在一个序列 $(r_j)_{1 \leqslant j \leqslant m}$ ，使得

$$
x \notin \mathrm{F} _ {r _ {1} r _ {2} \dots r _ {m}}.
$$

(a) 设 $n$ 是整数 $m \geqslant 1$ （对 $x \in S$ 的所有可能选取）中的最小者，并设 $(\mathbf{N}_i)_{1 \leqslant i \leqslant h}$ 和 $(r_j)_{1 \leqslant j \leqslant m}$ 满足条件 (\*) 和 (\*\*)。证明必然有 $n = 1$ 。（用反证法论证，假设 $x \notin F_{r_1 r_2 \ldots r_n}$ 且 $n > 1$ 。则必有 $x \in F_{r_n}$ 。为简单起见，记 $E_p = F_{r_1 r_2 \ldots r_p}$ （ $1 \leqslant p \leqslant n$ ），并写 $x = \sum_i \alpha_i y_i$ ，其中 $\alpha_i \in K$ ， $y_i \in N_{r_n}$ ；至少有一个 $y_i$ 不属于 $E_{n-1}$ ，把它记作 $y$ ；然后令 $N = N_{r_n} - \{y\}$ ，令 $N_i' = N_i$ （ $1 \leqslant i \leqslant h$ 且 $i \neq r_n$ ），令 $N_{r_n}' = N \cup \{x\}$ ，使得 $(\mathbf{N}_i')_{1 \leqslant i \leqslant h}$ 是由自由子集组成的 $S - \{y\}$ 的一个划分。定义 $E_0' = E$ ，并对 $1 \leqslant p \leqslant n$ 把 $E_p'$ 定义为由 $E_{p-1}'$ 与 $N_{r_p}'$ 的交生成的子空间。现在 $y \notin E_{n-1}$ ；令 $q$ 为使 $y \notin E_q$ 的最小整数；证明 $E_q' \not\subset E_q$ 。令 $s$ 为使 $E_s' \not\subset E_s$ 的最小整数；证明 $r_s = r_n$ ；最后由关系 $y \in E_s, E_{s-1}' \subset E_{s-1}$ 与 $E_s' \not\subset E_s$ 推出矛盾。

(b) 由 (a) 推出，在给定假设下，存在 S 到 h 个自由子集的一个划分，其中整数 $h \leqslant k$ 。

## 解答

题面的分割对象按随后提示应为 $S\setminus\{x\}$，指标 $r_i$ 取 $1,\ldots,h$。记 $E_0=E$，$E_p=\operatorname{span}(E_{p-1}\cap N_{r_p})$。这些空间依次包含于前一个。

**(a)** 取使某个 $x$ 不在 $E_n$ 内的最短序列，长度 $n$ 对所有可选 $x$ 和分割共同取最小。假设 $n>1$，由最小性，单指标 $r_n$ 的空间包含 $x$，故 $x$ 是 $N_{r_n}$ 的线性组合。因 $x\notin E_n$，这个唯一线性组合中有一个非零系数对应 $y\in N_{r_n}\setminus E_{n-1}$。用 $x$ 换掉该 $y$ 后，此组仍线性无关：原组无关，且 $y$ 可借新加入的 $x$ 与未换掉的组元线性表示。这给出 $S\setminus\{y\}$ 的新分割 $N'_i$，用同一序列产生 $E_p'$。

由最小性，$y\in E'_p$ 对所有 $p<n$ 成立。设 $q$ 是使 $y\notin E_q$ 的最小指标，存在且 $q<n$。于是 $E_q'\not\subseteq E_q$。令 $s\le q$ 是首次满足 $E'_s\not\subseteq E_s$ 的指标。由 $E'_{s-1}\subseteq E_{s-1}$，只有选中唯一改变的组时才可能发生，即 $r_s=r_n$。又 $s\le q$ 保证 $y\in E_{s-1}$，由 $y\in N_{r_n}$ 得 $y\in E_s$。新组中除 $x$ 外，所有参与 $E'_s$ 生成的组元都在 $E_s$，因为未改变且属于 $E'_{s-1}\subseteq E_{s-1}$。又 $s<n$ 故 $y\in E'_s$，而 $y$ 不在 $N_{r_n}\setminus\{y\}$ 的张成中。因此 $y$ 作为这些组元的线性组合时必使用非零系数的 $x$。解出 $x$，便知 $x$ 也在 $E_s$。这迫使 $E'_s\subseteq E_s$，矛盾。所以 $n=1$。

**(b)** 此时 $x\notin\operatorname{span}(N_{r_1})$，所以把 $x$ 加入组 $N_{r_1}$ 后仍线性无关。其他组不变，得到至多 $k$ 个自由子集对 $S$ 的分割。

---
