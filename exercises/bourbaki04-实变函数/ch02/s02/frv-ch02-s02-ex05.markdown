## 题面

a) 设 $\mathbf{f}$ 是有界开区间 $]a$ , $b[$ 上的规则函数；假设存在实函数 $g$，在 $]a$ , $b[$ 上递减，使得 $\| \mathbf{f}(x) \| \leqslant g(x)$（在 $]a$ , $b[$ 上），且积分 $\int_{a}^{b} g(t) dt$ 收敛。证明：若 $(\varepsilon_n)$ 是一个数列，$>0$、趋于 0，且满足 $\inf_{n > 1} n \varepsilon_n > 0$，则

$$
\lim _ {n \rightarrow + \infty} \frac {1}{n} \sum_ {k = 1} ^ {n - 1} \mathbf {f} \left(a + \varepsilon_ {n} + k \frac {b - a}{n}\right) = \int_ {a} ^ {b} \mathbf {f} (t) d t.\tag{*}
$$

b) 给出一个实规则函数 f（> 0，在 $[0,1]$ 上）的例子，使积分 $\int_{0}^{1} f(t) dt$ 收敛，而关系式 (*) 对 $\varepsilon_{n} = 1/n$ 不成立（取 f 使它在 $x = 2^{-p}$ 处的值为 $2^{2p}$）。

c) 在与 a) 相同的假设下，证明

$$
\lim _ {n \rightarrow + \infty} \frac {1}{n} \sum_ {k = 1} ^ {n} (- 1) ^ {k} \mathbf {f} \left(a + k \frac {b - a}{n}\right) = 0.
$$

## 解答

a) 令 \(L=b-a\)、\(\Delta=L/n\)、\(t_k=a+\varepsilon_n+k\Delta\)。原式有两处需明确：一般 \(\varepsilon_n\to0\) 并不能保证最后的 \(t_k<b\)，而 \(1/n\) 应换成 \(\Delta\)，否则常数函数 \(f\equiv1\) 在 \(L\ne1\) 时就反驳等式。保留 \(\varepsilon_n\) 原假设而只对 \(t_k<b\) 的 \(1\le k\le n-1\) 求和，或另外要求 \(\varepsilon_n<\Delta\)，可得到
\[
\Delta\sum_k f(t_k)\longrightarrow\int_a^b f.
\]
事实上，在任一固定紧子区间内这是规则函数的平移网格黎曼和。靠近 \(a\) 时，用递减 \(g\) 比较
\(\Delta\|f(t_k)\|\le\int_{t_k-\Delta}^{t_k}g\)；对应小区间两两内部不交，故 \(t_k<a+\eta\) 的整段误差至多为 \(\int_a^{a+\eta}g\)。在 \(b\) 附近 \(g\) 有界，宽度 \(\eta\) 内的和由 \(O(\eta+\Delta)\) 控制。先让 \(n\to\infty\)，再令 \(\eta\downarrow0\)。若坚持系数 \(1/n\)，同一证明给出极限 \((b-a)^{-1}\int_a^b f\)。

b) 在 \(]0,1]\) 令 \(f(2^{-p})=2^{2p}\)（\(p\ge1\)），在其余点令 \(f=1\)。它在每个远离 \(0\) 的紧区间上规则，且反常积分为 \(1\)。在 \(n=2^{p+1}\)、\(\varepsilon_n=1/n\) 时 \(t_1=2^{-p}\)，故该项单独贡献 \(2^{p-1}\to\infty\)。取不取 \(t_{n-1}=1\) 均无影响。若要求在闭区间 \([0,1]\) 上规则，函数必有界，a) 在 \(L=1\) 的结论直接由黎曼和成立，故须按英文印本将规则性的区间取为 \(]0,1]\)。

c) 因 \(f\) 未定义于 \(b\)，末项可删去或为 \(f(b)\) 任赋有限值；其影响趋零。与 a) 相同，去掉靠近两端的小区间只产生任意小的误差，因绝对值中的交替符号可去掉。余下紧区间上用阶梯函数一致逼近。每个常值段内的网格索引连续，\(\sum(-1)^k\) 的绝对值至多 \(1\)，有限个分点贡献也趋零。除以 \(n\)，再消除逼近和端部误差便得零。

---
