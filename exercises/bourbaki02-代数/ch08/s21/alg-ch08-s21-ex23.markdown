## 题面

¶ 沿用上一习题的记号。设 $\mathbf{p} = (p_i)$ 与 $\mathbf{q} = (q_j)$ 是 $S_n$ 的两个元素。

a) 假设按字典序有 $\mathbf{p} > \mathbf{q}$。证明我们有 $a_{\mathbf{p}}xb_{\mathbf{q}} = 0$（对每个 $x \in \mathrm{A}$）。（归结为 $x = 1$ 的情形。注意若 $(\mathrm{P}_i), (\mathrm{P}_j')$ 表示与 $\mathbf{p}$ 相伴的分拆，而 $(\mathrm{Q}_k), (\mathrm{Q}_l')$ 表示与 $\mathbf{q}$ 相伴的分拆，则记 $s$ 为最小的整数 $n$，使得 $p_n \neq q_n$，我们有 $\operatorname{Card}(\mathrm{P}_s \cap \mathrm{Q}_1') \geqslant 2$；构造一个对换 $\tau$，使得 $a_{\mathbf{p}}\tau = a_{\mathbf{p}}$ 且 $\tau b_{\mathbf{q}} = -b_{\mathbf{q}}$。）

b) 由此推出，若 $p \neq q$，则 A-模 $V_{p}$ 与 $V_{q}$ 不同构（应用 a)，并利用把 $e_{\sigma}$ 映为 $e_{\sigma^{-1}}$ 的 A 的反自同构）。

c) 证明把序列 $\mathbf{p}$ 映为表示 $(\mathrm{V}_{\mathbf{p}})_{(\mathrm{K})}$ 的映射定义了一个从 $\mathcal{S}_n$ 到集合 $\mathcal{S}_{\mathrm{K}}(\mathfrak{S}_n)$（单 $\mathrm{K}[\mathfrak{S}_n]$-模的类所成的集合）的双射。d) 对 $\mathbf{p} \in \mathcal{S}_n$，用 $\overline{\mathbf{p}}$ 表示由 $\overline{p}_j = \mathrm{Card}(\mathrm{P}_j')$ 定义的序列（习题 22）。证明映射 $\mathbf{p} \mapsto \overline{\mathbf{p}}$ 是 $\mathcal{S}_n$ 的一个对合；A-模 $\mathrm{V}_{\overline{\mathbf{p}}}$ 同构于 $\mathrm{V}_{\mathbf{p}} \otimes_{\mathbf{Q}} \mathbf{Q}_{\varepsilon}$，其中 $\mathbf{Q}_{\varepsilon}$ 表示 $\mathbf{Q}$ 上与符号相伴的一维表示。

d) 描述与序列 $(1, \ldots, 1)$ 和 $(n)$ 相对应的表示，以及与序列 $(n - 1, 1)$ 相对应的表示。

## 解答

a) 只需对群元 $x=\sigma$ 证明。若每行 $P_i$ 与每个 $\sigma(Q_j')$ 至多交一点，那么前 $s$ 行总共至多包含 $\sum_j\min(s,|Q_j'|)=q_1+\cdots+q_s$ 个元素。取字典序首次不等处 $s$，左边 $p_1+\cdots+p_s$ 更大，矛盾。因此某交集含对换 $\tau$，且 $\tau\in\mathcal P_{\mathbf p}$、$\sigma^{-1}\tau\sigma\in\mathcal P'_{\mathbf q}$。于是 $a_{\mathbf p}\sigma b_{\mathbf q}=a_{\mathbf p}\tau\sigma b_{\mathbf q}=-a_{\mathbf p}\sigma b_{\mathbf q}$，故零。

b) 习题 22(e) 将 $c_{\mathbf p},c_{\mathbf q}$ 缩放成幂等元，所以相应同态空间由 $c_{\mathbf p}Ac_{\mathbf q}$ 给出。若 $\mathbf p>\mathbf q$，它包含于 $a_{\mathbf p}Ab_{\mathbf q}=0$；若反向排列，交换两者。故不能同构。

c) 特征零已知绝对单且两两不同构。一般 $n!$ 在 $K$ 可逆，22(c) 的系数证明可移到 $K$（$n\ge2$ 时 $2$ 可逆），22(e) 的整数 $\lambda$ 整除 $n!$，因此缩放幂等元仍有效。22(d) 与上面的非同构论证于是照用。中心按共轭类和成基，分裂半单代数的中心维数等于简单类型数；$\mathfrak S_n$ 的共轭类以循环类型即分拆计数，故所构造的类型恰好穷尽。

转置分拆交换行与列，且两次转置还原。用自动同构 $g\mapsto\varepsilon(g)g$ 扭表示，它把 $a_{\mathbf p}b_{\mathbf p}$ 变成（按转置方格重新编号后）$b_{\bar{\mathbf p}}a_{\bar{\mathbf p}}$。右乘 $b_{\bar{\mathbf p}}$ 给从后者左理想到 $Aa_{\bar{\mathbf p}}b_{\bar{\mathbf p}}$ 的非零映射：若 $bab=0$，则 $(ba)^2=0$，而反自同构 $g\mapsto g^{-1}$ 由 $(ab)^2=\lambda ab$ 给 $(ba)^2=\lambda ba\ne0$。两左理想同维（反自同构或矩阵乘法的秩给出，也可用反向右乘 $a$），所以同构。故得到符号扭转。

最后，$(n)$ 的行和给平凡模，$(1,\ldots,1)$ 的列反对称和给符号模。对 $(n-1,1)$，在通常置换模中令 $c$ 作用于第二行编号的基向量，得到非零的坐标和零向量，具体为 $(n-2)!((n-1)e_n-\sum_{i<n}e_i)$。由习题 6 的双传递判据，这个坐标和零子模不可约，故就是 $V_{(n-1,1)}$。

---
