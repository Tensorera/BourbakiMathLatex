## 题面

**第 10 题** ¶

我们保留习题 9 的假设；我们假设复形 L 在次数 ≠ 0 处是正合的。

**a)** 证明包含关系 $V(\mathfrak{d}(d_{i+1})) \subset V(\mathfrak{d}(d_i))$ （对每个 $i \geqslant 1$ ）（注意由习题 8，素理想 p 不含 $\mathfrak{d}(d_i)$ 当且仅当 $A_{\mathfrak{p}}$-模 $(\operatorname{Coker} d_i)_{\mathfrak{p}}$ 是自由的）。

**b)** 我们现在假设 $\mathrm{H}_{0}(\mathrm{L})$ 的零化子不约化为零。证明有 $\mathrm{rg}(d_{1}) = \mathrm{rg}_{\mathrm{A}}(\mathrm{L}_{0})$ （若 f 是 $\mathfrak{o}(d_{1})$ 的一个可消去元素，则 $A_{f}$ -模 $\mathrm{H}_{0}(\mathrm{L})_{f}$ 依习题 8 是具有常秩的投射模，故必为零）；由此推出 $\mathrm{H}_{0}(\mathrm{L})$ 的支撑集是 $\mathrm{V}(\mathfrak{o}(d_{1}))$ 。

**c)** 我们置 $p = \text{prof}_A(\mathfrak{d}(d_1); A)$ 。证明有 $V(\mathfrak{d}(d_i)) = \text{Supp}(\mathbf{H}_0(L))$ （对 $1 \leqslant i \leqslant p$ ）（如 $a$ ) 的证明中那样推理，并注意：若一个素理想 $\mathfrak{p}$ （属于 $\mathrm{H}_0(L)$ 的支撑集）不含 $\mathfrak{d}(d_k)$ ，则将有 $\text{dp}_{\mathrm{A}_{\mathfrak{p}}} \, H_0(L)_{\mathfrak{p}} < k \leqslant \text{grade}_{\mathrm{A}_{\mathfrak{p}}} \, H_0(L)_{\mathfrak{p}}$ 。

## 解答

**a)** 由习题 9 的局部描述，$V(I_i)$ 就是底模的局部投射维数至少 $i$ 的点集。这些集合随 $i$ 增大递减。

**b)** $I_1$ 有正深度，Noether 情形可在其中选非零因子 $f$；一般情形可先忠实平坦加变量由 §1 习题 12 取得。底模的一个非零零化元在 $A_f$ 中保持非零。由习题 8，底模在 $A_f$ 上为恒秩 $b_0-r_1$ 的投射模。正秩的恒秩投射模必忠实，故该秩为零，即 $r_1=b_0$。满行子式生成底模的零阶 Fitting 理想，故支撑等于其零点集：在子式有单位处余核为零，反向模极大理想检验满射也使某子式可逆。

**c)** 沿用 b) 的假设。若 $\mathfrak p$ 在底模支撑内且不在 $V(I_i)$，其局部投射维数 $<i$。另一方面由第 9 题的深度条件与沿闭集深度，局部底模的 grade 至少 $\operatorname{prof}_A(I_1;A)=p$（其局部支撑点仍在 $V(I_1)$）。一般 grade 不超过投射维数，这和 $i\le p$ 矛盾。反向包含由 a) 得出。

---
