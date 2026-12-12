## 题面

**第 40 题**

设 A 是一个环。设 $\mathbf{J} = \mathbf{P} \times \mathbf{Q}$ 是幺半群 J 分解为子幺半群 P 与 Q 之积的一个分解（于是它们由其所含的素数生成）。假设每个 $q \in \mathbf{Q}$ 在 A 中可逆，从而在 U(A) 中也可逆（第 52 页，习题 35, e)）。a) 对每个 $a \in \mathrm{U(A)}$，级数

$$
\varepsilon_ {\mathbf {Q}} (\boldsymbol {a}) = \sum_ {q \in \mathbf {Q}} \frac {\mu (q)}{q} \mathbf {V} _ {q} \mathbf {F} _ {q} (a),
$$

其中 $\mu$ 表示默比乌斯函数（LIE, II, 第 71 页），对 U(A) = A $^{J}$ 的乘积拓扑收敛。于是这就定义了 U(A) 的加法自同态 $\varepsilon_{Q} = \sum_{q \in Q} \frac{\mu(q)}{q} V_{q} F_{q}$。对每个 $n \in J$，映射 $\Phi_{n} \circ \varepsilon_{Q}$（从 U(A) 到 A 中的映射）等于 0（若 $n \notin P$），而等于 $\Phi_{n}$（若 $n \in P$）。b) 对每个 $q \in Q$（$q \neq 1$），有

$$
\varepsilon_ {\mathbf {Q}} \mathbf {V} _ {q} = 0 = \mathbf {F} _ {q} \varepsilon_ {\mathbf {Q}}.
$$

（利用 A, 第 52 页，习题 36, c)）。

**c)** 证明 $\varepsilon_{\mathbf{Q}}$ 是一个幂等元，其像是诸 $\mathbf{F}_{q}$（$q \in \mathbf{Q}, q \neq 1$）的核的交。

对 $m \in \mathbf{J}$ 与 $a \in \mathbf{A}$，计算 $\varepsilon_{\mathrm{Q}} \mathrm{V}_{m} \tau(a)$。由此推出 $\varepsilon_{\mathrm{Q}}$ 的核是形如 $\sum_{n \in \mathrm{Q}} \mathrm{V}_{n} \tau(a_{n})$ 的元素（$a_{n} \in \mathbf{A}$）所成的集合。子集 $\varepsilon_{\mathrm{Q}} \mathrm{U}(\mathrm{A})$（$\mathrm{U}(\mathrm{A})$ 的子集）在加法与乘法下稳定。赋以这两个运算后，它是一个交换环，单位元为 $\varepsilon_{\mathrm{Q}}(1_{\mathrm{U}(\mathrm{A})})$，且映射 $\varepsilon_{\mathrm{Q}}: \mathrm{U}(\mathrm{A}) \to \varepsilon_{\mathrm{Q}} \mathrm{U}(\mathrm{A})$ 是环同态。

**d)** 对每个 $q \in Q$，令 $e_{q} = \frac{1}{q} V_{q} \varepsilon_{Q} F_{q}$。证明我们有 $e_{q}^{2} = e_{q}$ 与 $e_{q} e_{q'} = 0$（当 $q \neq q'$ 时），且对每个 $a \in U(A)$，我们有

$$
(*) \quad \boldsymbol {a} = \sum_ {q \in Q} e _ {q} (\boldsymbol {a}),
$$

其中和式对 U(A) 的乘积拓扑收敛。（对于 (*)，化归到 $a = X \in \mathrm{U}(\mathbf{R}[\mathbf{X}])$ 的情形，这里 R 是由分母属于 Q 的有理数所构成的 Q 的子环。这时只需应用 $\Phi$，并验证 (*) 在 $\mathbf{R}[\mathbf{X}]^{\mathbf{J}}$ 中的类似式，它可由公式 $\Phi_{pq} \circ e_{q'} = \Phi_{pq} \delta_{qq'}$（若 $p \in P$，$q \in Q$，$q' \in Q$）得出。

子集 $e_q \mathrm{U(A)}$（$\mathrm{U(A)}$ 的子集）在加法与乘法下稳定。赋以这两个运算后，它是一个交换环，单位元为 $e_q(1_{\mathrm{U(A)}})$，且映射 $e_q: \mathrm{U(A)} \to e_q \mathrm{U(A)}$ 是环同态。

**e)** 对每个 $q \in \mathbf{Q}$，有 $\mathbf{F}_q e_q = \varepsilon_{\mathbf{Q}} \mathbf{F}_q$ 与 $\left(\frac{1}{q} \mathbf{V}_q\right) \varepsilon_{\mathbf{Q}} = e_q \left(\frac{1}{q} \mathbf{V}_q\right)$。由此推出 $\boldsymbol{a} \mapsto \mathbf{F}_q(\boldsymbol{a})$

