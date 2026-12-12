## 题面

¶ * 设 $(\mathbf{G}_n, f_{nm})_{n \in \mathbb{N}}$ 是紧群的一个逆系统，使得 $\mathbf{G}_n = \mathbf{T} = \mathbf{R} / \mathbf{Z}$ 对每个 $n$ 成立，且 $f_{nm}$ 是连续同态 $x \to p^{m-n}x$ ，它把 $\mathbf{T}$ 映到其自身上（对 $n \leqslant m$ ；$p$ 为给定的素数）。拓扑群 $\mathbf{T}_p = \varprojlim \mathbf{G}_n$ 称为 $p$ 进螺线管；它是一个紧连通交换拓扑群。

a) 对每个 n，连续同态 $f_{n}: T_{p} \to G_{n}$ 是满射的，其核同构于 p 进整数群 $Z_{p}$ [参看习题 1 a)]。

b) 设 $\varphi$ 是典范同态 $\mathbf{R} \to \mathbf{R} / \mathbf{Z} = \mathbf{T}$ 。对每个 $x \in \mathbf{R}$ ，令 $\theta(x) = (\varphi(x / p^n))_{n \in \mathbb{N}}$ ；试证 $\theta$ 是 $\mathbf{R}$ 到 $\mathbf{T}_p$ 中的单射连续同态，且 $\theta(\mathbf{R})$ 是 $\mathbf{T}_p$ 的一个稠密子群。

c) 设 $\mathbf{I}$ 是 $\mathbf{R}$ 中的一个开区间，以 $0$ 为中心且长度 $< 1$ 。试证子空间 $\overline{f}_{0}^{1}(\varphi(\mathbf{I}))$ （ $\mathbf{T}_p$ 的）同胚于积 $\mathbf{I} \times \mathbf{Z}_p$ 。特别地，群 $\mathbf{T}_p$ 不是局部连通的。

d) 试证每个闭子群 $\mathbf{H}$ （ $\mathbf{T}_p$ 的，异于 $\mathbf{T}_p$ 与 $\{0\}$ ）都全不连通，且同构于形如 $\mathbf{Z}/n\mathbf{Z}$ 或 $(\mathbf{Z}/n\mathbf{Z}) \times \mathbf{Z}_p$ 的群，其中 $n$ 是与 $p$ 互素的整数（利用第 3 目命题 3）。

e) 试证 $\mathbf{T}_p$ 是一个不可分解的紧连通空间，即 $\mathbf{T}_p$ 不能被两个紧连通集 $\mathbf{P}$ 、$\mathbf{Q}$ （都不等于 $\mathbf{T}_p$ ）所覆盖。（注意存在整数 $n$ ，使得 $f_n(\mathbf{P}) \neq \mathbf{G}_n$ 且 $f_n(\mathbf{Q}) \neq \mathbf{G}_n$ ，并考察集 $f_{n+1}(\mathbf{P})$ 与 $f_{n+1}(\mathbf{Q})$ 以得出矛盾）。*

## 解答

以下记 \(\pi_n:T_p\to\mathbf T\) 为坐标投影。

**(a)** 任给第 \(n\) 个坐标，可以确定所有较早坐标，再逐层选取 \(p\) 倍下的原像以决定较晚坐标，故 \(\pi_n\) 满。若第 \(n\) 个坐标为零，则第 \(n+k\) 个坐标落在 \((p^{-k}\mathbf Z)/\mathbf Z\)，而对应的连接同态是乘 \(p\)。用 \(j/p^k\bmod\mathbf Z\leftrightarrow j\bmod p^k\mathbf Z\) 识别后，这正是第 1(a) 题的逆系统。因此 \(\ker\pi_n\cong\mathbf Z_p\)。

**(b)** 对各坐标，\(\varphi(x/p^n)\) 连续且相容，且保加法，所以 \(\theta\) 是连续同态。若 \(\theta(x)=0\)，则 \(x\in p^n\mathbf Z\) 对所有 \(n\) 成立，故 \(x=0\)。任一开柱集的有限坐标条件可统一拉到其中最大的一个指标。由于 \(\pi_n\theta(x)=\varphi(x/p^n)\) 满至圆群，\(\theta(\mathbf R)\) 交每个非空开柱集，故稠密。于是 \(T_p\) 连通，因为它是连通像的闭包。它是紧交换群，因为它是圆群乘积中的闭子群。

**(c)** \(\varphi|_I\) 是到开圆弧 \(\varphi(I)\) 的同胚。对 \(z\in\pi_0^{-1}(\varphi(I))\)，令 \(t=(\varphi|_I)^{-1}(\pi_0(z))\)。则 \(z-\theta(t)\in\ker\pi_0\)。连续映射
\[
 (t,k)\longmapsto\theta(t)+k
\]
从 \(I\times\ker\pi_0\) 到该开原像，逆由刚给出的 \(z\mapsto(t,z-\theta(t))\) 给出。利用 (a)，得所求同胚。由于 \(\mathbf Z_p\) 全不连通且无孤立点，积中的每个连通集的 \(\mathbf Z_p\) 投影为单点，故它不可能包含该积中的非空开集。于是 \(T_p\) 在这些点不局部连通。

**(d)** 若真闭子群 \(H\) 的每个投影都是 \(\mathbf T\)，由开柱集可知 \(H\) 稠密，矛盾。故某个 \(n_0\) 起，\(H_n=\pi_n(H)\) 都是圆群的真闭子群，因而为有限循环群。由紧性 \(H\) 是这些投影的逆极限。写其阶为 \(d_n p^{s_n}\)，\(p\nmid d_n\)。相邻连接映射是 \(p\) 倍且满到 \(H_n\)，故 \(d_n=d\) 恒定，\(s_n=\max(s_{n+1}-1,0)\)。因此或者共尾的 \(s_n\) 全为零，或者从首次出现正数起每步加一。各级 \(d\)-部分的连接映射为自同构，逆极限为 \(\mathbf Z/d\mathbf Z\)。在第二种情形，把 \(p\)-部分的 \(j/p^{s_n}\) 识别为模 \(p^{s_n}\) 的 \(j\)，连接映射就是约化，逆极限为 \(\mathbf Z_p\)。在第一种情形则无 \(p\)-部分。两部分逐级分解，给出所述拓扑群同构，并也说明 \(H\) 全不连通。

**(e)** 假设 \(T_p=P\cup Q\)，其中 \(P,Q\) 都是紧连通真子集。各真闭子集都不能在每个坐标投影上满，否则它在开柱集中稠密。故取共同的 \(n\)，使 \(\pi_n(P),\pi_n(Q)\) 均为圆群的真紧连通集。每个这样的集是闭圆弧或一点，并且圆周长度严格小于 \(1\)。在乘 \(p\) 的映射下，其原像为 \(p\) 段两两不交的闭圆弧（或单点），每段长度小于 \(1/p\)。连通的 \(\pi_{n+1}(P)\) 只能在其中一段，\(\pi_{n+1}(Q)\) 同理。故二者的总长度小于 \(2/p\le1\)，不能覆盖圆群，这与 \(\pi_{n+1}\) 满且 \(P\cup Q=T_p\) 矛盾。

---
