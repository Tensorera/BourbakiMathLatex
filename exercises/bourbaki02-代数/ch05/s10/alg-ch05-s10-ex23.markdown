## 题面

设 $k$ 是一个特征为2的域。

a) 设 $A_{1}, \ldots, A_{n}$ 为未定元，K 为域 $k(\mathbf{A}_{1}, \ldots, \mathbf{A}_{n})$ ，E 为多项式 $P = X^{n} + A_{1}X^{n-1} + \cdots + A_{n} \in K[X]$ 的一个分裂域，且 $X_{1}, \ldots, X_{n}$ 为 P 在 E 中的根，因此 $E = k(X_{1}, \ldots, X_{n})$ （V，第 21 页）。我们将 E/K 的伽罗瓦群与对称群 $S_{n}$ （通过变量 $X_{1}, \ldots, X_{n}$ 的置换而作用）等同起来（V，第 59 页）。设

$$
\beta \left(\mathrm{X} _ {1}, \dots , \mathrm{X} _ {n}\right) = \sum_ {i <   j} \mathrm{X} _ {i} / \left(\mathrm{X} _ {i} + \mathrm{X} _ {j}\right) \in \mathrm{E} \text { and } \mathrm{C} \left(\mathrm{A} _ {1}, \dots , \mathrm{A} _ {n}\right) = \sum_ {i <   j} \left(\mathrm{X} _ {i} \mathrm{X} _ {j}\right) / \left(\mathrm{X} _ {i} ^ {2} + \mathrm{X} _ {j} ^ {2}\right) \in \mathrm{K}.
$$

则 $\beta \notin K$ 且

$$
\boldsymbol {\beta} ^ {2} + \boldsymbol {\beta} + \mathbf {C} = 0.
$$

我们有 $\sigma(\beta) = \beta$ （对 $\sigma \in \mathfrak{A}_n$ ），且 $\sigma(\beta) = \beta + 1$ （对 $\sigma \in \mathfrak{S}_n - \mathfrak{A}_n$ ）。由此推出 $K(\beta)$ 是 $E/K$ 的唯一的二次子扩张.

b) 设 $D \in Z[T_{1}, \ldots, T_{n}]$ 为多项式 $X^{n} + T_{1}X^{n-1} + \cdots + T_{n}$ 的判别式。证明存在 Q, R， $S \in Z[T_{1}, \ldots, T_{n}]$ ，满足

$$
\mathbf {D} = \mathbf {Q} ^ {2} - 4 \mathbf {R} + 8 \mathbf {S}
$$

且

$$
\mathrm{C} = \mathrm{C} (\mathrm{A} _ {1}, \dots , \mathrm{A} _ {n}) = \frac {\mathrm{R} (\mathrm{A} _ {1} , \dots , \mathrm{A} _ {n})}{\mathrm{Q} ^ {2} (\mathrm{A} _ {1} , \dots , \mathrm{A} _ {n})} = \frac {\mathrm{R} (\mathrm{A} _ {1} , \dots , \mathrm{A} _ {n})}{\mathrm{D} (\mathrm{A} _ {1} , \dots , \mathrm{A} _ {n})}.
$$

对于 $\mathbf{Z}[T_1, \ldots, T_n]$ 的元素 U, V, W 的每一个满足 $D = U^2 - 4V + 8W$ 的三元组，存在 $M \in \mathbf{Z}[A_1, \ldots, A_n]$ 使得

$$
C = \frac {V (A _ {1} , \dots , A _ {n})}{D (A _ {1} , \dots , A _ {n})} + \left(\frac {M}{D (A _ {1} , \dots , A _ {n})}\right) ^ {2} + \frac {M}{D (A _ {1} , \dots , A _ {n})}.
$$

c) 设 $f = X^{n} + a_{1}X^{n-1} + \cdots + a_{n}$ 是 k[X] 的一个可分多项式，且 G 是一个分裂扩张的伽罗瓦群。证明 $(a_{1}, \ldots, a_{n})$ 在 C 中是可代入的，并且以下条件等价

(i) $G$ 的每个元素诱导 $f$ 的根的一个偶置换;

