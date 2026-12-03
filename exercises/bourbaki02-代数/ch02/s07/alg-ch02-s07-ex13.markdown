## 题面

设 E、F、G 为三个向量空间，且 $u: \mathbf{E} \to \mathbf{F}$ , $v: \mathbf{F} \to \mathbf{G}$ 为两个线性映射。

(a) 证明存在将 E 分解为 $\operatorname{Ker}(u)$ 与两个子空间 M, N 的直和，使得 $\operatorname{Ker}(v \circ u) = \mathbf{M} \oplus \operatorname{Ker}(u)$ 和

$$
\operatorname{Im} (v \circ u) = v (u (\mathbf {N})).
$$

(b) $\dim(\operatorname{Ker}(u)) \leqslant \dim(\operatorname{Ker}(v \circ u)) \leqslant \dim(\operatorname{Ker}(u)) + \dim(\operatorname{Ker}(v))$ ；若 $\operatorname{Ker}(u)$ 和 $\operatorname{Ker}(v)$ 是有限维的，证明 $\dim(\operatorname{Ker}(v \circ u))$ 可以取满足上述不等式的每一个整数值。

(c) 以下等式成立：

$$
\begin{array}{l} \operatorname{rg} (u) = \operatorname{rg} (v \circ u) + \dim (\operatorname{Im} (u) \cap \operatorname{Ker} (v)) \\ \operatorname{rg} (v) = \operatorname{rg} (v \circ u) + \operatorname{codim} _ {\mathbb {F}} (\operatorname{Im} (u) + \operatorname{Ker} (v)). \end{array}
$$

若 F 是有限维的，证明 $\operatorname{rg}(v \circ u)$ 可以取满足该不等式的任意整数值

$$
\sup (0, \operatorname{rg} (u) + \operatorname{rg} (v) - n) \leqslant \operatorname{rg} (v \circ u) \leqslant \inf (\operatorname{rg} (u), \operatorname{rg} (v)).
$$

## 解答

**(a)** 在 $\ker(vu)$ 中取 $\ker u$ 的补空间 $M$，在 $E$ 中取 $\ker(vu)$ 的补空间 $N$。则 $E=\ker u\oplus M\oplus N$，且 $vu$ 在前两项为零，在 $N$ 上是到其像的同构。

**(b)** $u$ 将 $\ker(vu)$ 满射到 $\operatorname{Im}u\cap\ker v$，核为 $\ker u$。因此 $\dim\ker(vu)=\dim\ker u+\dim(\operatorname{Im}u\cap\ker v)$，给出所列界。这两个界之间的任意整数都可在适当例子中达到。具体地，令 $k=\dim\ker u$、$\ell=\dim\ker v$ 为所给有限整数，取 $E=K^k\oplus K^\ell$、$F=K^\ell\oplus K^\ell$、$G=K^\ell$，令 $v$ 为投影到第二项。对任意 $0\le d\le\ell$，选一个 $\ell$ 维的 $F$ 子空间，分别由第一项的 $d$ 个和第二项的 $\ell-d$ 个基元生成。令 $u$ 在 $K^k$ 上为零，在 $K^\ell$ 上同构到这个子空间，即有 $\dim\ker(vu)=k+d$。若还要求任意固定的空间和秩下所有界内值都可达，则需要再加限制，例如 $u=0$ 时复合的核固定为 $E$。

**(c)** $v$ 限制在 $\operatorname{Im}u$ 上的核为 $\operatorname{Im}u\cap\ker v$，像为 $\operatorname{Im}(vu)$，给出第一个等式。又 $v$ 诱导
$$
F/(\operatorname{Im}u+\ker v)\ \simeq\
\operatorname{Im}v/\operatorname{Im}(vu),
$$
所以第二个等式也成立。

若 $n=\dim F$ 有限，令 $r=\operatorname{rg}u$、$s=\operatorname{rg}v$、$D=\ker v$，则 $\dim D=n-s$。对任意 $r$ 维子空间 $U$，$\dim(U\cap D)$ 的可能值恰是从 $\max(0,r-s)$ 到 $\min(r,n-s)$ 的整数：下界来自 $U$ 投影到 $F/D$，上界显然；反向，对该区间内的 $d$，从 $D$ 的基中取 $d$ 个、从 $D$ 的补空间的基中取 $r-d$ 个，张成所需 $U$。在保持秩 $r$ 的情况下可以使 $u$ 的像等于这样任一 $U$（将原像空间用值域自同构送到 $U$）。由 $\operatorname{rg}(vu)=r-d$，得到恰为题面区间的所有整数。

---
