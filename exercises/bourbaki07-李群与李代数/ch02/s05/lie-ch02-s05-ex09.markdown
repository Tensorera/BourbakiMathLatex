## 题面

**第 9 题** ¶

在下列习题中，假设 §5 的假设和记号成立。F 表示自由群 $\mathrm{F}(\mathbf{X})$，g 表示从 F 到 Magnus 群 $\Gamma(\mathbf{X})$ 的唯一同态，满足 $g(x)=1+x$ 对所有 $x\in X$ 成立（参见~定理 1）。

令 X 是含两个元素 \{x, y\} 的集合。

**(a)** 证明存在一个序列 $w_{2}, w_{3}, \ldots$，其元素属于 $\mathbf{F}$，且 $w_{i} \in \mathbb{C}^{i}\mathbb{F}$ 对所有 $i$ 都成立，并且

$$
(x y) ^ {n} \equiv x ^ {n} y ^ {n} w _ {2} ^ {\binom {n} {2}} \dots w _ {i} ^ {\binom {n} {i}} \mod \mathrm{C} ^ {i + 1} \mathrm{F}
$$

对所有 $n \in \mathbf{Z}$ 和所有 $i \geqslant 1$ 均成立。（将习题 8（$d$）应用于序列 $x^{-n}(xy)^n$。）证明 $w_2 = y^{-1}(y^{-1}, x^{-1})y \equiv (x, y)^{-1} \mod \mathrm{C}^3\mathrm{F}$。

**(b)** 设 G 是类 $\leqslant c$ 的幂零群，且 x、y 属于 G。由上文推出下列公式（“Hall 公式”）：

$$
(x y) ^ {n} = x ^ {n} y ^ {n} \prod_ {i = 2} ^ {c} w _ {i} (x, y) ^ {\binom {n} {i}}.
$$

**(c)** 令 $p$ 为素数。证明存在 $u_{i} \in \mathbf{C}^{i}\mathbf{F}$（ $2 \leqslant i \leqslant p - 1$ ）以及 $w \in \mathbf{C}^{p}\mathbf{F}$，使得

$$
(x y) ^ {p} = x ^ {p} y ^ {p} u _ {2} ^ {p} \dots u _ {p - 1} ^ {p} w.
$$

（使用 (a)，注意 $\binom{p}{i}$ 被 $p$ 整除，只要 $1 < i < p$。）令 $\bar{w}$ 为 $w$ 在 $\mathrm{gr}_p(\mathsf{F}) = \mathrm{L}_{\mathbf{Z}}^p (\mathbf{X})$ 中的像，令 $\bar{w}_p$ 为 $\bar{w}$ 在 $\mathrm{L}_{\mathbf{F}_p}^p (\mathbf{X})$ 中的像。证明 $\bar{w}_p = \Lambda_p(x,y)$，参见~第一章，§ 1，习题 19。（将 F 通过同态 $g$ 延拓到 $\tilde{\mathbf{A}}(\mathbf{X})$，并比较次数为 $p$ 的 $g((xy)^p)$ 与 $g(x^p y^p u_2^p \ldots u_{p-1}^p w)$ 中的项。）前者等于 $(x + y)^p$，后者模 $p$ 同余于 $x^p + y^p + \bar{w}_p$。故结论成立。）

证明存在 $a \in \mathbf{C}^2\mathbf{F}$ 以及 $w' \in \mathbf{C}^p\mathbf{F}$，使得

$$
(x y a) ^ {p} = x ^ {p} y ^ {p} w ^ {\prime}.
$$

（使用上式计算 $(xy)^p$。）由此推出，类为 $p$ 的幂零群中，$p$ 次幂构成一个子群。

**(d)** 证明存在一个序列 $v_{3}, v_{4}, \ldots$，其元素属于 $\mathbf{F}$，且 $v_{i} \in \mathbf{C}^{i}\mathbf{F}$ 对所有 $i$ 都成立，并且

$$
(x ^ {n}, y) \equiv (x, y) ^ {n} v _ {3} ^ {\binom {n} {2}} \dots v _ {i + 1} ^ {\binom {n} {i}} \mod \mathrm{C} ^ {i + 2} \mathrm{F}
$$

对所有 $n \in \mathbf{N}$ 和所有 $i \geqslant 1$ 均成立。（将习题 8(f) 应用于 $(x^n, y)$ 的序列。）

推出，若 $p$ 为素数，则存在 $t_i \in \mathrm{C}^i\mathrm{F}$（ $3 \leqslant i \leqslant p$）以及 $z \in \mathrm{C}^{p+1}\mathrm{F}$，使得

$$
(x ^ {p}, y) = (x, y) ^ {p} t _ {3} ^ {p} \dots t _ {p} ^ {p} z.
$$

证明 $\bar{z}_p$ 是 $z$ 在 $\mathrm{L}_{\mathbf{F}_p}^{p + 1}(\mathbf{X})$ 中的像，且等于 (ad $x)^p (y)$。（方法同 $(c).)$

## 解答

---