是环同构 $e_q\mathrm{U(A)}\to \varepsilon_{\mathrm{Q}}\mathrm{U(A)}$，其逆为 $\pmb {a}\mapsto \frac{1}{q}\mathbf{V}_q(\pmb {a})$

**f)** 证明典范投影 $\pi_{\mathbb{P}}: \mathrm{U}(\mathrm{A}) \to \mathrm{U}_{\mathbb{P}}(\mathrm{A})$（习题 39）定义了环同构 $\varepsilon_{\mathbb{Q}} \mathrm{U}(\mathrm{A}) \to \mathrm{U}_{\mathbb{P}}(\mathrm{A})$。由此推出一个从 U(A) 到 $\mathrm{U}_{\mathbb{P}}(\mathrm{A})^{\mathbb{Q}}$ 上的环同构，它把 $a$ 映到 $(\pi_{\mathbb{P}} \varepsilon_{\mathbb{Q}} \mathrm{F}_{q}(a))_{q \in \mathbb{Q}}$（对每个 $a \in \mathrm{U}(\mathrm{A})$）。

**g)** 若 A 是一个 Q -代数，则可取 $\mathbf{P} = \{1\}$ 与 $\mathbf{Q} = \mathbf{J}$。由此得到环同构 $\mathrm{U}(\mathrm{A}) \to \mathrm{A}^{\mathbf{J}}$，它不是别的，正是 $\Phi$。

$h)$ 设 $\mathbf{P} = \{p^n | n \in \mathbb{N}\}$，其中 $p$ 是素数。于是每个素数 $q \neq p$ 都在 A 中可逆。我们得到一个环同构 $\mathrm{U(A)} \to \mathrm{W(A)}^{\mathrm{Q}}$（参见习题 39, $d$））。

我们以 $\omega_{\mathrm{A}}$ 表示从 W(A) 到 U(A) 中的映射，它经由 U(A) 与 $\mathrm{W(A)}^{\mathbf{Q}}$ 之间的同构，对应于 W(A) 按第一个分量在 $\mathrm{W(A)}^{\mathbf{Q}}$ 中的嵌入。

## 解答

以下可在无整数挠的泛环 $R[\mathbf X,\mathbf Y]$ 比较鬼分量，再特化；$R$ 是把 $\mathbf Q$ 型指标中所含素数在 $\mathbf Z$ 中倒置得到的环（此处 $\mathbf Q$ 表示指标子幺半群）。所有求和在每个有限截断上有限，故逐坐标仍是可特化的恒等式。

**a)** $V_q$ 的第 $n$ 坐标只有 $q\mid n$ 时才可能非零。除以 $q$ 可在 $V_q$ 前施行，因 $V_q$ 与整数倍相容且 $q$ 可逆。因此有限截断只用有限多个 $q$。第 $n$ 鬼分量为
$$
\Phi_n(a)\sum_{q\mid n,\ q\in\mathbf Q}\mu(q).
$$
该和等于 $1$ 当 $n$ 的 $\mathbf Q$ 部分是 $1$，其余为零，得结论。

