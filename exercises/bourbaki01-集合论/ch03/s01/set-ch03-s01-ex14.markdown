## 题面

设 A 和 B 是两个集合，并设 R 是 $A \times B$ 的任意子集。对于 A 的每个子集 X（相应地，B 的每个子集 Y），设 $\rho(X)$ （相应地， $\sigma(Y)$ ）表示所有使得 $(x, y) \in R$ 对于所有 $x \in A$ （相应地， $(x, y) \in R$ 对于所有 $y \in B$ ）成立的 $y \in B$ （相应地， $x \in A$ ）所组成的集合。证明 $\rho$ 和 $\sigma$ 是递减映射，并且映射 $X \to \sigma(\rho(X))$ 和 $Y \to \rho(\sigma(Y))$ 是 $\mathfrak{P}(A)$ 和 $\mathfrak{P}(B)$ 中的闭包（练习13）（分别按包含关系排序）。

## 解答

题面定义中的量词应为“所有 $x\in X$”以及“所有 $y\in Y$”。否则 $\rho,\sigma$ 都是常值映射，复合一般没有膨胀性。例如取 $A,B$ 各为单点，$R=\varnothing$，则两映射都恒取空集，复合不可能是闭包。

用改正后的定义，增加 $X$ 或 $Y$ 只会增加所要求的条件，故 $\rho,\sigma$ 都递减，且有等价式
$$
Y\subseteq\rho(X)\quad\Longleftrightarrow\quad
X\times Y\subseteq R\quad\Longleftrightarrow\quad X\subseteq\sigma(Y).
$$
取 $Y=\rho(X)$ 及对偶情形，得 $X\subseteq\sigma\rho(X)$、$Y\subseteq\rho\sigma(Y)$。两次递减的复合递增。对 $X\subseteq\sigma\rho(X)$ 用 $\rho$，并与 $Y=\rho(X)$ 时的另一个包含相结合，得到 $\rho\sigma\rho(X)=\rho(X)$。同理 $\sigma\rho\sigma(Y)=\sigma(Y)$。于是两复合均幂等，正是两个闭包。

---
