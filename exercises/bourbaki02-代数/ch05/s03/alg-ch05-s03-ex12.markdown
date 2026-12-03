## 题面

\* a) 采用习题 11 中的记号与假设，证明：K 的扩张 F 满足 $\mathbf{K} \subset \mathbf{F} \subset \mathbf{K}(x)$ ，要使 $\mathbf{F} \cap \mathbf{K}[x] \neq \mathbf{K}$ ，其充要条件是 $\mathbf{F} = \mathbf{K}(y)$ ，其中 $y = g(x)$ ，$g \in \mathbf{K}[\mathrm{T}]$ 为非常数多项式；此时我们有 $\mathbf{K}(y) \cap \mathbf{K}[x] = \mathbf{K}[y]$ 。 （写 $\mathbf{F} = \mathbf{K}(y)$ ，其中 $y = g(x)/h(x)$ , $g$ 与 $h$ 是 $\mathbf{K}[\mathrm{T}]$ 的互素多项式。如果存在一个非常数多项式 $\mathbf{P} \in \mathbf{K}[\mathrm{T}]$ 使得 $\mathbf{P}(x) \in \mathbf{F}$ ，我们可以写出 $\mathbf{P}(x) = \mathbf{Q}(y)/\mathbf{R}(y)$ ，其中 $\mathbf{Q}$ 与 $\mathbf{R}$ 是 $\mathbf{K}[\mathrm{T}]$ 的两个互素的首一多项式，并非两者皆为常数。分两种情况讨论，视 $\mathbf{R} = 1$ 或 $\mathbf{R}$ 为非常数而定；在第二种情形下，将 $\mathbf{Q}$ 与 $\mathbf{R}$ 在 $\Omega$ （ $\mathbf{K}$ 的一个代数闭包）中分解为一次因式，并注意到，如果 $a, b$ 是 $\Omega$ 的不同元素，则 $g - ah$ 与 $g - bh$ 在 $\Omega[\mathrm{T}]$ 中互素。）

b) 如果 $\mathbf{F} = \mathbf{K}(y)$ ，其中 $y = g(x)$ ，这里 $g \in \mathbf{K}[T]$ 是非常数的，则我们可以假设 $g(T) = Tg_1(T)$ ，其中 $g_1 \in \mathbf{K}[T]$ 。证明如果 $\mathbf{K}(xg(x)) \cap \mathbf{K}[y] \neq \mathbf{K}$ ，我们必然有 $g_1(T) = aT^n$ ，其中 $a \in \mathbf{K}$ 且 $n > 0$ 。（注意，根据假设及 $a$ ），存在两个非常数多项式 $P, Q$ （在 $K[T]$ 中）使得 $P(xg(x)) = Q(g(x)) \notin K$ ；由此推出存在两个元素 $a, b$ （在 $K$ 中）以及一个整数 $m$ 使得 $g(T)$ 整除 $a - bT^m$ 。） c) 设 $y, z$ 为属于 $K[x]$ 的两个元素，使得 $K(y) \cap K(z) \neq K$ ；证明此时 $K[y] \cap K[z] \neq K$ .

c) 求 $y \in \mathbf{K}(x)$ 使得 $\mathbf{K}(y) = \mathbf{K}(x)$ 但是 $\mathbf{K}[y] \cap \mathbf{K}[x] = \mathbf{K}$ . \*

## 解答

**a)** 若 $F\cap K[x]$ 含非常数 $P(x)$，由吕罗特定理写 $F=K(y)$，其中 $y=g(x)/h(x)$ 且 $\gcd(g,h)=1$。把 $P(x)$ 写为互素多项式之商 $Q(y)/R(y)$。若 $R$ 常数，则 $Q/R$ 是非常数多项式。倘若 $h$ 非常数，在代数闭包中取其一个根。$g$ 在该根处非零，故 $y$ 有极点，非恒定多项式 $Q(y)/R(y)$ 在同一点也有极点，与 $P(x)$ 为多项式矛盾。所以此时 $y$ 已是多项式。

若 $R$ 非常数，在代数闭包中取 $R$ 的一个根 $\beta$。$Q(\beta)\ne0$。若 $g-\beta h$ 非常数，它在某个有限点有根，$h$ 在那里非零，由此 $Q(y)/R(y)$ 有极点，还是矛盾。于是 $g-\beta h=c$ 为非零常数。此时 $h$ 非常数，否则 $g,h$ 都为常数。比较任一个 $h$ 的非零正次系数，得 $\beta\in K$，且 $c\in K^\ast$。因此 $1/(y-\beta)=h(x)/c$ 是一个生成同一 $F$ 的非常数多项式。

反向显然。若 $y$ 已是非常数多项式，任取 $Q(y)/R(y)\in K[x]$，其中 $Q,R$ 互素。Bézout 等式代入 $y$ 后仍成立，故 $Q(y),R(y)$ 互素。于是 $R(y)$ 是单位，$R$ 必为常数。这就证明 $K(y)\cap K[x]=K[y]$。

**b)** 先从 $g$ 减去 $g(0)$ 以取得题中已假定的形式 $g(T)=Tg_1(T)$。在此前提下应用 a) 的交集公式，得到非恒定恒等式 $P(Tg(T))=Q(g(T))$，其中 $P,Q\in K[T]$。减去共同常数项，记 $r,s$ 为 $P,Q$ 在零点的消失阶数，$h$ 为 $g$ 的零点阶数。比较两边在 $T=0$ 的阶，得 $r(h+1)=sh$，所以 $s>r$。若 $g$ 在代数闭包中另有非零根 $u$，则 $Tg(T)$ 与 $g(T)$ 在 $u$ 处有相同的正消失阶数。再比较恒等式在 $u$ 的阶，就会得到 $r=s$，矛盾。因此 $g$ 的所有根均为零，故 $g=aT^d$，进而 $g_1=aT^{d-1}$。

题面要求 $d-1>0$，还需假设 $\deg g>1$。例如 $g=T$ 时，$K(xg(x))\cap K[y]=K[x^2]$ 含非常数元，但 $g_1=1$。

**c) 两个多项式生成域的交。** 取交中非常数的 $w$，分别写成 $P(y)/Q(y)=R(z)/S(z)$，在各自变元中两分式均约分。由于 $y,z$ 是多项式，两个分式代入后都仍在 $K[x]$ 中约分，这是因为 Bézout 等式仍成立。约分形式的唯一性说明 $P(y)$ 和 $R(z)$ 只差一个非零常数因子，$Q(y)$ 和 $S(z)$ 也同样如此。$w$ 非常数意味着分子和分母至少一个非常数，那个多项式便属于 $K[y]\cap K[z]$。

**末问。** 由习题 11(b)，$K(y)=K(x)$ 当且仅当 $y=(ax+b)/(cx+d)$，其中 $ad-bc\ne0$。若 $c=0$，$y$ 本身是非常数多项式，所以交不等于 $K$。若 $c\ne0$，$y$ 在有限点 $x=-d/c$ 有极点，任何非恒定的 $y$ 的多项式在此也有极点，故不能属于 $K[x]$。所以正是满足 $ad-bc\ne0,c\ne0$ 的这些分式符合要求。

---
