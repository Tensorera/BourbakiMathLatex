## 题面

设

$$
\mathbf {M} \rightarrow \mathbf {N} \xrightarrow {t} \mathbf {P} \rightarrow \mathbf {Q}
$$

$$
\begin{array}{c c c c c} \downarrow u & & \downarrow v & & \downarrow w \\ \downarrow & & \downarrow & & \downarrow s \end{array}
$$

$$
\mathrm{M} ^ {\prime} \rightarrow \mathrm{N} ^ {\prime} \xrightarrow {t ^ {\prime}} \mathrm{P} ^ {\prime} \rightarrow \mathrm{Q} ^ {\prime}
$$

A-模的一个交换图，其中各行都是正合的；假设 $u$ 是满射且 $s$ 是单射。证明：

$$
\operatorname{Ker} (w) = t (\operatorname{Ker} (v)) \quad \operatorname{Im} (v) = t ^ {\prime - 1} (\operatorname{Im} (w)).
$$

## 解答

记两行第一个箭头为 $f,f'$，最后一个箭头为 $g,g'$。若 $p\in\ker w$，由 $sg(p)=g'w(p)=0$ 及 $s$ 单射知 $g(p)=0$。写 $p=t(n)$，则 $t'v(n)=0$，所以 $v(n)=f'(m')$。用 $u$ 满射取 $m$ 提升 $m'$，就有 $n-f(m)\in\ker v$、$t(n-f(m))=p$。逆包含由交换性成立。

若 $n'\in N'$ 且 $t'(n')=w(p)$，类似地 $sg(p)=g't'(n')=0$，故 $p=t(n)$。于是 $n'-v(n)=f'(m')$，提升 $m'$ 为 $m$ 即有 $n'=v(n+f(m))$。逆包含仍由交换性。

---
