## 题面

**第 14 题**

设 $(\mathbf{G},\mathbf{B},\mathbf{N},\mathbf{S})$ 为一个 Tits 系统，$(\mathbf{I},\mathfrak{U})$ 为相关的有编号结构建筑（习题 12）。证明 G 视为 I 的自同构群时满足习题 13 的条件。沿用习题 12 的记号，置 $\mathrm{A}=\varphi_{e}(\mathrm{A}_{0})$ 和 $\mathrm{C}=\varphi_{e}(\mathrm{C}_{e})$；证明 B 是 C 在 G 中的稳定子群。令 $\tilde{N}$ 为 A 在 G 中的稳定子群；证明 $\tilde{\mathrm{N}}/(\mathrm{B}\cap\tilde{\mathrm{N}})$ 可以认作 W，且 $(\mathrm{G},\mathrm{B},\tilde{\mathrm{N}},\mathrm{S})$ 是与 $(\mathrm{G},\mathrm{B},\mathrm{N},\mathrm{S})$ 相关的饱和 Tits 系统（习题 5）。

## 解答

左平移保编号，且将 $\varphi_h$ 送到 $\varphi_{gh}$，所以在全部允许参数化上传递。若 $G$ 的作用有核（例如中心），这里按作用取其像即可；以下稳定子在原群中取逆像。由习题 10(b)，基室稳定子为 $B$。其公寓稳定子 $N^*$ 含 $N$，而 $N$ 已在公寓的室上单纯传递至 Weyl 商。因此 $N^*=N(B\cap N^*)$。在公寓中保编号又固定基室，就固定整个公寓，所以
$$
B\cap N^*=\bigcap_{n\in N} n B n^{-1}=\widetilde T.
$$
由习题 5，$N^*=N\widetilde T$ 正是饱和化，$N^*/\widetilde T\simeq W$ 且公理保持。

---
