## 题面

**第 10 题**

在 § 2 的习题中，$p$ 是一个固定的素数。若 $a$ 是环 A 的理想，则用 $a^p$ 表示由元素 $a^p$（其中 $a$ 取遍 $a$）所生成的理想。

设 $k$ 是特征为 $p$ 的域，$(\xi_{\lambda})_{\lambda \in \Lambda}$ 是一个 $p$-基（$k$ 的），且对每个整数 $n \geqslant 1$，用 $C_n$ 表示 $\mathbf{W}_n(k)$ 的由 $\mathbf{W}_n(k^{p^{n-1}})$ 与诸元素 $\tau(\xi_{\lambda}) = [\xi_{\lambda}, 0, ..., 0]$（$\lambda \in \Lambda$）所生成的子环。对每个整数 $n \geqslant 1$，$\mathbf{W}_{n+1}(k)$ 到 $\mathbf{W}_n(k)$ 上的投影把 $C_{n+1}$ 映到 $C_n$ 中。用 C 表示 $\mathbf{W}(k)$ 的作为诸 $C_n$ 的逆极限的那个子环。

**a)** 设 n 是 $\geqslant 0$ 的整数。置 $\mathbf{A} = \mathbf{W}_{n+1}(k)$，并对每个整数 $i \geqslant 0$，用 $\rho_{i} = \rho_{n,i}^{A}$ 表示第 69 页习题 2 中定义的从 k 到 A 的映射。证明对 $a \in k$，有 $\rho_{i}(a) = V^{i}\tau(a^{p^{n}})$。由此推出，诸元素 $\rho_{i}(a)$（$a \in k$）生成 A 的子环 $\mathbf{W}_{n+1}(k^{p^{n}})$。

**b)** 设 $\tilde{\mathbf{C}}$ 是一个 $p$-环（以 $k$ 为剩余域）且长度无限，$(x_{\lambda})_{\lambda \in \Lambda}$ 是 $\tilde{\mathbf{C}}$ 中提升 $p$-基 $(\xi_{\lambda})_{\lambda \in \Lambda}$ 的元素族。利用第 70 页习题 4 证明：对每个整数 $n \geqslant 1$，存在唯一的环同态 $\varphi_n: \tilde{\mathbf{C}} \to \mathbf{W}_n(k)$，它通过过渡到商在 $k$ 上诱导恒等映射，且把 $x_{\lambda}$ 映到 $\tau(\xi_{\lambda})$ 上（对每个 $\lambda \in \Lambda$）。由第 69 页习题 3 推出，$\varphi_n$ 的像是 $\mathbf{C}_n$。

**c)** 诸映射 $(\varphi_n)_{n\geqslant 1}$ 构成从 $\tilde{\mathbf{C}}$ 到诸 $C_n$ 中的映射的一个逆系统，且 $\varphi = \lim \varphi_n$ 是从 $\tilde{\mathbf{C}}$ 到 C 上的同构。对每个 $n\geqslant 1$，典范投影 $\mathbf{C}\to \mathbf{C}_n$ 把 $C_n$ 与 $\mathrm{C} / p^n\mathrm{C}$ 等同起来。

## 解答

**a)** 在特征 $p$ 的 Witt 环中 $p^i=V^iF^i$ 作为加法算子。因此
$$
\rho_i(a)=p^i\tau(a^{p^{n-i}})=V^i\tau(a^{p^n})
$$
对 $i\le n$ 成立，$i>n$ 时两边均零。$W_{n+1}(k^{p^n})$ 的每一元素均写为 $\sum_{i=0}^n V^i\tau(b_i)$，其中 $b_i\in k^{p^n}$，故恰为这些元素生成的子环。

**b)** 对 $W_n(k)$ 取 Verschiebung 滤过，满足习题 4 的条件（见习题 7）。习题 4 给出指定提升元与剩余同态的唯一 $\varphi_n$。依习题 3，源的截断由各 $\rho_{n-1,i}(a)$ 和 $x_\lambda$ 生成。由 a) 知前一批像生成 $W_n(k^{p^{n-1}})$，后一批像为相应的 Teichmüller 元，所以像恰是 $C_n$。

**c)** 截断后的同态保持指定的提升元和剩余同态，故由唯一性相容。$\varphi_n$ 的核恰为 $p^n\widetilde C$：$p^n$ 在目标为零，$p^{n-1}=V^{n-1}(1)$ 在目标非零，而 $\widetilde C$ 的每个非零理想是一个 $p$ 的幂理想。因此 $\widetilde C/p^n\widetilde C\simeq C_n$ 相容，取逆极限得所需的同构及商环描述。

---