**b)** 在鬼层，$\varepsilon$ 只留 $\mathbf P$ 指标，而 $V_q$ 只在 $q$ 的倍数有鬼分量，二者不交。$F_q\varepsilon$ 的鬼分量读取 $qn$，也不在 $\mathbf P$ 中。故两式成立。

**c)** 幂等性由鬼投影；像包含于各 $F_q$ 的核之交由 b)。反过来，若 $a$ 在这些核中，则定义 $\varepsilon a$ 的和只有 $q=1$ 项可能非零，故 $a=\varepsilon a$。若 $m\notin\mathbf P$，可分解 $m=m_0q$、$q>1$，由 b) 得 $\varepsilon V_m\tau(a)=0$。若 $m\in\mathbf P$，则 $F_q,V_m$ 交换，且 $F_q\tau(a)=\tau(a^q)$，所以
$$
\varepsilon V_m\tau(a)
=\sum_{q\in\mathbf Q}\frac{\mu(q)}q V_{qm}\tau(a^q).
$$
故核恰是 $\sum_{m\notin\mathbf P}V_m\tau(a_m)$ 的集合，原文指标若写为 $m\in\mathbf Q$ 则遗漏一般倍数并包含 $m=1$。为证准确等式，注意在泛环由鬼分量比较有 $\pi_{\mathbf P}\varepsilon=\pi_{\mathbf P}$（用截断鬼映射单射），故 $\ker\varepsilon\subseteq\ker\pi_{\mathbf P}$。后者按习题 37 对坐标逐项展开，恰为所说的那些和；前面每个此类项都被 $\varepsilon$ 杀掉，故反包含也成立。鬼投影保持积并有幂等单位像，故像成环且 $\varepsilon$ 为到像的环同态。

**d)** 若 $n=pq'$（$p\in\mathbf P$、$q'\in\mathbf Q$），由 a) 直接算得 $\Phi_n e_q=\delta_{q,q'}\Phi_n$：先由 $V_q$ 要求 $q\mid n$，再由 $\varepsilon$ 要求 $n/q\in\mathbf P$。因此 $e_q$ 是各分块的正交投影，其和为恒等。和在每个有限截断仍只有有限项，因为输出支撑局限于 $q$ 的倍数。每个 $e_q$ 也保持乘积，其像的单位元为 $e_q(1)$，同理可见。

**e)** 两个交换式从 $F_qV_q=q$ 和 $\varepsilon^2=\varepsilon$ 直接得到。在各自的像上，$F_q$ 与 $q^{-1}V_q$ 互逆。因 $F_q$ 保环运算且为这两个像间的双射，所得为环同构。

**f)** $\pi_{\mathbf P}\varepsilon=\pi_{\mathbf P}$ 且二者同核，结合 $\varepsilon^2=\varepsilon$ 得 $\pi_{\mathbf P}$ 在其像上为同构。d) 给 $U(A)$ 到 $\prod_{q\in\mathbf Q}e_q U(A)$ 的分解，逆从任意家庭求可收敛和；各正交分块的逐点环运算与此相容。再用 e) 和本段第一同构，各分量为 $\pi_{\mathbf P}\varepsilon F_q$。

**g)** $\mathbf P=\{1\}$ 时 $\pi_{\mathbf P}=\Phi_1$ 且 $\pi_{\mathbf P}\varepsilon=\pi_{\mathbf P}$，第 $q$ 分量即 $\Phi_1F_q=\Phi_q$。

**h)** $\mathbf P$ 为 $p$ 的幂时，由习题 39 得 $U_{\mathbf P}(A)=W(A)$。代入 f) 得分解；$W(A)$ 作为第一分量嵌入对应的 $\omega_A$ 即由 $\pi_{\mathbf P}$ 的限制同构逆回来，像为 $\varepsilon U(A)$。

---
