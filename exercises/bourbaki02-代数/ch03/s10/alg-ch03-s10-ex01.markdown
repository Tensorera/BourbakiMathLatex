## 题面

若 A 和 B 是 K-代数， $\alpha$ 和 $\beta$ 是从 A 到 B 中的两个 K-同态，则 A 到 B 中的一个 $(\alpha, \beta)$ -导子是指满足关系式

$$
d (x y) = (d x) \alpha (y) + \beta (x) (d y) \quad \text { for } \quad x, y \quad \text { in } \quad A,
$$

换言之，即定义 1（第 2 号）意义下的导子，其中 $\mathbf{A} = \mathbf{A}' = \mathbf{A}''$ , $\mathbf{B} = \mathbf{B}' = \mathbf{B}''$ , $d = d' = d''$ , $\mu: \mathbf{A} \times \mathbf{A} \to \mathbf{A}$ 是乘法， $\lambda_1: \mathbf{B} \times \mathbf{A} \to \mathbf{B}$ 是 K-双线性映射 $(z, x) \mapsto z\alpha(x)$ ，而 $\lambda_2: \mathbf{A} \times \mathbf{B} \to \mathbf{B}$ 是 K-双线性映射 $(x, z) \mapsto \beta(x)z$ 。

从此以后，设 A 和 B 为交换域，且 $\alpha \neq \beta$ 。证明此时存在一个元素 $b \in \mathbf{B}$ ，使得 $d$ 是 $(\alpha, \beta)$ -导子 $x \mapsto b\alpha(x) - \beta(x)b$ 。（可以假设 $d \neq 0$ 。首先证明 $d$ 的核 N 是由 $x \in \mathbf{A}$ （满足 $\alpha(x) = \beta(x)$ ）组成的集合，然后证明对于 $x \notin \mathbf{N}$ ，元素 $b = d(x)/( \alpha(x) - \beta(x))$ 与 $x$ 的选取无关。）

## 解答

在交换域中比较 $d(xy)$ 与 $d(yx)$，得
$$
d(x)(\alpha(y)-\beta(y))=d(y)(\alpha(x)-\beta(x)).
$$
选 $y$ 使 $\alpha(y)\ne\beta(y)$，令 $b=d(y)/(\alpha(y)-\beta(y))$，立即有 $d(x)=b(\alpha(x)-\beta(x))$。若 $d\ne0$，则 $b\ne0$，于是其核恰为两个同态取值相同的元素。反过来，对任意 $b$，两同态的乘法性直接给出所要求的导子等式。

---
