## 题面

设 A 为主理想整环，其分式域为 K，设 E 为 K 上的向量空间，设 M 为包含于 E 中的秩为 n 的有限生成 A-模，并设 N 为包含于 KM 中的秩为 $p \leqslant n$ 的有限生成 A-模。证明存在 M 的一组基 $(e_{i})_{1 \leqslant i \leqslant n}$ 以及 N 的一组由向量 $\alpha_{i}e_{i}$ ( $1 \leqslant i \leqslant p$ ) 组成的基，其中 $\alpha_{i} \in K$ ，且 $\alpha_{i}$ （关于环 A）整除 $\alpha_{i+1}$ ，对 $1 \leqslant i \leqslant p - 1$ ；同时证明分式理想 $A\alpha_{i}$ 是唯一确定的（即 N 关于 M 的不变因子）。

## 解答

取非零 $d\in A$ 清除 $N$ 在 $M$ 的基下的有限组生成元坐标的分母。对 $dN\subseteq M$ 用不变因子定理，得对角基 $a_i e_i$，其中 $a_i\mid a_{i+1}$。取 $\alpha_i=a_i/d$。若有另一分解，可用同一个 $d$ 同时清除两套系数的分母，按环内的不变因子唯一性得到各个 $Ad\alpha_i$ 相同，除掉 $d$ 即得结论。

---
