## 题面

设 A 是一个极大有序域，L 是 A 上关于数对 $(-1,-1)$ 的四元数体，E 是 L 中由纯四元数组成的（维数为 3 的）子空间（ $\S 9$ ，习题 15 a)）；于是每个四元数都可唯一地写成 $s=\alpha.1+\nu$ ，其中 $\alpha\in A$ 且 $\nu\in E$ ；我们有 $\alpha^{2}-\nu^{2}=\rho.1$ ，其中 $\rho\in A$ 且 $\rho\geqslant0$ ；令 $\|\nu\|=\sqrt{\rho}$ 。

a) 设 $\varphi(s)$ 是 E 中的旋转 $x \to sxs^{-1}$ ，它关于 E 上的正的非退化二次型 $x \to \|x\|^2$ 而取（§ 9，第 5 小节，定理 4 及习题 15）。证明：若 $\nu \neq 0$ ，则包含 $\nu$ 的直线 D ⊂ E 的向量在 $\varphi(s)$ 下不变； $\varphi(s)$ 在正交平面 P = D⁰ 上的限制是角为 $\theta$ 的旋转，使得（对 P 的一个适当定向）有 $\operatorname{tg} \frac{\theta}{2} = \| \nu \| / \alpha$ 。（若 (1, i, j, k) 是 L 在 A 上的典范基，则化归到 $\nu = \beta i$ 、 $\beta \in A$ 的情形，然后计算 $sjs^{-1}$ 。）

b) 证明每个范数为 1 的四元数都可以写成 $tst^{-1}s^{-1}$ ，其中 $s \in L$ ， $t \in E$ （参见习题 10）；并且，若 $a$ 、 $b$ 是两个范数为 1 的纯四元数，则存在四元数 $s$ 使 $b = sas^{-1}$ 。

c) 要使两个四元数 $s = \alpha + \nu$ 、 $t = \beta + w$ （其中 $\alpha, \beta$ 属于 A， $\nu, w$ 属于 E）可交换，必须且只需 $\nu = \lambda w$ （ $\lambda \in A$ ）；要使 $st = -ts$ ，必须且只需 $\alpha = \beta = 0$ 且 E 中的向量 $\nu$ 与 $w$ 正交（参见 § 3，习题 10）。

## 解答

对纯四元数 $v$ 写 $\|v\|^2=-v^2$。对 $s=\alpha+\nu$，题面中的 $\rho$ 等于 $N(s)=\alpha^2+\|\nu\|^2$；用纯部长度的公式须将两者区分。

**(a)** 因 $s$ 与 $\nu$ 交换，共轭固定轴 $A\nu$。取正交单位纯四元数 $i=\nu/\|\nu\|$ 与 $j\perp i$，令 $k=ij$，写 $\beta=\|\nu\|$。由 $ij=k$、$ji=-k$，有
$$
sjs^{-1}=\frac{\alpha^2-\beta^2}{\alpha^2+\beta^2}j+
          \frac{2\alpha\beta}{\alpha^2+\beta^2}k.
$$
在 $(j,k)$ 定向下，这两个系数就是旋转的余弦、正弦。用半角公式得 $\operatorname{tg}(\theta/2)=\beta/\alpha$，$\alpha=0$ 时为平角，其半角正切取射影无穷值。

**(b)** 任一范数一元 $q$ 都有范数一平方根：若 $q\ne-1$，用 $(1+q)/\sqrt{N(1+q)}$；若 $q=-1$，用任一单位纯四元数。取 $s$ 为 $q^{-1}$ 的如此平方根，再取非零纯四元数 $t$ 与 $s$ 的纯部正交，则 $tst^{-1}=\bar s=s^{-1}$，故换位子为 $s^{-2}=q$。若 $a,b$ 是范数一纯四元数且 $b\ne-a$，则 $s=a+b$ 非零且 $sa=bs$，因为 $a^2=b^2=-1$。若 $b=-a$，取与 $a$ 正交的非零纯四元数 $s$，也有 $sa=bs$。

**(c)** 乘积的反对称部分为 $2\nu\times w$，所以可交换当且仅当 $\nu,w$ 线性相关。题面写成 $\nu=\lambda w$ 须在 $w\ne0$ 时使用；$w=0$ 时总可交换。反交换条件是 $\alpha\beta-\langle\nu,w\rangle=0$、$\alpha w+\beta\nu=0$。若 $s,t$ 都非零而 $\alpha\ne0$，代入后一式得 $\beta(\alpha^2+\|\nu\|^2)/\alpha=0$，从而 $t=0$，矛盾。交换角色也排除 $\beta\ne0$，故它们恰为正交的纯四元数。若 $s$ 或 $t$ 为零，反交换自动成立，题面相应的必要条件须排除此情形。

---
