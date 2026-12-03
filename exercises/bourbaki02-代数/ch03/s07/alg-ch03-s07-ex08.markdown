## 题面

设 E 是一个自由 A-模。

(a) 证明在 $\mathbf{T}^n (\mathbf{E})$ 中， $\mathfrak{J}_n''$ （第 1 号）是一个自由子 A-模，等于自同态 $z\mapsto a.z$ 的核，并且有一个补，该补是自由 A-

模；因此 $\bigwedge E$ 典范同构于 $\mathsf{A}_n^{\prime \prime}(\mathbf{E})$ 。若此外在 A 中方程 $2\xi = 0$ 蕴含 $\xi = 0$ ，则 $\mathsf{A}_n^{\prime \prime}(\mathbf{E}) = \mathsf{A}_n^{\prime}(\mathbf{E})$ 。

\*(b) 设 A 是特征为 p > 0 的域，且 $p \neq 2$ 。则 $\mathbf{A}_{p}^{\prime}(\mathbf{E}) = \mathbf{A}_{p}^{\prime\prime}(\mathbf{E})$ 在 $\bigwedge^{p} E$ 中的典范像为零。

(c) 设 $\mathbf{A}$ 是特征为 2 的域。则 $\mathbf{A}_n^\prime (\mathbf{E}) = \mathbf{S}_n^\prime (\mathbf{E}),$ $\mathbf{A}_n''(\mathbf{E}) = \mathbf{S}_n''(\mathbf{E})$ ，但一般地 $\mathbf{A}_n^\prime (\mathbf{E})\neq \mathbf{A}_n''(\mathbf{E})\cdot *$

## 解答

设 $E$ 的基为 $(e_i)$，选定基指标的全序。对 $T^n(E)$，按基张量各指标的多重集分解为直和。记 $a=\sum_{\sigma\in\mathfrak S_n}\operatorname{sgn}(\sigma)\sigma$。

**(a)** 若多重集中有重复指标，则每个该类基张量均被 $a$ 消去，因为交换两个相等的指标位置会将求和项配成符号相反的对。并且每个该类基张量在外幂中为零，因为交换相邻因子后，可把相同因子放在一起。在包含 $n$ 个不同指标的分量中，取它们按升序排成的基张量 $t$。任何排列 $\sigma t$ 的斜对称化都为 $\operatorname{sgn}(\sigma)a(t)$，而 $a(t)$ 在 $t$ 处的系数为 $1$。因此该分量上 $a$ 的核有基

$$
\sigma t-\operatorname{sgn}(\sigma)t\qquad(\sigma\ne1),
$$

并以 $At$ 为自由补模。外幂中也恰好满足这些关系，因为有序无重复的外积构成一组基。因此全空间上 $\ker a=\mathfrak J_n''$，且该核和所述补模都自由。斜对称化遂诱导典范同构 $\bigwedge^n E\simeq\operatorname{im}a=A_n''(E)$。这里次数为 $n$ 的外幂是题中同构的定义域。

再设 $2$ 在 $A$ 中无非零零化元。若 $z$ 属于符号特征子模 $A_n'(E)$，则它在含重复指标的基张量处的系数被 $2$ 零化，因为有奇置换固定该基张量。因此这些系数全为零。在无重复指标的每个分量，其各系数由一个系数按排列符号确定，故该分量是 $a(t)$ 的倍数。于是 $A_n'(E)=A_n''(E)$。

**(b)** 设 $\pi:T^p(E)\to\bigwedge^pE$ 为投影，则 $\pi(\sigma z)=\operatorname{sgn}(\sigma)\pi(z)$，故 $\pi(a(z))=p!\pi(z)=0$。因为特征 $p\ne2$，(a) 已表明 $A_p'=A_p''$，所以所述典范像为零。

**(c)** 在特征 $2$ 中，符号恒为 $1$，所以符号特征子模就是对称不变子模 $S_n'$，而斜对称化等于对称化，其像为 $S_n''$。取 $n=2,E=Ae$，则 $e\otimes e$ 属于 $A_2'$，但 $a$ 在 $T^2(E)$ 上作用为乘以 $2$，其像为零。因此一般 $A_n'\ne A_n''$。

---
