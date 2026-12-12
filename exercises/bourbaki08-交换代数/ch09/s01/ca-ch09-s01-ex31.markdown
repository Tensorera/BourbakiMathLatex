## 题面

**第 31 题**

设 A 是一个环。设 $n\in\mathbf{J}$。设 $(a_{d})_{d\in\mathbf{J}_{n}-\{n\}}$ 是 A 的元素的一个族。令 $u_{d}=\Phi_{d}((a_{e})_{e\in\mathbf{J}_{d}})$（对 $d\in\mathbf{J}_{n}-\{n\}$），并设 $u_{n}$ 是 A 的一个元素。对每个素数 $p\in\mathbf{J}_{n}$，再设给定了 A 的一个自同态 $\sigma_{p}$，使得 $\sigma_{p}(a)\equiv a^{p}\text{ mod. } pA$（对每个 $a\in\mathbf{A}$）。则下列条件等价：

**a)** 存在 A 的元素 $a_n$，使得 $u_n = \Phi_n((a_d)_{d \in \mathbf{J}_n})$。

**b)** 对每个素数 $p \in \mathbf{J}_n$，有 $u_n \equiv \sigma_p(u_{n/p}) \mod p^{w_p(n)}\mathbf{A}$。

## 解答

令 $a_n$ 暂取 $0$，其余非相关坐标也可填零，记得到的第 $n$ 个鬼分量为 $v_n$。对每个素因子 $p\mid n$，由习题 29 再对 $\sigma_p(a_e)\equiv a_e^p\bmod pA$ 用习题 30(a) 的 $p$ 进版，得
$$
v_n\equiv \Phi_{n/p}(a^p)\equiv
\Phi_{n/p}(\sigma_p(a))=\sigma_p(u_{n/p})
\pmod {p^{w_p(n)}A}.
$$
换 $a_n$ 会把 $v_n$ 加上 $na_n$，所以 a) 等价于 $u_n-v_n\in nA$。而上式把 b) 识别为同一差属于所有 $p^{w_p(n)}A$；这些理想两两互素，交为其积 $nA$。若 $n=1$，没有条件，而 $a_1=u_1$ 总可取。

---
