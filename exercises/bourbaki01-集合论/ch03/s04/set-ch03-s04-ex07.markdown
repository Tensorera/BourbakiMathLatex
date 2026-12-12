## 题面

一个元素 $a$ （格 $\mathbf{E}$ 的元素）被称为不可约的，如果关系 $\sup (x, y) = a$ 蕴含要么 $x = a$ 要么 $y = a$ .

(a) 证明在有限格 $\mathbf{E}$ 中，每个元素 $a$ 可以写成 $\sup (e_1, \ldots, e_k)$ ，其中 $e_i (1 \leqslant i \leqslant k)$ 都是不可约的。

(b) 设E是一个有限格，J为其不可约元素的集合。对每个 $x \in E$ 令 $S(x)$ 为所有 $y \in J$ （它们 $\leqslant x$ ）所成的集合。证明映射 $x \to S(x)$ 是E到 $\mathfrak{P}(J)$ （按包含关系排序）的一个子集上的同构，并且 $S(\inf(x, y)) = S(x) \cap S(y)$ .

## 解答

**(a)** 对 $a$ 的下段大小归纳。若 $a$ 不可约，不必分解；否则 $a=x\vee y$，其中 $x,y<a$。分别沿归纳分解 $x,y$ 再合并，即得所求。

**(b)** 显然 $x\le y$ 蕴含 $S(x)\subseteq S(y)$。反过来，由 (a) 可写 $x=\bigvee S(x)$，若 $S(x)\subseteq S(y)$ 就有 $x\le y$。所以映射为到其像的偏序同构。由 $q\le x\wedge y\iff q\le x,\ q\le y$，即得 $S(x\wedge y)=S(x)\cap S(y)$。

---
