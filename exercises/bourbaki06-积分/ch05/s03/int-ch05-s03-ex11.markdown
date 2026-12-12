## 题面

设 $t \mapsto \lambda_t$ 是一个 $\mu$ -适宜映射（$T$ 到 $\mathcal{M}_+(X)$ 中的映射），满足下列条件：对每个紧子集 $K$ （$T$ 的子集），存在紧子集 $L_K$ （$X$ 的子集），使得 $\operatorname{Supp}(\lambda_t) \subset L_K$ （对所有 $t \in K$ ）。

**a)** 证明：对每个函数 $f \geqslant 0$ （定义在 $X$ 上），

$$
\int^ {\bullet} f (x) d \nu (x) \geqslant \int^ {\bullet} d \mu (t) \int^ {*} f (x) d \lambda_ {t} (x)
$$

（利用命题 3 a)）。

**b)** 若 $f \geqslant 0$ 是局部 $\nu$ -可忽略的，则由这样的 $t \in \mathbb{T}$ 组成之集——使 $f$ 不是局部 $\lambda_t$ -可忽略的——是局部 $\mu$ -可忽略的。

**c)** 若 $f$ 是一个 $\nu$ -可测映射（$X$ 到一个拓扑空间 $X$ 中的映射），则由这样的 $t \in T$ 组成之集——使 $f$ 不是 $\lambda_t$ -可测的——是局部 $\mu$ -可忽略的。

**d)** 对每个 $\nu$ -可测函数 $f \geqslant 0$ ，映射 $t \mapsto \int^{*} f d\lambda_{t}$ 是 $\mu$ -可测的，且

$$
\int^ {\bullet} f (x) d \nu (x) = \int^ {\bullet} d \mu (t) \int^ {*} f (x) d \lambda_ {t} (x).
$$

**e)** 设 $\mathbf{f}$ 是定义在 $X$ 上、取值于一个 Banach 空间或 $\overline{\mathbf{R}}$ 中的本质 $\nu$ -可积函数。证明：由这样的 $t \in T$ 组成之集——使 $\mathbf{f}$ 不是 $\lambda_t$ -可积的——是局部 $\mu$ -可忽略的，函数 $t \mapsto \int \mathbf{f}(x) d\lambda_t(x)$ （对 $\mu$ 局部几乎处处有定义）是本质 $\mu$ -可积的，且

$$
\int \mathbf {f} (x) d \nu (x) = \int d \mu (t) \int \mathbf {f} (x) d \lambda_ {t} (x).
$$

## 解答

对每个紧 \(K\subset T\)，令 \(\mu_K=1_K\cdot\mu\)，\(\nu_K=\int\lambda_t\,d\mu_K(t)\)。由适宜性定义，核对 \(\mu_K\) 仍适宜，且 \(\nu_K\le\nu\)。对支撑不交 \(L_K\) 的测试函数，\(\nu_K\) 的积分为零，所以 \(\nu_K\) 支撑在 \(L_K\)，因而为有限测度。另取 \(K=\{t\}\)，知每个 \(\lambda_t\) 本身有紧支撑，故普通和本质上积分对它均相同。

**(a)** 对 \(\mu_K,\nu_K\) 用命题 3(a)，得到
\[
 \nu^\bullet(f)\ \ge\ \nu_K^\bullet(f)=\nu_K^*(f)
 \ \ge\ \mu_K^\bullet(t\mapsto\lambda_t^*(f)).
\]
对全部 \(K\) 取上确界，\(\mu=\sup_K\mu_K\)，由 §1 命题 11 得所求。

**(b)** 若 \(f\) 局部 \(\nu\)-可忽略，则 \(\nu^\bullet(f)=0\)。由 (a)，\(t\mapsto\lambda_t^*(f)\) 的本质上积分为零，故其非零点集局部 \(\mu\)-可忽略。因各 \(\lambda_t\) 有界，\(\lambda_t^*(f)=0\) 当且仅当 \(f\) 局部 \(\lambda_t\)-可忽略，得到所求。

**(c)** 给定紧 \(K\)，\(f\) 对 \(\nu_K\) 可测，因为 \(\nu_K\le\nu\)。在有界 \(\nu_K\) 下，\(f\) 的定义域必适度，故命题 4(a) 给出不可测的参数集局部 \(\mu_K\)-可忽略。它与 \(K\) 的交因此对 \(\mu\) 可忽略。对每个 \(K\) 都如此，得局部可忽略。

**(d)** 用命题 5(a) 于 \(\nu_K\)（其适度）知 \(h(t)=\lambda_t^\bullet(f)\) 对每个 \(\mu_K\) 可测且 \(\nu_K^\bullet(f)=\mu_K^\bullet(h)\)。因此 \(h\) 对 \(\mu\) 可测。又 \(\nu=\sup_K\nu_K\)，由定义在非负紧支撑测试函数上取上确界可见。于是由 §1 命题 11，
\[
 \nu^\bullet(f)=\sup_K\nu_K^\bullet(f)
              =\sup_K\mu_K^\bullet(h)=\mu^\bullet(h).
\]
而 \(h=\lambda_\bullet^*(f)\) 如开头所证，即得所求。

**(e)** 取 \(\nu\)-可积的代表 \(\mathbf g\)，与 \(\mathbf f\) 局部 \(\nu\)-几乎处处相等。对代表使用本节定理 1(a)，得到参数异常集局部 \(\mu\)-可忽略，内积分为本质 \(\mu\)-可积，并有迭代公式。对 \(\{\mathbf f\ne\mathbf g\}\) 的示性函数应用 (b)，知在另一个局部 \(\mu\)-可忽略集之外，二者局部 \(\lambda_t\)-几乎处处相等。因 \(\lambda_t\) 有限，这也是通常几乎处处相等。故对 \(\mathbf g\) 所有结论都传递到 \(\mathbf f\)。

---
