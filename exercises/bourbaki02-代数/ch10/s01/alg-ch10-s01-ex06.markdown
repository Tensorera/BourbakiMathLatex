## 题面

证明：一个 A-模 E 是平坦的，当且仅当它满足以下条件（参见 X，第 15 页，注记）：

(ii'') 对于 A 中元素的每个有限族 $(c_{i})_{i\in I}$ ，方程的每个解 $e = (e_i)_{i\in I}$ （方程 $\sum_{i\in I}c_i e_i = 0$ 的解）都可以写成 $b_1 z_1 + \cdots + b_n z_n$ ，其中 $b_1, \ldots, b_n \in E$ ，并且对于 $r = 1, \ldots, n$ , $z_r = (z_{r,i})_{i \in I}$ 是方程 $\sum_{i=1}^{n} z_{r,i} c_i = 0$ 的一个解。

## 解答

设 $F=\bigoplus_{i\in I}A e_i$ 为右自由模，$\lambda:F\to A$ 送 $e_i$ 到 $c_i$。关系中的 $E$ 序列在 $F\otimes_AE$ 中对应 $\ker(\lambda\otimes1)$。若 $E$ 平坦，这个核就是 $\ker\lambda\otimes_AE$ 的像，展开为有限个简单张量即给题述表达（系数的作用方向按左模约定）。

反过来，对任一有限生成右理想 $J=\sum_i c_i A$，取 $J\otimes_A E$ 到 $A\otimes_AE$ 核中的元素，写成 $\sum c_i\otimes e_i$。题设将关系 $\sum c_i e_i=0$ 写成若干来自 $\ker(F\to J)$ 的关系，故其在 $J\otimes_A E$ 中已为零。因此 $J\otimes_A E\to A\otimes_AE$ 对每个有限生成右理想单射，由正文的理想平坦性判据，$E$ 平坦。

---
