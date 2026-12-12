## 题面

设 $X$ 是拓扑空间，$A$ 是 X 的子空间，且对 $(X, A)$ 同伦扩张性质成立。证明对 $(X, \overline{A})$ 也成立。

## 解答

由本章命题 7，有收缩 $r=(r_X,r_I)$ 从 $X\times I$ 到 $(X\times\{0\})\cup(A\times I)$。令
$$
u(x)=\max_{0\le s\le1}|r_I(x,s)-s|.
$$
它因紧参数而连续，且在 $\overline A$ 上为零。反之若 $u(x)=0$，则 $s>0$ 时 $r_X(x,s)\in A$，而 $r_X(x,s)\to x$ 当 $s\downarrow0$，所以 $x\in\overline A$。现定义
$$
R(x,t)=
\left(r_X(x,\min(t,\sqrt{u(x)})),\ \max(0,t-\sqrt{u(x)})\right).
$$
若第二坐标为正且 $u(x)>0$，则 $u(x)<1$ 且 $r_I(x,\sqrt u)\ge\sqrt u-u>0$，因此第一坐标在 $A$。若 $u(x)=0$，公式等于 $(x,t)$；$t=0$ 时也为恒等。故 $R$ 是从 $X\times I$ 到 $(X\times\{0\})\cup(\overline A\times I)$ 的连续收缩。应用习题 27(d) 即得所求。

---
