## 题面

**第 8 题** ¶

设 A 为维数 1 的局部整环（习题 7），K 为其分式域。证明 A 是（K 的）高度 1 的赋值环的交的充要条件是 A 完全整闭。依次证明：

**(a)** 含有 A 以及 A 的极大理想 m 中一个元素 $\neq0$ 的逆元的 K 的子环等于 K（使用 A 中每个既不等于 0 也不等于 A 的理想都是 m-准素理想这一事实）。

**(b)** 若 $\mathbf{B} \supset \mathbf{A}$ 是不同于 $\mathbf{K}$ 的 $\mathbf{K}$ 的子环，则存在高度 1 的赋值环 $\mathbf{V}$，使得 $\mathbf{B} \subset \mathbf{V}$（使用 (a)）。

**(c)** 令 $z \in \mathbf{K} - \mathbf{A}$；仿照习题 7 (b) 论证 $zm \subset m$ 不可能。推出存在高度 1 的赋值环 $V$，使得 $A \subset V$ 且 $z \notin V$。（若 $zm \subset A$，使用 (a)；否则存在 $x \in m$，使得

$$
x y = z \in \mathrm{K} - \mathrm{A};
$$

注意 $z \notin A[z^{-1}]$，并使用 (b) 证明 V 的存在性。）

## 解答

若 $A$ 是高度一赋值环的交，那么每个对 $A$ 几乎整的 $z$，对每个含 $A$ 的这些赋值环也几乎整。对高度一值群，$v(d)+nv(z)\ge0$ 对所有 $n$ 成立强制 $v(z)\ge0$，故 $z$ 属于每个环，亦属于 $A$。得到必要性。以下证明充分性。

**(a)** 若 $0\ne x\in\mathfrak m$，对任意 $0\ne y\in\mathfrak m$，因 $\sqrt{(y)}=\mathfrak m$，故有 $x^n\in(y)$，所以 $y^{-1}$ 已属于 $A[1/x]$。其他非零元素原本就是单位，故 $A[1/x]=K$。

**(b)** $B$ 若是真子环，由于含 $A$，不能同时是域；在它的非零极大理想处局部化，取一个支配该局部环的赋值环 $W$，它严格小于 $K$ 且含 $B$。固定 $0\ne x\in\mathfrak m$。对 $W$ 的任一仍非域的赋值上环，(a) 说明 $x$ 仍非单位。因此值群中任何真凸子群都不可能含 $v(x)$，否则对应粗化仍非平凡，却使 $x$ 成为单位。故 $H(v(x))$ 是全群。以最大的不含 $v(x)$ 的凸子群 $H^-(v(x))$ 作商，附属的粗化赋值环 $V$ 包含 $W$，并由练习 2(a) 的层商公式高度一。

**(c)** 假设 $A$ 完全整闭。若 $z\notin A$，则 $z\mathfrak m$ 不可能包含于 $\mathfrak m$，否则对固定 $0\ne d\in\mathfrak m$ 有 $dz^n\in A$ 对所有 $n$ 成立。若 $z\mathfrak m\subseteq A$，就有 $0\ne x\in\mathfrak m$ 使 $zx$ 为单位。由 (a)，任何含 $A$ 的真上环都不含 $1/x$，从而也不含 $z$；应用 (b) 于 $A$ 即得。否则取 $x\in\mathfrak m$ 使 $u=xz\notin A$。因 $A$ 整闭，第 1 节练习 9(a) 给 $u\notin A[1/u]$，故 $B=A[1/u]$ 真。取 (b) 的高度一赋值环 $V\supseteq B$。其赋值满足 $v(u)\le0$，而由 (a) 必有 $v(x)>0$，所以 $v(z)=v(u)-v(x)<0$，即 $z\notin V$。每个环外元素都能这样排除，得到所需交表示。

---
