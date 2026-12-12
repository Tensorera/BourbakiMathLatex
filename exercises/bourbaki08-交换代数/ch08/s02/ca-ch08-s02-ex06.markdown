## 题面

**第 6 题**

**a)** 利用前面的习题证明：若 A 是维数为 1 的整环，则 dim(A[ X]) = 2，当且仅当 A 的整闭包在每个素理想处的局部化都是赋值环。

**b)** 证明若有 $\dim(\mathbf{A}) = n$ 且 $\dim(\mathbf{A}[\mathbf{X}]) > n + 1$，则存在 A 的素理想 $\mathfrak{p}$，使得 $\operatorname{ht}(\mathfrak{p}) = 1$，并且或者 $\dim(\mathbf{A}_{\mathfrak{p}}[\mathbf{X}]) > 2$，或者 $\dim((\mathbf{A}/\mathfrak{p})[\mathbf{X}]) > \dim(\mathbf{A}/\mathfrak{p}) + 1$。

**c)** 推出若 A 是 Prüfer 环（VII, § 2, 习题 12），则有 $\dim(\mathbf{A}[\mathbf{X}_1, ..., \mathbf{X}_n]) = \dim(\mathbf{A}) + n$，对每个整数 $n \geqslant 0$ 都成立。

## 解答

**a)** 用 $A$ 在其分式域中的整闭包代替 $A$ 不改变 $\dim A$ 或 $\dim A[X]$，因为普通的整扩张及所得多项式环扩张都是整的，有躺在上面、升链及不可比性。故可先设 $A$ 整闭。若某个 $A_{\mathfrak p}$ 不是赋值环，必有 $\operatorname{ht}\mathfrak p=1$，且可取 $x$ 使 $x,x^{-1}\notin A_{\mathfrak p}$。第 5 题给出评价核 $Q$ 包含于 $\mathfrak pA_{\mathfrak p}[X]$；$Q$ 非零（清分母得线性关系），且收缩到基环为零。因此
\[
(0)\subsetneq Q\subsetneq\mathfrak pA_{\mathfrak p}[X]
\subsetneq(\mathfrak pA_{\mathfrak p},X)
\]
是长度三的素链，故 $\dim A[X]>2$。

反之，若某长度三的链存在，加入零理想后考察其中前三个非零项。由第 3 题，它们的第二项是 $\mathfrak mA[X]$，第一项非零且收缩到零。局部化于 $A\setminus\mathfrak m$ 后，便有 $A_{\mathfrak m}[X]$ 中非零且收缩到零的素理想严格包含于 $\mathfrak mA_{\mathfrak m}[X]$。若 $A_{\mathfrak m}$ 为赋值环，这是不可能的：从这个素理想取非零多项式，用整除所有系数的最低值系数提出因子。这系数不属于该素理想，故归一化后仍在该素理想；新多项式却有单位系数。于是维数至多二，而 $(0)\subset\mathfrak mA[X]\subset(\mathfrak m,X)$ 给出下界二。

**b)** 取长度至少 $n+2$ 的素链 $P_0\subsetneq\cdots\subsetneq P_h$，在首端如有必要加上某个极小素理想的延拓，故可设 $\mathfrak p_0=P_0\cap A$ 高度为零。收缩仍为 $\mathfrak p_0$ 的开头至多两项，因为其纤维是 $\kappa(\mathfrak p_0)[X]$。其后的第一项记为 $P_j$，此时 $j=1$ 或 $2$；其收缩具有正的有限高度，故其下可选高度一素理想 $\mathfrak p$（沿从极小素到该收缩的最长链取第二项）。尾链均包含 $\mathfrak p A[X]$。若 $j=1$，在 $(A/\mathfrak p)[X]$ 中所得尾链长度至少 $n+1$；若 $j=2$ 且 $P_j\ne\mathfrak p A[X]$，可在尾链前加此素理想，也得到长度至少 $n+1$。两者均超过 $\dim(A/\mathfrak p)+1\le n$。剩余情形为 $j=2$、$P_j=\mathfrak p A[X]$。则 $P_0\subsetneq P_1\subsetneq P_2$ 在 $A_{\mathfrak p}[X]$ 内仍严格（所有这些项与 $A\setminus\mathfrak p$ 不交），再接 $(\mathfrak p A_{\mathfrak p},X)$，得维数至少三。

**c)** 对任一整环 $R$，其分式域中存在包含 $R$ 且实现任一给定有限素链的赋值环。证明可对链长归纳：在第一个非零素理想处取支配该局部环的赋值环（第 VI 章 §1 的支配定理）；其剩余域包含 $\operatorname{Frac}(R/\mathfrak q_1)$。对余下的链在此分式域上用归纳，并把该赋值延拓到上述剩余域，在首个赋值环中取逆像，得到复合赋值。延拓时指定的素链仍可提升，因为原值群的任一凸子群在较大值群中取凸包后，交回原值群是它自身。复合的粗赋值极大理想对应 $\mathfrak q_1$，其上各素理想的收缩即为余下指定各项。

令 $R=A[X_1,\ldots,X_m]$、$K=\operatorname{Frac}A$，对 $R$ 的任一长度 $h$ 的链取这样的赋值 $w$，将其限制于 $K$ 为 $v$。它的赋值环支配某个 $A_{\mathfrak p}$；当 $A$ Prüfer 时 $A_{\mathfrak p}$ 已是赋值环，因此两者相等（若加入一个原环外的元，就不得不使其倒数成为单位，而该倒数在原极大理想中）。故 $v$ 的高度至多 $\dim A$。

记两值群为 $\Gamma\subset\Delta$。在 $\Delta$ 的一条有限凸子群链中，每个相邻跳跃要么使交到 $\Gamma$ 的凸子群严格增加，要么可取一个新值，其模 $\mathbb Q\Gamma$ 的像同其他这类新值线性独立。后一事实由取线性关系中最大的跳跃来验证：较低项全在该跳跃的下端，非零整数倍的新值不能落在下端（有序商无挠），与两端同 $\Gamma$ 的交相等矛盾。同时 $\dim_{\mathbb Q}((\mathbb Q\Delta)/(\mathbb Q\Gamma))\le m$，因为模 $\Gamma$ 有理独立的值，其代表元在 $K$ 上代数独立（任一多项式的不同项有不同值，最低项不能消去）。因此 $h\le \operatorname{ht}(w)\le\dim A+m$。下界由将 $A$ 的素链延拓到多项式环，再逐个加入 $X_1,\ldots,X_m$ 得到。故所求等式成立，包括无穷维情形。

---
