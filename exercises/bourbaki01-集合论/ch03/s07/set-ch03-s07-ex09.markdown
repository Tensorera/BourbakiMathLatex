## 题面

设 I 为任意预序集， $(\mathrm{E}_{\alpha})_{\alpha\in\mathbf{I}}$ 为以 I 为指标集的集合族。对每一对指标 $(\alpha,\beta)$ （满足 $\alpha\leqslant\beta$ ），令 $f_{\beta\alpha}$ 为从 $E_{\alpha}$ 到 $E_{\beta}$ 的映射，并假设这些映射满足条件 $(\mathrm{LI}_{\mathbf{I}})$ 和 $(\mathrm{LI}_{\mathbf{II}})$ 。设 G 为族 $(\mathrm{E}_{\alpha})$ 的和所组成的集合，并且（采用第 5 号的记号）设 $R\{x,y\}$ 为 G 的两个元素 x, y 之间的关系“ $\lambda(x)=\alpha\leqslant\lambda(y)=\beta$ 且 $y=f_{\beta\alpha}(x)$ ”。设 $R'$ 是 G 上的等价关系，其图是包含 R 之图的所有等价关系的图中最小的一个（第二章，§6，习题 10）。集合 $E=G/R'$ 称为族 $(\mathrm{E}_{\alpha})$ 关于映射族 $(f_{\beta\alpha})$ 的直接极限，记作 $E=\lim_{\rightarrow}E_{\alpha}$ 。当指标集 I 有向时，证明此定义与第 5 号给出的定义一致。在一般情形下，从 G 到 E 的典范映射在 $E_{\alpha}$ 上的限制，称为从 $E_{\alpha}$ 到 E 的典范映射，记作 $f_{\alpha}$ 。假设对每个 $\alpha\in I$ 给定一个映射 $u_{\alpha}$ （从 $E_{\alpha}$ 到 F 中），使得 $u_{\beta}\circ f_{\beta\alpha}=u_{\alpha}$ （每当 $\alpha\leqslant\beta$ ）；证明存在唯一的从 E 到 F 的映射 u，使得 $u=u_{\alpha}\circ f_{\alpha}$ （对每个 $\alpha\in I$ ）.

## 解答

当 $I$ 有向时，定义 $x\in E_\alpha$ 与 $y\in E_\beta$ 等价，当且仅当存在 $\gamma\ge\alpha,\beta$ 使 $f_{\gamma\alpha}(x)=f_{\gamma\beta}(y)$。这是等价关系，传递性用两个见证指标的共同上界与 (LI II)；它包含 $R$，故包含 $R'$。反过来，每个这样的相等式都给出从 $x$ 到共同像、再从共同像到 $y$ 的两步路径（第二步反向），所以 $xR'y$。因此该等价关系正是 $R'$，这与第 5 号的有向直接极限定义一致。

一般预序下，先在不交和上定义 $v(x)=u_\alpha(x)$（$x\in E_\alpha$）。由所给相容性，若 $xRy$，则 $v(x)=v(y)$，所以 $v$ 的等值等价关系包含 $R'$。故 $v$ 唯一下降为 $u:E\to F$。题末的相容等式按定义域应读为 $u\circ f_\alpha=u_\alpha$；它直接由此构造成立。唯一性也可由各 $f_\alpha(E_\alpha)$ 的并等于 $E$ 看出。

---
