## 题面

¶ 格 E 称为分配格，如果它满足以下两个条件：

$$
\begin{array}{l l} \left(\mathbf {D} ^ {\prime}\right) & \sup (x, \inf (y, z)) = \inf (\sup (x, y), \sup (x, z)), \\ \left(\mathbf {D} ^ {\prime \prime}\right) & \inf (x, \sup (y, z)) = \sup (\inf (x, y) \inf (x, z)) \end{array}
$$

对于所有 $x, y, z$ 在 E 中。全序集是分配格。

(a) 证明条件 (D) 和 (D') 各自单独蕴含条件

$$
\begin{array}{l} \text {(D)} \sup (\inf (x, y), \inf (y, z), \inf (z, x)) \\ = \inf (\sup (x, y), \sup (y, z), \sup (z, x)) \\ \text {对 所有 x,y,z 中 E.} \end{array}
$$

(b) 证明条件 (D) 蕴含条件

$$
\text {   若   } x \geqslant z, \text {   则   } \sup (z, \inf (x, y)) = \inf (x, \sup (y, z)).\tag{M}
$$

由此推出(D)蕴含(D')和(D'\,`)，进而三个公理(D)、(D')和(D'\,`)等价（例如，为证明(D)蕴含(D')，取x与(D)两边的最小上界，并利用(M)）。

(c) 证明以下两个条件中的每一个

$$
\begin{array}{r l} \inf (z, \sup (x, y)) & \leqslant \sup (x, \inf (y, z)), \\ \inf (\sup (x, y), \sup (z, \inf (x, y))) & = \sup (\inf (x, y), \inf (y, z), \inf (z, x)) \end{array}
$$

对于所有 $x, y, z$ 在 $\mathbf{E}$ 都是 $\mathbf{E}$ 成为分配格的充分必要条件。（为证明 $(\mathbf{T}')$ 蕴含 $(\mathbf{D}^n)$ ，考虑元素

$$
\inf (z, \sup (x, \inf (y, z))).)
$$

## 解答

用 $\vee,\wedge$ 记上、下确界。全序中它们就是最大值、最小值，比较 $y,z$ 的大小即验证两条分配律。以下证明题中三个条件等价。

**(a)** 先假设交对并分配。于是
$$
(x\vee y)\wedge(y\vee z)=y\vee(x\wedge z),
$$
再与 $z\vee x$ 取交并分配，得
$$
\bigl[y\wedge(z\vee x)\bigr]\vee(x\wedge z)
=(x\wedge y)\vee(y\wedge z)\vee(z\wedge x).
$$
这就是 (D)。另一个分配律以对偶论证推出 (D)，因为 (D) 本身左右交换后是其对偶。题中 (a) 提到分别蕴含 (D) 的两条即 (D') 与 (D'')。

**(b)** 在 (D) 中设 $z\le x$，左边化为 $z\vee(x\wedge y)$，右边化为 $x\wedge(y\vee z)$，即模律 (M)。现在对 (D) 两端与 $x$ 取并。左端化为 $x\vee(y\wedge z)$。令 $u=(x\vee y)\wedge(x\vee z)$，则 $u\ge x$，由 (M)，右端为
$$
x\vee(u\wedge(y\vee z))=u\wedge(x\vee y\vee z)=u.
$$
这给出 (D')；对偶地得 (D'')。

**(c)** 分配格中两条显然成立：第一条可由 $z\wedge(x\vee y)=(z\wedge x)\vee(z\wedge y)$ 得出；第二条将交分配并用吸收律。反之，先设第一条成立。将其应用两次，有
$$
z\wedge(x\vee y)
\le z\wedge(x\vee(y\wedge z))
\le (y\wedge z)\vee(z\wedge x).
$$
第一步是原不等式再与 $z$ 取交，第二步是在其中交换两并项后应用原不等式。一般格中反向不等式总成立，于是得 (D'')。若假定第二条，它的左边大于等于 $z\wedge(x\vee y)$，右边小于等于 $x\vee(y\wedge z)$（另外两项都不超过 $x$），故推出第一条。因此各自都是充要条件。

---
