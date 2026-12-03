## 题面

**第 6 题** ¶

在下面的习题中，(W, S) 表示一个 Coxeter 系统。我们假设 S 是有限的；它的基数称为 (W, S) 的秩。我们把 W 与 $\mathbf{GL}(\mathbf{E})$ 的一个子群借助 $\sigma$ 等同起来（cf.~nos. 3 与 4）。

a) 设 m 是一个整数 ≥ 2 或 +∞。证明 $4 \cos^{2} \frac{\pi}{m} \in Z$ 等价于 $m \in \{2, 3, 4, 6, +\infty\}$。

**b)** 设 $\Gamma$ 是 E 中的一个格，即 E 的一个秩为 dim E 的离散子群。证明：若 $\Gamma$ 在 W 下稳定，则诸整数 $m(s, s')$（对 $s \neq s'$）都属于集合 $\{2, 3, 4, 6, +\infty\}$。（注意 $\operatorname{Tr}(\sigma(w)) \in \mathbf{Z}$ 对所有 $w \in W$ 成立；把这个结果应用于 $w = ss'$，并利用上面的 $a$ )。）

**c)** 假设 $m(s, t) \in \{2, 3, 4, 6, +\infty\}$（对 $s \neq t \in S$）。正实数族 $(x_s)_{s \in S}$ 称为根性的，如果它满足下列条件：

$$
m (s, t) = 3 \Longrightarrow x _ {s} = x _ {t}
$$

$$
m (s, t) = 4 \Longrightarrow x _ {s} = \sqrt {2}. x _ {t} \text { or } x _ {t} = \sqrt {2}. x _ {s}
$$

$$
m (s, t) = 6 \Longrightarrow x _ {s} = \sqrt {3}. x _ {t} \text {or} x _ {t} = \sqrt {3}. x _ {s}.
$$

$$
m (s, t) = + \infty \Longrightarrow x _ {s} = x _ {t} \quad \text { or } x _ {s} = 2 x _ {t} \text { or } x _ {t} = 2 x _ {s}.
$$

若 $(x_{s})_{s\in S}$ 是这样一个族，置 $\alpha_{s} = x_{s}e_{s}$。证明

$$
\sigma_ {s} (\alpha_ {t}) = \alpha_ {t} - n (s, t) \alpha_ {s}, \quad \text { with } n (s, t) \in \mathbf {Z}.
$$

由此推出格 $\Gamma$（以 $(\alpha_s)_{s\in S}$ 为基）在 W 下稳定。

$d)$ 在 $c$ ) 的假设下，再设 $(\mathrm{W},\mathrm{S})$ 的图是一个森林。证明在此情形下至少存在一个根性族 $(x_{s})$。（对 $\operatorname{Card}(S)$ 用归纳法论证；对 $S - \{s_{0}\}$ 应用归纳假设，其中 $s_{0}$ 是 S 的图的一个端点。）

**e)** 在 c) 的假设下，再设 (W, S) 的图是一个回路。设 $n_{4}$（相应地，$n_{6}$）是该图中棱 $\{s, t\}$ 的条数，这些棱的系数 $m(s, t)$ 等于 4（相应地，6）。证明：根性族存在当且仅当 $n_{4}$ 与 $n_{6}$ 都是偶数。若此条件不满足，证明 E 的任何格都不在 W 下稳定（若 $S = \{s_{1}, \ldots, s_{n}\}$，其中 $s_{i}$ 与 $s_{i+1}$ 相连（对 $1 \leqslant i \leqslant n - 1$），且 $s_{n}$ 与 $s_{1}$ 相连，置 $c = s_{1} \ldots s_{n}$，并证明 $\operatorname{Tr}(\sigma(c))$ 不是整数）。

## 解答

---
