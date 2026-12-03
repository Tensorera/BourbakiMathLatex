## 题面

设 A 是一个环，J 是 A 的一个对合反自同构，E 是一个具有有限基 $(e_{i})$ 的 A-模，$\Phi$ 是 E 上的非退化 $\varepsilon$ -埃尔米特型，R 是 $\Phi$ 关于 $(e_{i})$ 的矩阵；$\Phi$ 的度量自同构群等同于满足 $^{t}U.R.U^{j}=R$ 的可逆矩阵 U 所成的群 G。

a) 假设存在一个矩阵 $P$ 使得 $R = {}^t P + \varepsilon P^J$ 。证明：对每个矩阵 $S$ ，只要 ${}^t S + \varepsilon S^J = 0$ 且 $P + S$ 可逆，矩阵 $U = (^{t}P^{J} - \varepsilon^{J}S)^{-1}(P + S)$ 就属于 G，且 $\varepsilon I + U$ 可逆。反之（证明：对每个矩阵 $U \in G$ ，若 $\varepsilon I + U$ 可逆，则我们有

$$
\varepsilon (\varepsilon I + ^ {t} U) ^ {- 1} R + \varepsilon^ {\mathrm{J}} R (\varepsilon^ {\mathrm{J}} I + U ^ {\mathrm{J}}) ^ {- 1} = R).
$$

b) 证明：当 $\Phi$ 满足条件 (T) 时，a) 的条件成立。A 中方程 $2\xi = \alpha$ 对每个 $\alpha \in \mathbf{A}$ 有且仅有一个解的情形。

## 解答

记 $X^\dagger=(X^J)^{\mathsf T}$。在通常的矩阵乘法下，$\dagger$ 是反自同构。

**a)** 原断言有两个独立的障碍。首先，即使 $A=\mathbb Z$、$J=1$、$\varepsilon=1$，取一维 $R=(2)$、$P=(1)$、$S=0$，此型非退化而 $U=1$，$\varepsilon+U=2$ 并不可逆。因此所需条件是 Gram 矩阵可逆（即伴随是同构）。其次，即使 $R$ 可逆，非交换环上的群公式一般也不成立：取 $A=M_2(\mathbb Q)$，$J$ 为转置，模秩为 $1$，$\varepsilon=1$，$S=0$，
$$
P=\begin{pmatrix}1&1\\0&1\end{pmatrix},\quad
R=P+P^J=\begin{pmatrix}2&1\\1&2\end{pmatrix},\quad
U=(P^J)^{-1}P=\begin{pmatrix}1&1\\-1&0\end{pmatrix}.
$$
直接相乘 $URU^J=\begin{pmatrix}6&-3\\-3&2\end{pmatrix}\ne R$。

补充 $A$ 交换且 $R$ 可逆后，原公式成立。令 $X=P+S$，则 $R=X^{\mathsf T}+\varepsilon X^J$，由 $S^{\mathsf T}+\varepsilon S^J=0$ 有 $P^\dagger-\varepsilon^J S=X^\dagger$，故 $U=(X^\dagger)^{-1}X$。设 $H=R^J=X^\dagger+\bar\varepsilon X$，则
$$
U^\dagger H U=H,\qquad \varepsilon I+U=\varepsilon(X^\dagger)^{-1}H.
$$
第一式直接展开，取逐项 $J$ 后即为 $U^{\mathsf T}RU^J=R$（此步用交换性）；第二式可见其可逆。

反向设 $U$ 属于 $G$ 且 $Z=\varepsilon I+U$ 可逆。在交换情形 $U^\dagger H U=H$。令 $X^\dagger=\varepsilon H Z^{-1}$，则 $X=(Z^\dagger)^{-1}H$，因为 $H^\dagger=\varepsilon H$。又 $Z^\dagger H U=\bar\varepsilon H Z$，所以 $X=X^\dagger U$。于是 $X$ 可逆且 $X^\dagger+\bar\varepsilon X=H$，即 $X^{\mathsf T}+\varepsilon X^J=R$。取 $S=X-P$ 即得表示。题给辅助式可直接左右清分母证明：乘以 $L=\varepsilon I+U^{\mathsf T}$ 与 $M=\bar\varepsilon I+U^J$ 后，左边是 $\varepsilon R M+\bar\varepsilon L R$，这与 $LRM$ 相同，因为 $U^{\mathsf T}RU^J=R$。

**b)** (T) 可为每个对角项选 $P_{ii}$ 使 $R_{ii}=P_{ii}+\varepsilon\overline{P_{ii}}$。对每个 $i<j$，取 $P_{ij}=0$、$P_{ji}=R_{ij}$，则由 $R_{ji}=\varepsilon\overline{R_{ij}}$，两非对角项也符合关系。因此所需 $P$ 存在。若 $2$ 可唯一除，$\frac12$ 为中心不变元，可取 $P=\frac12R^{\mathsf T}$。

---
