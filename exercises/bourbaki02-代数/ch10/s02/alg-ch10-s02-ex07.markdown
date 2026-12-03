## 题面

设 C 与 C' 是两个复形， $s_{1}(\text{resp. } s')$ 为 C（相应地，C'）的一个分裂， $u : C' \to C$ 为一个复形的态射。我们定义 Con(u) 的一个 A-自同态 $\sigma$ ，其分次次数为 -1，通过设定

$$
\sigma (y ^ {\prime}, x) = \left(- s ^ {\prime} (y ^ {\prime}), s (x) - s u s ^ {\prime} (y ^ {\prime})\right).
$$

证明为了使 $\sigma$ 成为 Con $(u)$ 的一个分裂，必要且充分的条件是我们有 H(u) = 0。

## 解答

锥的微分为 $D(y',x)=(-d'y',dx-u y')$。题中 $\sigma$ 由公式可见次数为 $+1$。用 $dsd=d$ 和 $d's'd'=d'$ 直接计算，
$$
(D\sigma D-D)(y',x)=\bigl(0,(1-ds)u(1-s'd')y'\bigr).
$$
其中 $1-s'd'$ 投影到 $Z(C')$，而 $1-ds$ 的核为 $B(C)$。因此 $D\sigma D=D$ 等价于 $u(Z(C'))\subset B(C)$，即 $H(u)=0$。

---
