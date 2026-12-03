## 题面

对于每个素数 $p$ ，存在一个特征为 $p$ 的 Moriya 域，使得该域的有限次代数扩张的次数的集合是集合 $\mathbf{N}^*$ （即所有 $>0^1$ 的整数所组成的集合）。证明对于素数的每一个集合 $P$ ，存在一个任意特征的 Moriya 域 $K$ ，使得 $K$ 的有限次代数扩张的次数的集合是集合 $N_P$ （如习题 14, b) 中那样论证）。

## 解答

有限域 $\mathbf F_p$ 的每个有限扩张都是循环扩张，并且每个正整数次数都出现。

在规定的正特征 $\ell$ 下，取 $\Omega=\overline{\mathbf F_\ell}$。其绝对伽罗瓦群由 Frobenius 的幂拓扑生成，等于 $\widehat{\mathbf Z}=\prod_q\mathbf Z_q$。令 $C$ 为闭子群 $\prod_{q\in P}\mathbf Z_q$，其余坐标取零，取固定域 $K=\Omega^C$。$C$ 的每个有限指数子群是标准的各坐标 $q^{e_q}\mathbf Z_q$ 的积，其中 $e_q\ge0$ 且仅有限多个不为零。这由每个有限商都是循环群，以及不同素数坐标的有限商阶互素得到。指数正好为 $\prod_{q\in P}q^{e_q}$，且对应扩张皆循环。

在特征零下，先构造伽罗瓦群为 $C$ 的 $\mathbf Q$-扩张 $L$。奇素数 $q$ 的塔取 $\mathbf Q(\zeta_{q^{e+1}})$ 的唯一 $q^e$ 次子域，$q=2$ 的塔取 $\mathbf Q(\zeta_{2^{e+2}})$ 的最大实子域。分圆伽罗瓦群给出嵌套的循环层，每座塔的群为 $\mathbf Z_q$。在不同素数的塔中取有限层时，次数互素，故各有限层的复合的群为直积。取 $q\in P$ 的所有塔的复合便得 $L$。在 $\operatorname{Gal}(L/\mathbf Q)$ 中取每个坐标为 $1$ 的元 $\tau$，延拓为 $\sigma\in\operatorname{Gal}(\overline{\mathbf Q}/\mathbf Q)$。整数幂 $k\mapsto\sigma^k$ 通过各有限商延拓为 $\widehat{\mathbf Z}$ 到 $\overline{\langle\sigma\rangle}$ 的连续同态。把它限制在 $\widehat{\mathbf Z}$ 中的子群 $C$，复合到 $\operatorname{Gal}(L/\mathbf Q)=C$ 的限制映射，得到恒等映射，因为在整个 $\widehat{\mathbf Z}$ 上该复合就是取 $P$ 中的坐标。于是 $C$ 的像是与 $C$ 同构的闭子群。取其在 $\overline{\mathbf Q}$ 中的固定域，即得到与正特征构造相同的次数集合。空集 $P$ 对应代数闭域。

---
