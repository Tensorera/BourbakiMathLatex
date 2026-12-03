## 题面

设 $n$ 为整数 $\geqslant 1$，并设 $G$ 是一个以加法记号书写的交换群，满足 $nx = 0$ 对所有 $x \in G$ 成立。设 $H$ 是 $G$ 的一个子群，$f$ 是 $H$ 到 $\mathbf{Z} / n\mathbf{Z}$ 的一个同态。

(a) 设 $x \in \mathbf{G}$，并设 $q$ 是 $x$ 在 $\mathbf{G} / \mathbf{H}$ 中的像的阶；于是 $qx \in \mathbf{H}$。证明存在 $\alpha \in \mathbf{Z} / n\mathbf{Z}$ 使得 $q\alpha = f(x)$。由此推出，$f$ 可以扩张到 $\mathbf{G}$ 的由 $\mathbf{H}$ 和 $x$ 生成的子群上。

(b) 证明 $f$ 可以扩张为 $\mathbf{G}$ 到 $\mathbf{Z} / n\mathbf{Z}$ 的一个同态（使用佐恩引理）。

## 解答

**(a)** 题中 $f(x)$ 一般无定义，所需等式是 $q\alpha=f(qx)$。因为 $nx=0$，$q\mid n$。设 $n=qk$，有 $k f(qx)=f(nx)=0$。在 $\mathbf Z/n\mathbf Z$ 中，若 $k$ 倍某元素为零，则该元素的整数代表被 $q$ 整除，因此存在 $\alpha$ 使 $q\alpha=f(qx)$。

定义 $F(h+tx)=f(h)+t\alpha$，其中 $h\in H,t\in\mathbf Z$。若 $h+tx=h'+t'x$，则 $(t-t')x\in H$，故 $t-t'=jq$ 对某个 $j\in\mathbf Z$ 成立。又 $h'-h=j qx$，所以 $f(h')-f(h)=j q\alpha=(t-t')\alpha$，两种定义一致。由公式，$F$ 为同态，并延拓 $f$。

**(b)** 按延拓关系排列所有定义在含 $H$ 的子群上的 $f$ 的延拓。任一链的定义域之并是子群，链中的映射彼此相容，故其并给出上界。由佐恩引理，存在一个极大延拓。若其定义域不为 $G$，可取定义域外的一点，并应用 (a) 得到严格延拓，矛盾。因此定义域为 $G$。

---
