## 题面

在本节习题中，除非另有说明，G 表示赋有左哈尔测度的局部紧拓扑群，该测度记为 $\mu$。

令 $n \in N$。确定 $R^{n}$ 的酉自守表示（即对每个离散子群 $\Gamma$，它们都是 $\Gamma$-自守的 $R^{n}$ 的表示）。

## 解答

对固定离散子群 $\Gamma\subset\mathbb R^n$，令 $V=\operatorname{span}_{\mathbb R}\Gamma$、$r=\dim V$。$\Gamma$ 是 $V$ 中的满格，故 $\Gamma\backslash\mathbb R^n\simeq (V/\Gamma)\times V^\perp$。阿贝尔群的不可约酉表示是一维连续特征标，由 Schur 引理可见每个群元素都必须作用为标量。$\mathbb R^n$ 的这些特征标就是 $\chi_\xi(x)=e^{2\pi i\langle\xi,x\rangle}$。

若该特征标作为子表示出现，则某个非零 $F$ 满足所有右平移等式 $\tau_xF=\chi_\xi(x)F$。因 $\Gamma$ 在商上作用恒等，有 $\chi_\xi|_\Gamma=1$，从而 $\chi_\xi$ 下降到商。将 $F$ 除以该下降特征标，所得 $L^2$ 元素平移不变，故是常数。可通过与紧支撑近似恒等元卷积得到连续的不变代表并取 $L^2$ 极限来验证。若 $r<n$，商的 Haar 质量无限，非零常数不平方可积，故无 $\Gamma$-自守不可约表示。若 $r=n$，商紧，恰好每个 $\xi\in\Gamma^*=\{\xi:\langle\xi,\Gamma\rangle\subset\mathbb Z\}$ 给出一个副本，其特征向量是下降的特征标函数。

这样就给出了对每个离散 $\Gamma$ 的分类。若把题中的「对每个」理解为同一个表示须同时对所有 $\Gamma$ 自守，则 $n>0$ 时取 $\Gamma=\{0\}$ 已排除全部表示；若仅要求同时对所有满格，其共同者只有 $\xi=0$ 的平凡表示。

---
