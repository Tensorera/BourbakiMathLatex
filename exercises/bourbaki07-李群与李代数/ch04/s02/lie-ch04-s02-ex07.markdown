## 题面

**第 7 题**

设 G 是作用于集合 E 的一个群。若 $x, y, x', y' \in E$ 满足 $x \neq y$ 和 $x' \neq y'$，都存在元素 $g \in G$ 使得 $g.x = x'$ 且 $g.y = y'$，则称 G 在 E 上二重传递地作用。

**a)** 设 $(G, B, N, S)$ 是 Weyl 群 W 阶为 2 的 Tits 系统。证明 G 在 G/B 上二重传递地作用。

**b)** 设 G 是二重传递地作用于集合 E 的一个群。假设 $\operatorname{Card}(E) \geqslant 3$。令 $e \in E$，令 B 为 e 的稳定子群。令 $x \in E$ 且 $x \neq e$，并令 $n \in G$ 满足 $n(e) = x$ 和 $n(x) = e$。令 N 为由 n 生成的 G 的子群。令 s 为 n 在 N/T 中的自然像。证明 $(G, B, N, \{s\})$ 是 Weyl 群阶为 2 的 Tits 系统。

## 解答

**a)** 阶二 Weyl 群的 Bruhat 分解恰有 $B$ 与 $BsB$ 两类。故基点稳定子 $B$ 对 $G/B$ 除基点外的点传递，结合 $G$ 在 $G/B$ 上传递即得二重传递。

**b)** 识别 $E\simeq G/B$。二重传递给 $G=B\sqcup BnB$。$n$ 在 $\{e,x\}$ 上交换两点，故 $\langle n\rangle\cap B=\langle n^2\rangle$，在 $N$ 中正规且指数二。(T1)、(T2) 立即成立，(T3) 由只有两个双陪集和 $w=e$ 时直接检验。若 $n$ 正规化 $B$，$B$ 将固定 $x$，而它对基点外至少两个点传递，矛盾。因 $n^2\in B$，这也排除 $nBn\subset B$，故 (T4) 成立。

---
