## 题面

设A、B为两个集合，令 $\Gamma$ 为A与B之间的一个对应，并令 $\Gamma'$ 为B与A之间的一个对应。证明如果 $\Gamma'(\Gamma(x)) = \{x\}$ 对于所有 $x \in A$ 并且如果 $\Gamma(\Gamma'(y)) = \{y\}$ 对于所有 $y \in B$ ，那么 $\Gamma$ 是A到B的双射，并且 $\Gamma'$ 是逆映射。

## 解答

两个恒等式先表明每个 $\Gamma(x)$ 和 $\Gamma'(y)$ 都非空。若 $y\in\Gamma(x)$，则非空集 $\Gamma'(y)$ 包含于 $\Gamma'(\Gamma(x))=\{x\}$，所以 $\Gamma'(y)=\{x\}$。再由 $\Gamma(\Gamma'(y))=\{y\}$ 得 $\Gamma(x)=\{y\}$。因此 $\Gamma$ 是一个处处定义的函数，且 $\Gamma'$ 在其值上给回原像。对任意 $y\in B$，可取 $x\in\Gamma'(y)$，此时 $\Gamma(x)\subset\{y\}$ 且非空，证明满射并说明 $\Gamma'$ 正是逆映射。

---
