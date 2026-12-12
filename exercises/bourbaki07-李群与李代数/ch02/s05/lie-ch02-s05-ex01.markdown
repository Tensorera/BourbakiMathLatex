## 题面

**第 1 题**

在下列习题中，假设 §5 的假设和记号成立。F 表示自由群 $\mathrm{F}(\mathbf{X})$，g 表示从 F 到 Magnus 群 $\Gamma(\mathbf{X})$ 的唯一同态，满足 $g(x)=1+x$ 对所有 $x\in X$ 成立（参见~定理 1）。

给代数 $\mathbf{K}[\mathbf{F}]$（$\mathbf{F}$ 的代数）赋予由 $(\mathbf{I}^n)$（增广理想 $\mathbf{I}$ 的各次幂）组成的滤过（$\S 4$，习题 6）。

**(a)** 令 $\tilde{g}\colon \mathrm{K}[\mathrm{F}] \to \tilde{\mathrm{A}}(\mathrm{X})$ 为延拓 $g\colon \mathrm{F} \to \tilde{\mathrm{A}}(\mathrm{X})^*$ 的唯一代数同态。证明 $\tilde{g}$ 将 $\mathrm{I}^{\mathfrak{n}}$ 映到理想 $\tilde{\mathrm{A}}_{\mathfrak{n}}(\mathrm{X})$ 中（参见~第 1 号），并且在取商后定义同构 $\tilde{g}_{n}$，其从 $\mathrm{K}[\mathrm{F}]/\mathrm{I}^{\mathfrak{n}}$ 到 $\tilde{\mathrm{A}}(\mathrm{X})/\tilde{\mathrm{A}}_{\mathfrak{n}}(\mathrm{X})$。（利用 $\tilde{g}_{n}$ 的逆同态，借助从 $\mathrm{A}(\mathrm{X})$ 到 $\mathrm{K}[\mathrm{F}]$ 的同态，该同态将 $x$ 映为 $x - 1$，对所有 $x \in \mathrm{X}$ 成立。）推出 $\tilde{\mathrm{A}}(\mathrm{X})$ 同构于 $\mathrm{K}[\mathrm{F}]$ 关于由 $(\mathrm{I}^{\mathfrak{n}})$ 定义的拓扑的豪斯多夫完备化。

**(b)** 假设 $\mathbf{K} = \mathbf{Z}$。证明滤过 $(\mathrm{I}^{\mathrm{n}})$ 是分离的（使用命题 3 和 §4 的习题 6 (e)），并且由它定义的 $\mathbf{F}$ 的滤过（§4 的习题 6 (a)）与滤过 $(\mathbf{C}^{\mathrm{n}}\mathbf{F})$ 重合。推出 $\tilde{g}\colon \mathbf{Z}[\mathrm{F}] \to \hat{\mathrm{A}}_{\mathbf{Z}}(\mathrm{X})$ 是单射。

## 解答

**(a)** 增广理想 $I$ 由 $f-1$（$f\in F$）张成，而 $g(f)-1$ 的正次数从至少一次开始，故 $\tilde g(I^n)\subset\widehat A_n(X)$。反向以自由结合代数同态 $A(X)\to K[F]$ 将字母 $x$ 送到 $x-1$，则次数至少 $n$ 的项送入 $I^n$。所以它给出从 $\widehat A/\widehat A_n=A/\bigoplus_{j\ge n}A_j$ 到 $K[F]/I^n$ 的同态。两方向在生成元上复合为恒等（在群代数的商中既固定 $x$，也固定其逆），故互逆。对 $n$ 取逆极限，得到 $\widehat A$ 与所给滤过的 Hausdorff 完备化同构。

**(b)** 固定任一素数 $p$。本节命题 3 对这个固定 $p$ 给出自由群的剩余有限 $p$ 性。因此 §4 第 6 题 (e) 在固定素数这一充分假设下适用，得到 $\bigcap_n I^n=0$。又 (a) 说明 $f-1\in I^n$ 等价于 $g(f)-1\in\widehat A_n$；本节定理 2（$K=\mathbb Z$）断言后一条件恰为 $f\in C^nF$。所以两个群滤过重合，且 $\tilde g$ 的核为 $\bigcap_n I^n=0$。

---
