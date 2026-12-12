## 题面

**第 16 题**

**(a)** 设 A 是一个（交换）环，A′ 是一个作为平坦 A-模的交换 A-代数，B 是一个 A-代数。证明：若 B 是一个 Azumaya 代数，则 $B' = A' \otimes_{A} B$ 是一个 Azumaya A′-代数；若假设 $A'$ 是一个忠实平坦 A-模，则其逆为真（参看《代数》第 II 章 §5 第 1 节命题 4 的推论，以及《交换代数》第 I 章 §2 第 9 节命题 10 与 §3 第 6 节命题 12）。

**(b)** 证明 $\mathbf{B} \otimes_{\mathbf{A}} \mathbf{C}$ （两个 Azumaya A-代数 $\mathbf{B}, \mathbf{C}$ 的张量积）是一个 Azumaya A-代数（参看《代数》第 VIII 章 § 7 第 4 节定理 2 的推论 2）。

## 解答

**(a)** 若 $B$ Azumaya，则 $B'=A'\otimes_A B$ 依然有限投射，且忠实平坦性随基变换保持（张量任一非零 $A'$-模时可按 $A$-模计算）。有限投射对偶公式给
$$
A'\otimes_A\operatorname{End}_A(B)\simeq\operatorname{End}_{A'}(B'),
$$
而 $B'^0=A'\otimes_A B^0$。所以包络作用就是原同构的基变换，仍为同构。反之若 $A'$ 忠实平坦且 $B'$ Azumaya，有限生成和有限表示由忠实平坦下降：如第 8 题，先从 $B'$ 的有限生成元取有限张量分子生成 $B$，再对有限自由模到 $B$ 的映射的核作同样论证。平坦与忠实也由张量后检验下降，故 $B$ 有限投射且忠实平坦。上述 End 基变换式适用，原包络作用张量 $A'$ 后同构，故已同构。由第 14 题得到所求。

**(b)** 两个有限投射忠实平坦模的张量仍有限投射忠实平坦。包络代数重排为
$$
(B\otimes_A C)\otimes_A(B\otimes_A C)^0
\simeq (B\otimes_A B^0)\otimes_A(C\otimes_A C^0).
$$
两因子的包络作用为同构。又有限投射模的对偶公式（或局部自由矩阵计算）给
$\operatorname{End}_A(B)\otimes_A\operatorname{End}_A(C)\simeq\operatorname{End}_A(B\otimes_A C)$。
复合同构在纯张量上就是 $B\otimes_A C$ 的包络作用，故它 Azumaya。

---
