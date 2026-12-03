## 题面

设 A 为主理想整环，M 是 $E = A^{n}$ 中秩为 n 的子模；设 $A\alpha_{i} (1 \leqslant i \leqslant n)$ 为 M 关于 E 的不变因子，按递减顺序排列。设 N 是 M 的在 M 中有补的子模（即满足 $N = M \cap KN$ ，其中 K 是 A 的分式域）。

a) 设 P 是 N 在 M 中的一个补。证明 E/M 的子模 $(P + (E \cap KN))/M$ 同构于 $(E \cap KN)/N$ 。由此推出，若 N 的秩为 p 且 $A\beta_{k}$ ( $1 \leqslant k \leqslant p$ ) 是 N 关于 E 的不变因子，则 $\beta_{k}$ 整除 $\alpha_{k+n-p}$ ，对 $1 \leqslant k \leqslant p$ （利用习题 8，d））。

b) 给出一个例子，说明模 E/M 不必同构于模 $(E \cap KN)/N$ 与 $E/(P + (E \cap KN))$ 的乘积（取 E/M 为不可分解的）。

## 解答

a) 将 $E\cap KN$ 送到 $E/M$，核为 $M\cap KN=N$，而 $M=N+P$ 说明像为 $(P+(E\cap KN))/M$。对子模应用习题 8(c)，从最大生成元开始逐项比较（并在必要时补齐单位对应的零因子），得到 $\beta_k\mid\alpha_{k+n-p}$。

b) 取 $E=\mathbf Z^2$，$M=\mathbf Z(4,0)+\mathbf Z(0,1)$，$N=\mathbf Z(4,2)$，以 $P=\mathbf Z(0,1)$ 为补。$E/M\simeq\mathbf Z/4$，而 $E\cap KN=\mathbf Z(2,1)$。两个相关子模和商都是阶 $2$ 的群，其直和不与 $\mathbf Z/4$ 同构。

---
