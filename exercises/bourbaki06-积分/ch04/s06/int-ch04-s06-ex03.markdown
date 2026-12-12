## 题面

设 $\mu$ 是紧空间 $X$ 上的测度，使得 $X$ 恰为 $\mu$ 的支集。证明：若每个依测度有界的可测数值函数几乎处处等于一个连续函数，则 $X$ 是 Stone 空间（参见第二章 §1 习题 13）（考察紧集的特征函数）。反之，若 $X$ 是 Stone 空间，为使每个依测度有界的可测函数几乎处处等于一个连续函数，必要且充分的是 $X$ 中每个无处稠密集都可忽略（参见 §5 习题 18）。

## 解答

设 $u$ 是紧集 $K$ 的特征函数的连续代表。由全支集，任何非空开集都有正测度，故 $u$ 只能取 $0,1$，于 $\operatorname{int}K$ 上为 $1$，于 $X\setminus K$ 上为 $0$。令 $C=\{u=1\}$，则 $\operatorname{int}K\subset C\subset K$，且 $C$ 开闭，因此 $C=\operatorname{int}K$。对任意开集 $O$ 应用于 $K=X\setminus O$，即知 $\overline O$ 是开集，故 $X$ 是 Stone 空间。对于无处稠密的 $A$，取 $K=\overline A$，其特征函数的代表为零，故 $A$ 可忽略。这也证明了反向命题中的必要性。

反之，设每个无处稠密集可忽略。对任意可测集 $A$，由紧空间上 Radon 测度的内正则性，取紧集 $K_n\subset A$ 使 $A\setminus\bigcup_n K_n$ 可忽略。每个 $K_n\setminus\operatorname{int}K_n$ 是闭的无处稠密集。故 $A$ 与开集 $U=\bigcup_n\operatorname{int}K_n$ 仅相差一个可忽略集。由于 $X$ 为 Stone 空间，$\overline U$ 开闭，且 $\overline U\setminus U$ 无处稠密。因此 $\mathbf1_A$ 有连续代表 $\mathbf1_{\overline U}$。用有限值简单函数依本性上确界范数逼近任意有界可测数值函数。相应的连续代表是一致 Cauchy 列，因为全支集使连续函数的上确界范数等于本性上确界范数。其一致极限是原函数的连续代表。

---
