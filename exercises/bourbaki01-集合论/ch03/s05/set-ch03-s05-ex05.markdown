## 题面

\* (a) 设 E 是一个分配格，f 是 E 到交换半群 M（加法记号）的一个映射，使得

$$
f (x) + f (y) = f (\sup (x, y)) + f (\inf (x, y))
$$

对于所有的 $x, y$ （在 $\mathbf{E}$ 中）。证明对每个有限子集 $\mathbf{I}$ （$\mathbf{E}$ 的子集）我们拥有

$$
\begin{array}{r l} f (\sup (I)) + \sum_ {2 n \leqslant \operatorname{Card} (I)} & \left(\sum_ {H \subset I, \operatorname{Card} (H) = 2 n} f (\inf (H))\right) \\ & = \sum_ {2 n + 1 \leqslant \operatorname{Card} (I)} \left(\sum_ {H \subset I, \operatorname{Card} (H) = 2 n + 1} f (\inf (H))\right) \end{array}
$$

（通过对 Card (I) 进行归纳。）*

(b) 特别地，设 A 是一个集合，设 $(\mathbf{B}_i)_{i\in \mathbf{I}}$ 是 A 的有限子集的一个有限族，并设 B 为诸子集 $\mathbf{B}_i$ 的并。对于I的每个子集H，令 $\mathbf{B}_{\mathbf{H}} = \bigcap_{i\in \mathbf{H}}\mathbf{B}_i$ . 证明

$$
\begin{array}{r l} \operatorname{Card} (\mathrm{B}) + \sum_ {2 n \leqslant \operatorname{Card} (\mathrm{I})} & \left(\sum_ {\operatorname{Card} (\mathrm{H}) = 2 n} \operatorname{Card} \left(\mathrm{B} _ {\mathrm{H}}\right)\right) \\ & = \sum_ {2 n + 1 \leqslant \operatorname{Card} (\mathrm{I})} \left(\sum_ {\operatorname{Card} (\mathrm{H}) = 2 n + 1} \operatorname{Card} \left(\mathrm{B} _ {\mathrm{H}}\right)\right). \end{array}
$$

## 解答

**(a)** 只对非空有限指标族求公式，其中偶数项仅取正偶数大小。空族一般没有题式中的上确界，而且即使有最小元，亦须另规定其像为零才可纳入。证明允许同一个格元素被几个指标标记。

对一族 $A=(x_i)$，记 $E_A,O_A$ 分别为所有非空偶数、奇数指标子集的交的像之和，无项的和直接略掉。单项族的式子显然。设已有非空族 $A$，记 $u=\bigvee_i x_i$，再添加 $z$，令 $A'=(x_i\wedge z)_i$。由分配律，$\bigvee A'=u\wedge z$。新族中的偶项是 $E_A+O_{A'}$，奇项是 $O_A+f(z)+E_{A'}$。由两个较短族的归纳公式及题设，有
\[
\begin{aligned}
f(u\vee z)+E_A+O_{A'}
 &=f(u\vee z)+E_A+f(u\wedge z)+E_{A'}\\
 &=f(u)+f(z)+E_A+E_{A'}\\
 &=O_A+f(z)+E_{A'}.
\end{aligned}
\]
这正是所求公式。论证未作减法，因此在交换半群中也成立。

**(b)** 有限子集在并、交下构成分配格，且 $|X|+|Y|=|X\cup Y|+|X\cap Y|$，可取 $f=\operatorname{Card}$ 应用 (a)，恰得各指标交的公式。空族时并为空，数值公式两侧均为零。

---
