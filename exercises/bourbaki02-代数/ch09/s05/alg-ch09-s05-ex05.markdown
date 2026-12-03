## 题面

对任意交错矩阵 $X = (x_{ij})$ （偶数阶 $n = 2m$ ，在交换环上）以及每个指标 $i$ ，证明有 $\operatorname{Pf}(X) = \sum_{j=1}^{n} (-1)^{i+j-1} \operatorname{Pf}(X_{ij}) x_{ij}$ ，其中 $X_{ij}$ 是 $n - 2$ 阶矩阵，它由从 $X$ 删去指标为 $i$ 与 $j$ 的行和列而得到。

## 解答

按 Pfaffian 的匹配定义，将所有匹配按与 $i$ 配对的指标 $j$ 分组。若 $i<j$，把这对按 $(i,j)$ 放到匹配顺序的开头，需要 $i-1+j-2=i+j-3$ 次移位，符号 $(-1)^{i+j-1}$，其余匹配正是 $X_{ij}$ 的 Pfaffian。若 $j<i$，这一对要按 $(j,i)$ 计，乘的是 $x_{ji}=-x_{ij}$，因此用 $x_{ij}$ 时符号相反。故正确的统一展开为
$$
\operatorname{Pf}(X)=
\sum_{j<i}(-1)^{i+j}\,x_{ij}\operatorname{Pf}(X_{ij})
+\sum_{j>i}(-1)^{i+j-1}\,x_{ij}\operatorname{Pf}(X_{ij}).
$$
对角项应省略。原式对 $i=1$ 正确，但一般漏了 $j<i$ 时的负号。已经在 $n=2,i=2$（且 $2\ne0$）时可见：原式给 $x_{21}$，实际 Pfaffian 为 $x_{12}$。

---
