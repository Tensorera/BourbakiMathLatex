## 题面

设 $\mathbf{G}$ 为局部紧群，$\beta$ 为 $\mathbf{G}$ 上一个相对不变的非零正测度，$\chi$ 与 $\chi'$ 是它的左、右乘子。对 $f \in L_{\mathbf{C}}^{p}(\mathbf{G}, \beta)$ 与 $s \in \mathbf{G}$ ，令

$$
\begin{array}{c} (U (s) f) (x) = \chi (s) ^ {- 1 / p} f (s ^ {- 1} x) \\ (V (s) f) (x) = \chi^ {\prime} (s) ^ {- 1 / p} f (x s) \\ (S f) (x) = (\chi \chi^ {\prime}) (x) ^ {- 1 / p} \overline {{f (x ^ {- 1})}}. \end{array}
$$

则 $U$ 与 $V$ 是 $\mathbf{G}$ 的线性表示，并且

$$
\begin{array}{c} S ^ {2} = 1, \| U (s) \| = \| V (s) \| = 1 \\ U (s) V (t) = V (t) U (s), S U (s) S = V (s) \end{array}
$$

对所有 $s, t$ 属于 $\mathbf{G}$ 成立。

## 解答

按本书第 VII 章 §1 的乘子约定，有
$$
\int h(s^{-1}x)\,d\beta(x)=\chi(s)\int h\,d\beta,\qquad
\int h(xs)\,d\beta(x)=\chi'(s)^{-1}\int h\,d\beta.
$$
因此题面 $V(s)$ 的系数应为 $\chi'(s)^{1/p}$。照题面取负指数，$U,V$ 仍分别满足表示律并交换，但 $\|V(s)\|=\chi'(s)^{-2/p}$。例如在加法群 $\mathbb R$ 上取 $d\beta(x)=e^x\,dx$，则 $\chi(s)=\chi'(s)=e^s$，对有限 $p$ 和 $s\ne0$ 便不等距。

以下以 $V_{\mathrm{corr}}$ 表示改正系数后的算子。上面两式对 $h=|f|^p$ 应用，给出 $U(s)$ 与 $V_{\mathrm{corr}}(s)$ 都是满射等距算子。$p=\infty$ 时平移保持局部零集，结论一样。两个乘子都是正特征，故乘子因子保持表示律，左右平移也彼此交换。

记 $c=\chi\chi'$。若 $\alpha$ 为左 Haar 测度，则 $\beta$ 是常数倍 $\chi\,\alpha$，且 $\chi'=\chi\Delta$。反演给出 $\check\alpha=\Delta^{-1}\alpha$，故 $\check\beta=c^{-1}\beta$。据此换元，$S$ 是反线性等距算子。由 $c(x)c(x^{-1})=1$ 得 $S^2=1$，而
$$
(SU(s)Sf)(x)
=c(x)^{-1/p}\chi(s)^{-1/p}c(s^{-1}x^{-1})^{-1/p}f(xs)
=\chi'(s)^{1/p}f(xs)=(V_{\mathrm{corr}}(s)f)(x).
$$
若 $\chi'=1$ 或 $p=\infty$，则题面系数本身也成立。

---
