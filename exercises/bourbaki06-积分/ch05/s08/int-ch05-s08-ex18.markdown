## 题面

记号与习题 17 相同，设 $\nu_{\iota}$ 为 $\mathrm{T}_{\iota}$ 上总质量等于 1 的正测度，且设 $\nu = \bigotimes \nu_{\iota}$。

**a)** 证明：若诸测度 $\nu_{\iota}$ 中有一个与具有同一指标的测度 $\mu_{\iota}$ 互奇异，则 $\nu$ 与 $\mu$ 互奇异。

**b)** 对每个 $\iota \in I$，写 $\nu_{\iota} = \mu_{\iota}' + \mu_{\iota}''$，其中 $\mu_{\iota}'$ 以 $\mu_{\iota}$ 为基，而 $\mu_{\iota}''$ 与 $\mu_{\iota}$ 互奇异（§5, 定理 3）；假设 $\mu_{\iota}' \neq 0$（对所有 $\iota \in I$）。证明：为使 $\nu$ 不与 $\mu$ 互奇异，必须且只需 $\mu_{\iota}'' = 0$ 除去一个可数指标族外成立，且乘积 $\mu' = \bigotimes_{\iota \in I} \mu_{\iota}'$ 是一个测度 $\neq 0$，以 $\mu$ 为基；此时 $\mu'' = \nu - \mu'$

与 $\mu$ 互奇异。（若对不可数无穷多个指标有 $\mu_{\iota}^{\prime\prime} \neq 0$，证明存在数 $\alpha$ 使 $0 < \alpha < 1$，且对可数无穷多个指标 $\iota_{n}$ 有 $\mu_{\iota_{n}}^{\prime}(T_{\iota_{n}}) \leqslant \alpha$；然后证明 $\mu$ 与 $\nu$ 互奇异（利用 $a$）；命题的第二部分利用习题 17 证明。）

## 解答

**a)** 取指标 $i$ 和 Borel 集 $S_i$ 使 $\mu_i(S_i)=0$ 而 $\nu_i(T_i\setminus S_i)=0$。对应柱集是 $\mu$ 零且承载 $\nu$，所以两者互奇异。

**b)** 对每个 $i$ 选 $\mu_i$ 零的 Borel 集 $S_i$ 承载 $\mu_i''$（若 $\mu_i''=0$，取空集）。写 $a_i=\mu_i'(T_i)$。若 $\prod_i a_i=0$，选有限集 $J_n$ 使 $\prod_{i\in J_n}a_i\to0$。$S=\bigcup_{i\in\bigcup_nJ_n}\operatorname{pr}_i^{-1}(S_i)$ 是 $\mu$ 零集，而
\[
\nu(T\setminus S)\le\prod_{i\in J_n}\nu_i(T_i\setminus S_i)=\prod_{i\in J_n}a_i\to0,
\]
故 $\nu$ 与 $\mu$ 互奇异。特别若有不可数个 $a_i<1$，某个 $\alpha<1$ 有无限多个 $a_i\le\alpha$，有限乘积的下确界即为零。

若 $\prod_i a_i>0$，则 $J=\{i:a_i<1\}$ 可数，取 $S=\bigcup_{i\in J}\operatorname{pr}_i^{-1}(S_i)$。在任一有限坐标连续函数上，$\mathbf1_{T\setminus S}\nu$ 的积分可由避开有限多个 $S_i$ 后取递减极限计算。先避开测试函数所依赖的坐标中的 $S_i$，这些坐标上的因子均换成 $\mu_i'$；其余被避开的坐标分别贡献总质量 $a_i$。极限正是 $\mu'$ 的积分。由稠密性，$\mathbf1_{T\setminus S}\nu=\mu'$，所以 $\nu-\mu'$ 总与 $\mu$ 互奇异。现在对 $\mu_i'=f_i\mu_i$ 应用习题 17，所得 $\mu'$ 或与 $\mu$ 互奇异，或是以 $\mu$ 为基的非零测度。前者使 $\nu$ 互奇异，后者恰给题中的非互奇异情形，且给出所述分解。

---
