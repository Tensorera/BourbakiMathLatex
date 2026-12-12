## 题面

**第 29 题**

设 A 是一个环。设 $n \in \mathbf{J}$，$p$ 是素数，$\boldsymbol{a} \in \mathbf{A}^{\mathbf{J}}$。建立关系式 $\Phi_{pn}(\boldsymbol{a}) = \Phi_n(\boldsymbol{a}^p) + p^w\Phi_m(f_{p^w}(\boldsymbol{a}))$，其中 $w = w_p(pn)$ 且 $pn = p^w m$。由此可得

$\Phi_{pn}(\boldsymbol{a}) \equiv \Phi_n(\boldsymbol{a}^p) \bmod p^{w_p(pn)}\mathrm{A}$，特别地有 $\Phi_{pn}(\boldsymbol{a}) \equiv \Phi_n(\boldsymbol{a})^p \bmod p\mathrm{A}$。

## 解答

把 $\Phi_{pn}(a)$ 按 $d\mid n$ 与 $d\nmid n$ 分组。前组是 $\sum_{d\mid n} d(a_d^p)^{n/d}=\Phi_n(a^p)$。余下的因子恰为 $d=p^w e$，$e\mid m$，故第二组是
$$
\sum_{e\mid m}p^w e\,a_{p^w e}^{m/e}
=p^w\Phi_m(f_{p^w}(a)).
$$
这给第一项同余。模 $p$ 后，Frobenius 保求和，且 $d^p=d$，故 $\Phi_n(a^p)\equiv\Phi_n(a)^p\bmod pA$，得第二式。

---
