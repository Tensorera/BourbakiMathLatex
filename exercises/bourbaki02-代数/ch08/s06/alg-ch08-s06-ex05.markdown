## 题面

¶ 对一个环 R，用 $\mathbf{M}_{\infty}(\mathrm{R})$ 表示由 $\mathbf{N} \times \mathbf{N}$ 型、系数在 R 中且只有有限个非零系数的矩阵构成的伪环。证明环 A 与 B 森田等价当且仅当伪环 $\mathbf{M}_{\infty}(\mathrm{A})$ 与 $\mathbf{M}_{\infty}(\mathrm{B})$ 同构。（对一个可逆 (A,B)-模 P，考虑 $\mathbf{M}_{\infty}(\mathrm{A})$ 在 VIII, 第 92 页习题 12 中构造的同构 $\mathrm{End}_{\mathrm{A}}(\mathrm{A}_{s}^{(\mathbf{N})}) \to \mathrm{End}_{\mathrm{A}}(\mathrm{P}^{(\mathbf{N})})$ 下的像。给定一个从 $\mathbf{M}_{\infty}(\mathrm{A})$ 到 $\mathbf{M}_{\infty}(\mathrm{B})$ 的同构，考虑在 $\mathbf{M}_{\infty}(\mathrm{B})$ 中幂等元 $\mathrm{E}_{11}$（属于 $\mathbf{M}_{\infty}(\mathrm{A})$）的像。）

## 解答

若 $A,B$ 森田等价，取左 $A$-模的投射有限生成生成模 $P$，使 $\operatorname{End}_A(P)^{\mathrm{op}}\simeq B$。有有限分解 $A^r\simeq P\oplus U$、$P^s\simeq A\oplus V$。习题 12 的可数直和同构 $A^{(\mathbf N)}\simeq P^{(\mathbf N)}$ 可以选成自身和逆的矩阵皆行、列有限：将两个有限分解分别在各个有限块上施行，结合可数指标的重排，得到 $P^{(\mathbf N)}$ 是前者的直因子及反向分解；再按习题 12 的吸收构造处处用这些块同构、重排及其直和。每一步及其逆均行、列有限，复合也保持这一性质。

于是共轭将支撑有限的矩阵送到支撑有限的矩阵，并且反向亦然。这里若有限矩阵的一侧乘以列有限矩阵，另一侧乘以行有限矩阵，只有有限多个行、列能出现。对正则左模及 $P$ 的内同态环均取反环并转置矩阵，便得到 $\mathbf M_\infty(A)\simeq\mathbf M_\infty(B)$。

反过来，在给定的伪环同构下，$A$ 端的第一矩阵单位 $E_{11}$ 对应一个有限支撑幂等元 $e$。它在 $\mathbf M_\infty(B)$ 中满，因为 $E_{11}$ 生成原伪环的双边理想。取 $n$ 使 $e$ 属于前 $n$ 行列的有限角环 $\mathbf M_n(B)$。以此有限角环的单位从两侧截取 $\mathbf M_\infty(B)e\mathbf M_\infty(B)=\mathbf M_\infty(B)$，得到 $e$ 在 $\mathbf M_n(B)$ 中也满。其角环同构于 $E_{11}\mathbf M_\infty(A)E_{11}\simeq A$。所以 $A$ 与 $\mathbf M_n(B)$ 森田等价，而后者与 $B$ 森田等价。

---
