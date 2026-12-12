## 题面

设E是一个有序集。将E映射到自身的映射f被称为闭包，如果它满足以下条件：(1) f是递增的；(2) 对于每个 $x \in E$ , $f(x) \geqslant x$ ； (3) 对每个 $x \in E$ , $f(f(x)) = f(x)$ 。设 F 为 E 中在 f 下不变的元素的集合。

(a) 证明对于每个 $x \in E$ ，集合 $F_{x}$ （由元素 $y \in F$ 满足 $x \leqslant y$ 者组成）非空且有最小元素，即 $f(x)$ 。反之，若G是E的子集，使得对每个 $x \in E$ ，由所有元素 $y \in G$ （满足 $x \leqslant y$ ）组成的集合有一个最小元素 $g(x)$ ，那么g是一个闭包，而G是E中在g下不变的元素所构成的集合。

(b) 设E是一个完全格。证明F的任意非空子集在E中的最大下界属于F。

(c) 证明若 E 是一个格，则 $f(\sup(x,y)) = f(\sup(f(x),y))$ 对于 E 中每一对元素 x, y。

## 解答

**(a)** 由膨胀性与幂等性，$f(x)$ 是 $F_x$ 中的元素。若 $y\in F_x$，由递增性有 $f(x)\le f(y)=y$，故为最小元。反向，从定义有 $x\le g(x)$，且 $x\le x'$ 时 $g(x')$ 是 $x$ 之上的 $G$ 元素，故 $g(x)\le g(x')$。若 $y\in G$，在自身上方的 $G$ 元素中它最小，故 $g(y)=y$。这说明 $g(g(x))=g(x)$，且不动点正是 $G$。

**(b)** 若 $m=\inf_{y\in S}y$，$S\subseteq F$，则 $f(m)\le f(y)=y$ 对每个 $y\in S$ 成立，所以 $f(m)\le m$，结合 $m\le f(m)$ 即得相等。若 $S=\varnothing$，上面的论证也适用，因为 $m$ 是最大元。

**(c)** 由 $x\le f(x)$ 得 $f(x\vee y)\le f(f(x)\vee y)$。另一方面 $f(x)\le f(x\vee y)$、$y\le f(x\vee y)$，故 $f(x)\vee y\le f(x\vee y)$。再施用 $f$ 和幂等性即得相反不等式。

---
