## 题面

设 A 为主理想整环，且 M 为有限生成的 A-模。证明：若 N 和 P 是两个 A-模，使得 $M \oplus N$ 与 $M \oplus P$ 同构，则 N 与 P 同构。（化归到 M 为循环模的情形；把 $M \oplus N$ 与 $M \oplus P$ 等同起来，我们可以考虑一个以两种方式分解为子模直和 $F \oplus N$ 与 $G \oplus P$ 的 A-模 E，其中 F 和 G 是循环的且同构的。在 F 和 G 同构于 A 的情形，证明若 $N \neq P$ ，则 N 是 $N \cap P$ 与一个同构于 A 的子模的直和。若 F 和 G 同构于 $A/A\pi^{n}$ ，其中 $\pi$ 是 A 的一个不可约元，考虑 F、G 的生成元 a、b，并考察 $\pi^{n-1}a \notin G$ 、$\pi^{n-1}b \notin F$ 的情形，最后是 $\pi^{n-1}a \in G$ 与 $\pi^{n-1}b \in F$ 同时成立的情形；在最后这种情形，考虑 E 的元素 $a + b$ 及其生成的子模。）

## 解答

用有限生成模的结构定理，可逐个消去自由秩一和准素循环直因子。把两个直和识别为同一 $E=F\oplus N=G\oplus P$，其中 $F,G$ 同构于待消去的因子。

若 $F\simeq A$，则 $N=P$ 时无事可证。否则任何一个都不包含在另一个内：例如 $N\subseteq P$ 会使 $F$ 在 $E/P\simeq A$ 上满射，因而为同构，从而 $P\cap F=0$ 并推出 $P=N$。故 $N$ 与 $P$ 各自在对方的秩一自由商中有非零理想为像，都是秩一自由模。两者以 $N\cap P$ 为核的短正合列都分裂，故 $N\simeq P$。

若 $F\simeq A/\pi^nA$，$\operatorname{End}_A(F)$ 是局部环。记 $i_F,p_F$ 为其包含和投影，$e_G,e_P$ 为第二分解的两个投影算子。$1_F=p_Fe_Gi_F+p_Fe_Pi_F$，至少一项为单位。若第一项为单位，$F\to G$ 的投影单射，且等长使其同构，所以 $E=F\oplus P$，得 $N\simeq P$。若第二项为单位，$F\to P$ 的投影是分裂单射，令其像为 $F'$，写 $P=F'\oplus P_0$。$F$ 在 $E=F'\oplus(G\oplus P_0)$ 上投影到 $F'$ 为同构，因此 $E/F\simeq G\oplus P_0\simeq P$，也给出 $N\simeq P$。

---
