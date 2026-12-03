## 题面

设 M 是交换环 A 上的一个模。若对 M 的每个自同态 u 都有 $u(N) \subset N$ ，则 M 的子模 N 称为特征子模。对所有 $\alpha \in A$ ，子模 $M(\alpha)$ （由被 $\alpha$ 零化的元素组成）与子模 $\alpha M$ 都是特征的。

a) 若 N 是 M 的特征子模，且 P 与 Q 是 M 的两个互补子模，证明 N 是 $N \cap P$ 与 $N \cap Q$ 的直和（考虑从 M 到 P 和 Q 上的投影）。

b) 设 M 是主理想整环 A 上的一个有限长度模；设 $A\alpha_{i}$ 为 M 的不变因子，按递减顺序排列 $(1 \leqslant i \leqslant n)$ ；设 $(\mathbf{M}_{i})_{1 \leqslant i \leqslant n}$ 是 M 的子模的一个序列，使得 M 是诸 $M_{i}$ 的直和，且每个 $M_{i}$ 同构于 $A/A\alpha_{i}$ 。设 N 是 M 的一个特征子模，并设 $A\beta_{i}$ 为 $N \cap M_{i}$ 的零化理想 $(1 \leqslant i \leqslant n)$ ；若 $\alpha_{i} = \beta_{i}\gamma_{i}$ ，证明 $\beta_{i}$ 整除 $\beta_{i+1}$ 且 $\gamma_{i}$ 整除 $\gamma_{i+1}$ ，对所有 $1 \leqslant i \leqslant n-1$ （注意，对 $1 \leqslant i \leqslant n-1$ ，存在 M 的一个把 $M_{i+1}$ 映到 $M_{i}$ 上的自同态，以及 M 的一个把 $M_{i}$ 映到 $M_{i+1}$ 的一个子模上的自同态）。

c) 反之，设 N 是 M 的一个子模，它是子模 $N_{i} \subset M_{i}$ 的直和；假设诸零化理想 $A\beta_{i}$ （对应诸 $N_{i}$ ， $1 \leqslant i \leqslant n$ ）满足上述条件。证明 N 是 M 的一个特征子模。由此推出，若 M 的两个特征子模具有相同的不变因子，则它们相等。

## 解答

乘 $\alpha$ 与所有自同态交换，故它的核和像都是特征子模。

a) 给定互补分解，把 $x\in N$ 投影到两个分量，投影都属于 $N$，遂有 $N=(N\cap P)\oplus(N\cap Q)$。

b) 记 $M_i=A/\alpha_i A$，有 $N\cap M_i=\gamma_i M_i$。对 $i<j$，从 $M_j$ 到 $M_i$ 的约化映射把 $\gamma_j$ 类送入 $\gamma_i M_i$，故 $\gamma_i\mid\gamma_j$。从 $M_i$ 到 $M_j$ 的标准嵌入将 $1$ 送到 $\alpha_j/\alpha_i$，由稳定性得 $\gamma_j\mid(\alpha_j/\alpha_i)\gamma_i$，即 $\beta_i\mid\beta_j$。

c) $i<j$ 时，每个 $M_j\to M_i$ 都是约化再乘某个标量；每个 $M_i\to M_j$ 都是标准嵌入再乘某个标量（像须被 $\alpha_i$ 消去）。b) 两个整除式保证这些映射都送各 $N_i$ 到相应分量。任一全模自同态由这些分量映射组成，故 $N$ 特征。最后，$\beta_1\mid\cdots\mid\beta_n$，非单位对应 $N$ 的不变因子，前面缺项由单位补齐。故这些不变因子确定全体 $\beta_i$ 及 $\gamma_i M_i$，从而确定 $N$。

---
