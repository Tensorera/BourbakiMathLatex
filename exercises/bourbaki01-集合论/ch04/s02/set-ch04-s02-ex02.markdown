## 题面

让S是一个符号阶梯型，作用于 $n + m$ 字母（练习1）。令 $\Sigma$ 是结构的一个种类，具有 $x_{1}, \ldots, x_{n}$ 作为主基集，并且 $A_{1}, \ldots, A_{m}$ 作为辅助基集，其典型特征形式为 $s \in \mathfrak{P}(S(x_{1}, \ldots, x_{n}, A_{1}, \ldots, A_{m}))$ 。证明我们可以如下为这类结构定义一个 $\sigma$ -态射的概念：给定 n 个集合 $E_{1}, \ldots, E_{n}$ 赋予一个U结构的 $\Sigma$，n个集合 $E_{1}^{\prime}, \ldots, E_{n}^{\prime}$ 赋予一个结构 $U^{\prime}$ 的物种 $\Sigma$ ，以及映射 $f_{i}: E_{i} \to E_{i}^{\prime} (1 \leqslant i \leqslant n)$ ，那么 $(f_{1}, \ldots, f_{n})$ 被称为 $\sigma$ -态射，如果映射 $f_{i}$ 满足以下条件：

(i) 如果 S 是协变阶梯类型，则

$$
\{f _ {1}, \dots , f _ {n}, I _ {1}, \dots , I _ {m} \} ^ {S} \langle U \rangle \subset U ^ {\prime}.
$$

(ii) 如果 $S$ 是一个逆变阶梯类型，则

$$
\left\{f _ {1}, \dots , f _ {n}, I _ {1}, \dots , I _ {m} \right\} ^ {S} \langle U ^ {\prime} \rangle \subset U.
$$

证明通过适当地指定方差，我们可以以这种方式获得序结构、代数结构和拓扑结构的态射定义。

## 解答

令 $F_S(f)$ 表示把主基集映射和辅助基集恒等映射一起代入所得的扩张。恒等扩张为恒等；协变时
$F_S(gf)(U)=F_S(g)(F_S(f)(U))\subset F_S(g)(U')\subset U''$。
逆变时同样有
$F_S(gf)(U'')=F_S(f)(F_S(g)(U''))\subset F_S(f)(U')\subset U$。
若 $f$ 是结构的迁移双射，习题 1 的末结论给协变方向的 $F_S(f)(U)=U'$，或逆变方向的 $F_S(f)(U')=U$。这些验证了态射的各条要求。所有分量均为双射且正反两个方向均为态射时，两包含合为等号，因此恢复结构同构。

偏序可编码为 $E\times E$ 的子集，取乘积的协变扩张，包含条件就是保序。代数结构的运算用图编码，$r$ 元运算图置于 $E^r\times E$ 内；其协变包含条件等价于 $f(\omega(a_1,\ldots,a_r))=\omega'(f(a_1),\ldots,f(a_r))$；常元取单点图，带系数运算添上固定辅助坐标。多个图可用辅助标签和多个分量编码，逐分量实施这一条件。拓扑 $\mathcal V$ 是 $\mathfrak P(E)$ 的子集，令内层幂集逆变，则条件为 $f^{-1}(V')\in\mathcal V$ 对每个 $V'\in\mathcal V'$ 成立，即连续性。

---
