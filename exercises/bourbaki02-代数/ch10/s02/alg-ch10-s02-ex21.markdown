## 题面

假设环 A 是交换环 k 上的一个交换代数；A 的 k-导子组成的 A-模 $D_{k}(A)$ 于是被等同于 A-模 $\Omega_{A/k}^{1}$ 的对偶，这在 $\Omega_{A/k}$ 上定义了一个 $\Lambda_{\mathbf{A}}(\mathbf{D}_{k}(\mathbf{A}))$ 左模结构（参见 III，第 165 页）。证明公式

$$
\begin{array}{l} \left(\mathbf {X} _ {0} \wedge \dots \wedge \mathbf {X} _ {p}\right) \rfloor d \omega = \sum_ {i = 0} ^ {p} (- 1) ^ {i} \mathbf {X} _ {i} \left(\left(\mathbf {X} _ {0} \wedge \dots \wedge \hat {\mathbf {X}} _ {i} \wedge \dots \wedge \mathbf {X} _ {p}\right) \rfloor \omega\right) \\ \quad + \sum_ {0 \leqslant i <   j \leqslant p} (- 1) ^ {i + j} \left([ \mathbf {X} _ {i}, \mathbf {X} _ {j} ] \wedge \mathbf {X} _ {0} \wedge \dots \wedge \hat {\mathbf {X}} _ {i} \wedge \dots \wedge \hat {\mathbf {X}} _ {r} \wedge \dots \wedge \mathbf {X} _ {p}\right) \rfloor d \omega . \end{array}
$$

其中 $\omega\in\Omega_{\mathbf{A}/k}^{p},\mathbf{X}_{0},\ldots,\mathbf{X}_{p}\in\mathbf{D}_{k}(\mathbf{A})$ ，而字母上的符号 $^{\wedge}$ 表示该字母应被省略。（化归到 $p=1$ 的情形。）

## 解答

右端第二和式中应删去 $i,j$ 两项并作用于 $\omega$。以 $\omega$ 在导子上的交替求值为收缩约定。任一 $p$ 形式都是 $a\,db_1\wedge\cdots\wedge db_p$ 的和，按线性性可取这一形式。第一和式让 $X_i$ 作用于 $a$ 的项，正好是 $da\wedge db_1\wedge\cdots\wedge db_p$ 的行列式展开。

其余项由 $X_i$ 作用于求值行列式中的一个因子 $X_j(b_\ell)$ 得到。固定 $i<j$，把两种求导顺序的项合并。把该因子所在列移到首列后，行列式符号给出 $(-1)^{i+j-1}$，其合并因子为 $X_i X_j(b_\ell)-X_jX_i(b_\ell)=[X_i,X_j](b_\ell)$。这正是把括号置于首位并以余下导子按原序求值的行列式展开。它与第二和式中符号 $(-1)^{i+j}$ 的项抵消。留下的正是 $d\omega$ 的求值，得证。

---
