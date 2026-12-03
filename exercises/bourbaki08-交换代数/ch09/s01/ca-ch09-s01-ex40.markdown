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

---
