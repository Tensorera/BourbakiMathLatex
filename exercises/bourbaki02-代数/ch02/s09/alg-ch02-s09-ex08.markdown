## 题面

设 E 是域 K 上的左仿射空间，T 为其平移空间。

(a) 为使映射 $f$ （由 $\mathbf{E}$ 到一个左向量空间 $\mathbf{L}$ （在 $\mathbf{K}$ 上））是仿射的，必要且充分条件是

$$
\begin{array}{r l} f (\mathbf {t} + x) - f (x) & = f (\mathbf {t} + y) - f (y) \\ f (\lambda \mathbf {t} + x) - f (x) & = \lambda f (\mathbf {t} + x) - f (x)) \end{array}
$$

对所有 $\lambda\in\mathbf{K},\mathbf{t}\in\mathbf{T},x,y$ （在 E 中）。设 $x\mapsto[x]$ 是 E 到由 E 的元素的形式线性组合所成的向量空间 $\mathrm{K}_{s}^{(\mathbb{E})}$ 中的典范单射，并设 N 是 $\mathrm{K}_{s}^{(\mathbb{E})}$ 的由元素

$$
[ \mathbf {t} + x ] - [ x ] - [ \mathbf {t} + y ] + [ y ]
$$

$$
[ \lambda \mathbf {t} + x ] - [ x ] - \lambda [ \mathbf {t} + x ] + \lambda [ x ]
$$

对 $\lambda \in \mathbf{K}$ , $\mathbf{t} \in \mathbf{T}$ , $x, y$ （在 $\mathbf{E}$ 中）；最后，令 $\mathbf{V}$ 为 $\mathbf{K}_s^{(\mathbf{E})}$ 模 $\mathbf{N}$ 的商空间，并令 $\phi$ 为 $\mathbf{E}$ 到 $\mathbf{V}$ 的映射，它把每个 $x \in \mathbf{E}$ 对应到 $[x]$ 模 $\mathbf{N}$ 的类。则 $\phi$ 是一个仿射映射，并且对每个仿射映射 $f$ （由 $\mathbf{E}$ 到一个左向量空间 $\mathbf{L}$ （在 $\mathbf{K}$ 上）），存在且仅存在一个线性映射 $g$ （由 $\mathbf{V}$ 到 $\mathbf{L}$ ）使得 $f = g \circ \phi$ 。

(b) 设 $\phi_0: \mathbf{T} \to \mathbf{V}$ 是与 $\phi$ 相伴的线性映射，它使得 $\phi(\mathbf{t} + x) - \phi(x) = \phi_0(\mathbf{t})$ 。证明 $\phi$ （从而 $\phi_0$ 也是）是单射（考虑映射 $x \mapsto x - a$ （由 $\mathbf{E}$ 到 $\mathbf{T}$ ，对某个 $a \in \mathbf{E}$ ））；对每个族 $(\lambda_t)_{t \in I}$ （ $\mathbf{K}$ 的元素，具有有限支撑）与每个族 $(x_t)_{t \in I}$ （ $\mathbf{E}$ 的元素），

$$
\sum_ {i} \lambda_ {i} \phi (x _ {i}) = \phi_ {0} \left(\sum_ {i} \lambda_ {i} x _ {i}\right) \quad \text { if } \quad \sum_ {i} \lambda_ {i} = 0
$$

$$
\sum_ {i} \lambda_ {i} \phi (x _ {i}) = \mu \phi_ {0} \left(\sum_ {i} \mu^ {- 1} \lambda_ {i} x _ {i}\right) \quad \text { if } \quad \sum_ {i} \lambda_ {i} = \mu \neq 0.
$$

由此推出 $\phi_{0}(T)$ 是 V 中过 0 的一个超平面，而 $\phi(E)$ 是与 $\phi_{0}(T)$ 平行的一个超平面。

## 解答

**(a)** 题中第二式右侧应读成 $\lambda(f(t+x)-f(x))$。第一式使增量 $D(t)=f(t+x)-f(x)$ 与基点 $x$ 无关。把两个平移连续作出得到 $D(s+t)=D(s)+D(t)$。第二式是 $D(\lambda t)=\lambda D(t)$。所以这两个式子当且仅当增量由一个线性映射给出，也就是 $f$ 仿射。

取模 $N$ 后，$\phi$ 的增量恰满足这两个式子，故仿射。任一仿射 $f$ 在自由空间上唯一延拓为线性映射 $[x]\mapsto f(x)$。两类关系都被该延拓消去，故经过 $V$ 唯一分解。

**(b)** 选 $a\in E$。仿射映射 $x\mapsto x-a$ 分解为 $\phi$ 后的一个线性映射，且它在 $E$ 上单射，所以 $\phi$ 单射。又 $\phi(t+a)-\phi(a)=\phi_0(t)$，所以 $\phi_0$ 单射。由 $\phi(x)=\phi(a)+\phi_0(x-a)$，可得

$$
\sum_i\lambda_i\phi(x_i)
=\mu\phi(a)+\phi_0\left(\sum_i\lambda_i(x_i-a)\right),
\qquad \mu=\sum_i\lambda_i.
$$

若 $\mu=0$，得到第一式。若 $\mu\ne0$，设 $z$ 为权重 $\mu^{-1}\lambda_i$ 的仿射组合，右侧等于 $\mu\phi(z)$。题中第二式的 $\phi_0(z)$ 应为 $\phi(z)$，因为 $z$ 是点而非平移向量。

常值映射 $x\mapsto1$ 的分解给出线性映射 $\ell\colon V\to K$，满足 $\ell(\phi(a))=1$、$\ell(\phi_0(t))=0$。由于 $\phi(E)$ 生成 $V$，上面的恒等式证明 $V=\phi_0(T)\oplus K\phi(a)$，所以 $\phi_0(T)=\ker\ell$ 是超平面，而 $\phi(E)=\phi(a)+\ker\ell$ 是其平行仿射超平面。

---
