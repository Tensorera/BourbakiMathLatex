## 题面

设 $\mathfrak{K}$ 是 T 的紧子集组成的一个 $\mu$ -稠密族。设 $\mathbf{f}$ 是定义在 T 上、取值于一个 Banach 空间 F 中的函数，使得 $\mathbf{f}\varphi_{\mathrm{K}}$ 是 $\mu$ -可积的（对每个 $\mathrm{K} \in \mathfrak{K}$ ）。若积分 $\int \mathbf{f}\varphi_{\mathrm{K}} d\mu$ 沿有向集 $\mathfrak{K}$ （按 $\subset$ ）在 F 中有一个极限，则 $\mathbf{f}$ 是本质 $\mu$ -可积的。

## 解答

英文原版的 Banach 空间结论一般不成立。取 \(T=\mathbf N_{>0}\) 离散、\(\mu\) 为计数测度、\(\mathfrak K\) 为所有有限子集，取 \(F=\ell^2\) 并令 \(\mathbf f(n)=e_n/n\)。每个有限截断可积，且其积分网 \(\sum_{n\in K}e_n/n\) 在 \(\ell^2\) 收敛：对任给截点 \(N\)，剩余任一有限和的平方范数至多 \(\sum_{n>N}n^{-2}\)。但是 \(\mu^\bullet(|\mathbf f|)=\sum_{n\ge1}1/n=\infty\)，所以依据命题 9 不本质可积。

若 \(F\) 有限维，题述结论成立。先证实值情形。由 \(\mu\)-稠密性，每个紧集可由族中子集取到任意小的测度亏损，且 \(f\) 在每个族成员上可测，所以进一步取 Lusin 紧集即得 \(f\) 在 \(T\) 上可测。由积分网收敛，存在 \(K_0\in\mathfrak K\) 和 \(C<\infty\)，使 \(|\int_K f|\le C\) 对所有 \(K\supset K_0\) 成立。固定任意 \(J\in\mathfrak K\)，对任一紧 \(H\subset J\setminus K_0\) 有 \(K_0\cup H\in\mathfrak K\)，故 \(|\int_H f|\le2C\)。在 \(J\setminus K_0\) 中分别用紧集内逼近 \(f\ge0\) 与 \(f<0\) 的区域；这里使用有限 Radon 测度 \(|f|\varphi_J\cdot\mu\) 的内正则性。于是两区域上的绝对积分各不超过 \(2C\)，故 \(\int_J|f|\le\int_{K_0}|f|+4C\)，一致于 \(J\)。由命题 10(a)、9 得本质可积。有限维空间取有限个实坐标，由每个坐标的本质可积及范数等价得结论。

---