(ii) 存在 $\alpha \in k$ 使得 $C(a_{1},\ldots ,a_{n}) = \alpha^{2} + \alpha$ .

\* $d$ ) 今后假设 $k$ 是有限的，并任意选取 $\mathbf{Z}[T_1, \ldots, T_n]$ 的元素 U、V、W 以满足 $b$ ) 中所述的条件.

证明 $c$ ) 的 (i) 和 (ii) 与以下条件等价：

(iii)

$$
\operatorname{Tr} _ {k / \mathbf {F} _ {2}} (\mathbf {C}) = 0;
$$

(iv)

$$
\mathrm{Tr} _ {k / \mathbf {F} _ {2}} \left(\frac {\mathbf {V} (a _ {1} , \dots , a _ {n})}{\mathbf {D} (a _ {1} , \dots , a _ {n})}\right) = 0.
$$

(v) $f$ 的不可约因子的个数与 $n$ 模 2 同余（使用 V，第 165 页，习题 22）。\*

## 解答

**(a)** 设 $n\ge2$。相邻对换交换 $\beta$ 中恰好一个被反向取序的有序对，其余项配对保持总和。对该有序对，变化量为 $(X_i+X_j)/(X_i+X_j)=1$，所以一般置换的变化量就是其奇偶类。因而 $\beta\notin K$。在特征二下逐项平方与求和，得
$$
\beta^2+\beta=\sum_{i<j}\frac{X_iX_j}{(X_i+X_j)^2}=C.
$$
这个和对称，故在 $K$ 中。$\beta$ 的稳定子恰为 $A_n$，因此 $K(\beta)$ 二次。$S_n$ 的所有对换共轭且生成全群，故到二阶群的唯一非平凡同态是符号，给出唯一二次子域。若 $n=1$，$\beta=0$，二次扩张的断言须排除。

**(b)** 在整系数对称多项式中，令 $Q=\prod_{i<j}(X_i+X_j)$，令 $R$ 为
$$
\sum_{i<j} X_i X_j \prod_{(h,k)\ne(i,j),\,h<k}(X_h+X_k)^2 .
$$
展开 $D=\prod_{i<j}((X_i+X_j)^2-4X_iX_j)$，零次及一次选取给出 $Q^2-4R$，其余项均被 $8$ 整除，商仍对称。对称多项式基本定理将 $Q,R,S$ 表为带符号的初等对称量 $T_i$ 的整数系数多项式，得 $D=Q^2-4R+8S$。在特征二有 $D=Q^2$，且分式的通分分子就是 $R$，故 $C=R/D$。

若另有 $D=U^2-4V+8W$，模 $2$ 后平方相等，在整环 $\mathbb F_2[T_i]$ 中有 $U=Q$。所以在整系数中 $U=Q+2L$。展开并除以 $4$，再模 $2$，得 $V-R=QL+L^2$。取 $M=QL$，模 $2$ 后利用 $D=Q^2$ 即有
$$
(V-R)/D=(M/D)^2+M/D.
$$
代入 $A_i$ 就是所求公式。

**(c)** 可分性使判别式非零，所以上述分式可代入。对实际根重复 (a) 的置换计算，全部 Galois 元素为偶等价于 $\beta$ 固定，即 $\beta\in k$。它满足 $Z^2+Z+C=0$。若该式有一个 $k$ 中的根 $\alpha$，其两根为 $\alpha,\alpha+1$，故 $\beta\in k$；反向取 $\alpha=\beta$。

**(d)** 有限域上 $z\mapsto z^2+z$ 的核为 $\mathbb F_2$，像有 $|k|/2$ 个元素。迹对此像为零，迹映射又非零（其多项式次数小于 $|k|$），故像正是迹零超平面。这证明 (ii) 与 (iii) 等价。(b) 的两项差是一个 $z^2+z$，故 (iii) 与 (iv) 等价。最后实际分裂域的 Galois 群由 Frobenius 生成，其在根上的轮换对应各不可约因子，长度为各因子次数。若因子数为 $r$，其符号为 $(-1)^{n-r}$，故 (i) 与 (v) 等价。

---
