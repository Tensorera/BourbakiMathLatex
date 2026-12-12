## 题面

**第 32 题**

设 A 是一个环。

**a)** $\Phi: \mathbf{A}^{\mathbf{J}} \to \mathbf{A}^{\mathbf{J}}$ 的核由元素 $a$ 组成，其中 $da_d = 0$（对每个 $d \in \mathbf{J}$）。

**b)** 假设对每个素数 $p$ 都给定了 A 的一个自同态 $\sigma_p$，使得 $\sigma_p(a) \equiv a^p$ mod. $p\mathbf{A}$（对每个 $a \in \mathbf{A}$）。则 $\Phi$ 的像由元素 $u$ 组成，其中 $u_{np} \equiv \sigma_p(u_n)$ mod. $p^{w_p(np)}\mathbf{A}$（对每个 $n \in \mathbf{J}$）。这个像是 $\mathbf{A}^{\mathbf{J}}$ 的子环，在 $f_n$ 与 $v_n$（对每个 $n \in \mathbf{J}$）下稳定。

**c)** 设 $q \in \mathbf{J}$。若在 A 中乘以 $q$ 是双射，则乘以 $q$ 在 $\operatorname{Ker}(\Phi)$ 与 $\operatorname{Im}(\Phi)$ 中仍是双射。

## 解答

这里的核表示鬼坐标全为零的原像。

**a)** 若每个 $d a_d=0$，则 $d a_d^{n/d}=0$ 对每个 $d\mid n$，故所有鬼分量为零。反过来按 $n$ 归纳，真因子的贡献已因假设为零，从 $\Phi_n(a)=0$ 得 $n a_n=0$。

**b)** 必要性由习题 31；反之按 $n$ 从小到大，就各已选真因子用习题 31 扩充第 $n$ 坐标，故得到所述像。每条同余在逐点环运算下保持，因为 $\sigma_p$ 是端同态。对 $f_q$，用原先在指标 $nq$ 的同余，其模数 $p^{w_p(npq)}$ 至少够用。对 $v_q$，若 $q\mid n$，用指标 $n/q$ 的同余再乘 $q$，模数增为 $p^{w_p(np)}$；若 $q\nmid np$，两项为零；若 $q\mid np$ 但 $q\nmid n$，则 $w_p(q)=w_p(np)$，可能非零的项自带足够的因子 $q$。因此像在两操作下稳定。

**c)** 对核逐坐标除 $q$，由 a) 保持。对像，若有 b) 的端同态，$q^{-1}$ 被它们固定，故逐坐标除 $q$ 保持所有同余。即使 $A$ 没有指定端同态，仍可在 $\mathbf Z[1/q][X_j:j\ge1]$ 中先用这个论证（取 $\sigma_p(X_j)=X_j^p$），对鬼向量 $\Phi(\mathbf X)$ 得到除以 $q$ 的鬼原像，再特化到所给的 $A$。唯一性由整个乘积中乘 $q$ 单射。

---
