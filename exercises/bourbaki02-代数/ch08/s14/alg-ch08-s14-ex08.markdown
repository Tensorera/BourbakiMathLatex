## 题面

设 A 是一个交换环，S 是一个 A-代数；假设 S 是一个投射的、忠实的且有限生成的 A-模。用 E 表示 A-代数 $S \otimes_{A} S^{o}$。

a) 证明下列条件等价：

(i) (E, A)-双模 S 是可逆的。

(ii) A-代数 S 是中心的，且 E-模 S 是投射的。

(iii) 典范同态 $E \longrightarrow \operatorname{End}_{\mathrm{A}}(\mathrm{S})$ 是双射的。

(iv) 对 A 的每个极大理想 m，A/m-代数 S/mS 是中心单的。（由 VIII, 第 101 页的定理 1 与 VIII, 第 100 页的推论 2 推出 (i)、(ii) 与 (iii) 的等价性，并由 VIII, 第 252 页的定理 1 与习题 7 推出 (iii) 与 (iv) 的等价性。）

当这些条件满足时，我们说 $S$ 是 $A$ 上的一个 Azumaya 代数。

b) 若 S 与 T 是 A 上的 Azumaya 代数，则 A-代数 $S \otimes_{A} T$ 也是。

c) 设 B 是一个交换 A-代数；若 S 是 A 上的一个 Azumaya 代数，则 B-代数 $S_{(B)}$ 是一个 Azumaya 代数。若 B-代数 $S_{(B)}$ 是一个 Azumaya 代数且 B 是一个忠实的且投射的（$^{*}$或忠实平坦的$_{*}$）A-代数，则 S 是一个 Azumaya A-代数（应用习题 7, d)）。

## 解答

**(a)** 记 $\phi:E=S\otimes_A S^\circ\to\operatorname{End}_A(S)$ 为左右乘同态。由第 7 题 (d)，$S$ 是有限生成投射 $A$ 模且含有 $A$ 作为直和因子，所以是 $A$ 模的一个生成元。Morita 定理说明 $(\operatorname{End}_A(S),A)$ 双模 $S$ 可逆，故 (iii) 推出 (i)。反过来，可逆双模识别左右的自同态环，所以 (i) 推出 (iii)，并且使 $S$ 为投射 $E$ 模，且 $\operatorname{End}_E(S)\simeq A$。因 $\operatorname{End}_E(S)$ 由 $S$ 的中心通过在 $1$ 取值给出，这也证明 (i) 推出 (ii)。

(iii) 与 (iv) 的等价可逐纤维检验。$E$ 与 $\operatorname{End}_A(S)$ 都是有限生成投射 $A$ 模，而且后者的构造与取纤维交换。由第 7 题 (b)，$\phi$ 是同构当且仅当每个极大理想的纤维映射为同构。域上有限维代数的左右乘映射为同构，当且仅当该代数中央单（A.VIII.252 定理 1），这给出所需等价。

最后说明 (ii) 推出 (iv)。考虑 $E$ 线性满射 $\mu:E\to S$，$\mu(a\otimes b^\circ)=ab$。由 $S$ 的 $E$ 投射性取截面，令 $e=\sum_i x_i\otimes y_i^\circ$ 为 $1$ 的像。则 $\sum_i x_i y_i=1$，且
$$
(s\otimes1)e=(1\otimes s^\circ)e\qquad(s\in S).
$$
于是 $P(t)=\sum_i x_i t y_i$ 的像在中心，且它固定中心。这是到中心 $A$ 的投影。模去任一极大理想后，上述恒等式仍成立，同样的公式仍为到纤维代数中心的投影。而原投影的像为 $A$，故纤维中心恰为 $A/\mathfrak m$。又该 $e$ 使每个纤维模的子模都能分裂：先选一个底域线性投影 $q$ 到子模，再用 $\overline q(v)=\sum_i x_i q(y_i v)$ 平均，所得投影由上式成为代数线性的。因此每个纤维都半单，且中心为域，所以中央单。四条件遂等价。

**(b)** $S\otimes_A T$ 有限生成投射，其极大理想纤维为两个非零中央单代数的张量积，仍为中央单代数。故每个纤维都非零，由有限投射性这也保证忠实（局部化后是正秩自由模）。应用 (iv) 即得它是 Azumaya 代数。

**(c)** 若 $S$ 为 Azumaya，沿 $A\to B$ 张量 (iii) 的同构即可。因为 $S$ 为有限投射，$\operatorname{End}$ 与此基变换相容。$S_{(B)}$ 仍有限投射且含有 $B$ 作为直因子，故忠实。若反过来 $S_{(B)}$ 为 Azumaya，$\phi$ 扩标量到 $B$ 后为同构。$B$ 忠实平坦时，这可反映回 $A$。若 $B$ 是忠实投射 $A$ 代数，也可用同一个论证：对每个极大理想 $\mathfrak m$，$B_\mathfrak m\ne0$，否则某个 $s\notin\mathfrak m$ 消灭单位，从而消灭 $B$；又局部环上的投射模是自由模，故 $B_\mathfrak m/\mathfrak mB_\mathfrak m\ne0$。于是这个平坦 $A$ 模的每个极大理想纤维非零，所以忠实平坦（若 $B$ 还有限生成，也可直接用第 7 题 (d)）。因此两种假设下均可降下 $\phi$ 的同构，由 (iii) 得结论。

---
