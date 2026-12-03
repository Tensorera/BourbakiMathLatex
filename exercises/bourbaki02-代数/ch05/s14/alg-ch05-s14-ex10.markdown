## 题面

设 E 是域 K 的一个扩张，使得映射 $F \mapsto \operatorname{Aut}_{F}(E)$ 是从 E 的子扩张所成的集合到 $\operatorname{Aut}_{K}(E)$ 的子群所成的集合上的一个双射。证明此时 E 是 K 的一个有限次伽罗瓦扩张。（利用习题 9，c)，先证明 E 在 K 上必然是代数的，再利用习题 9，a)。）

## 解答

若 $F$ 是中间域，记 $F'$ 为 $\operatorname{Aut}_F(E)$ 的固定域。因 $F\subset F'$ 且 $\operatorname{Aut}_{F'}(E)=\operatorname{Aut}_F(E)$，映射的单射性给出 $F=F'$，故 $E/K$ 是戴德金的。

用以下事实处理可能出现的无限次伽罗瓦扩张 $E/L$。选择严格递增的有限伽罗瓦子扩张链 $L_i/L$，令 $M$ 为其并。$D=\operatorname{Gal}(M/L)$ 是有限群 $\operatorname{Gal}(L_i/L)$ 的逆极限，所有限制映射满射且核至少有两个元素，因此每步均有至少两个提升，$D$ 不可数。从每个有限商的每个陪集选一个代表，再取这些可数个代表生成的子群，得到一个既稠密又真包含于 $D$ 的子群。把它沿 $\operatorname{Gal}(E/L)\twoheadrightarrow D$ 拉回，得到 $\operatorname{Gal}(E/L)$ 的非闭子群。若该子群等于某个 $\operatorname{Aut}_F(E)$，由逐点固定条件它必为闭子群，矛盾。所以所给满射性排除任何在中间域 $L$ 上的无限次伽罗瓦扩张。

若 $E/K$ 超越，取 $\varnothing\ne B$ 为超越基并令 $L=K(B)$。习题 9 c) 给出 $[E:L]$ 无限，且由戴德金性及习题 9 a)，$E/L$ 伽罗瓦，与上述事实矛盾。故 $E/K$ 代数，再由习题 9 a) 知它伽罗瓦，并用同一事实取 $L=K$ 知其次数有限。

---
