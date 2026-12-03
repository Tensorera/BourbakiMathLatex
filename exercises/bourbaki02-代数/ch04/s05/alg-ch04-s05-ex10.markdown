## 题面

记 $k$ 为一个交换环，$E$ 为一个 $k$ -模。对每个整数 $p \geqslant 0$ 以及每个 $k$ -代数 $L$，我们用 $\gamma_{p,L}$ 表示 $L \otimes E$ 到 $L \otimes \Gamma_p(E)$ 中的映射，它由 $\gamma_p: L \otimes E \to \Gamma_p(L \otimes E)$ 与 $\Gamma_p(L \otimes E)$ 到 $L \otimes \Gamma_p(E)$ 上的典范同构复合而成（参见练习 2 和练习 7）。

a) 验证映射 $\gamma_{p,L}$ 构成 E 到 $\Gamma_p(E)$ 中的一个多项式律（练习 9），它是 $p$ 次齐次的；这条律在下文中将记作 $\boldsymbol{\gamma}_p$ 。证明对每个 $k$ -模 F 以及每个 $\sigma \in \operatorname{Hom}(\Gamma_p(E), F)$，映射 $\varphi_L = (\operatorname{Id}_L \otimes \sigma) \circ \boldsymbol{\gamma}_{p,L}$ 构成 E 到 F 的一个多项式律，它是 $p$ 次齐次的。这条律称为与 $\sigma$ 相伴的律。

设 $(x_{i})_{i\in I}$ 是 E 的一族元素，且 $(a_{i})_{i\in I}$ 是 L 中具有有限支撑的一族元素。证明

$$
\varphi_ {L} \left(\sum_ {i} a _ {i} \otimes x _ {i}\right) = \sum_ {\xi \in N ^ {(I)}, | \xi | = p} a ^ {\xi} \otimes \sigma (\gamma_ {\xi} (x))
$$

，其中 $|\xi| = \sum_{i} \xi(i), a^{\xi} = \prod_{i} a_{i}^{\xi(i)}$ 且 $\gamma_{\xi}(x) = \prod_{i} \gamma_{\xi(i)}(x_{i})$ 。

b) 设 $\varphi$ 是 E 到 k-模 F 中的 p 次齐次多项式律。证明存在唯一的线性映射 $\sigma$（从 $\Gamma_{p}(\mathrm{E})$ 到 F 中），使得 $\varphi$ 是与 $\sigma$ 相伴的律。（首先假设 E 以 $(x_i)_{i \in I}$ 为基；利用练习 9，证明在此情形存在唯一的映射 $\sigma \in \operatorname{Hom}(\Gamma_p(E), F)$，使得对每个代数 L 及每个由 L 中元素组成的有限支撑族 $(a_i)_{i \in I}$，练习 9 的关系式 (1) 成立。通过引入一个自由 $k$ -模 $E'$ 和一个满同态 $h: E' \to E$ 来处理一般情形。多项式律 $\varphi$ 与由 $h$ 定义的律的复合是 $E'$ 到 F 的一个多项式律，它相伴于一个线性映射 $\sigma': \Gamma_p(E') \to F$；证明 $\sigma'$ 是 $\Gamma_p(h)$ 与一个映射 $\sigma: \Gamma_p(E) \to F$ 的复合，且 $\varphi$ 相伴于 $\sigma$（参见练习 2， $f$）。）

## 解答

**(a)** 第 7 题的标量扩张同构在生成元上由同一公式给出，因而与含幺基代数同态相容。故 $\gamma_{p,L}$ 对 $L$ 自然。分幂的标量关系给出 $\gamma_{p,L}(au)=a^p\gamma_{p,L}(u)$，所以它是 $p$ 次齐次律。与 $\operatorname{Id}_L\otimes\sigma$ 复合仍有自然性和齐次性。

若 $u=\sum_i a_i\otimes x_i$，先在 $\Gamma_L(L\otimes E)$ 中应用分幂加法公式，再应用标量公式，得到 $\sum_{|\xi|=p}a^\xi\otimes\gamma_\xi(x)$。有限支撑保证求和中只有有限多项，常数项由空积给出。应用 $\operatorname{Id}_L\otimes\sigma$ 即得题式。

**(b)** 先设 $E$ 自由，以 $(x_i)$ 为基。对有限个基指标，取相互独立的变量 $T_i$，在通用输入 $\sum T_i\otimes x_i$ 上使用第 9 题。其展开的非零系数只出现在总次数 $p$，记相应系数为 $y_\xi$。扩大所取指标集后把新增变量置零，由自然性知相应 $y_\xi$ 不变，故对每个 $|\xi|=p$ 定义一致。由第 8 题，$\gamma_\xi(x)$ 是 $\Gamma_p(E)$ 的基，故可唯一规定 $\sigma(\gamma_\xi(x))=y_\xi$。由 (a) 与第 9 题 (a) 的代入式，所伴之律就是 $\varphi$，且唯一。

一般地，取自由模 $E'$ 和满射 $h:E'\to E$。将 $\varphi$ 对输入经 $\operatorname{Id}\otimes h$ 拉回，由自由情形得到 $\sigma':\Gamma_p(E')\to F$。按第 2 题 (f)，$\ker\Gamma_p(h)$ 由次数 $p$ 的单项式 $\gamma_j(r)\prod_i\gamma_{j_i}(x_i)$ 张成，其中 $j>0$、$r\in\ker h$、$j+\sum_i j_i=p$。在互异通用变量上，把该单项式视为对输入 $T_0r+\sum_i T_i x_i$ 应用 (a) 时 $T_0^j\prod_i T_i^{j_i}$ 的系数所对应的分幂项。拉回律对此输入的值与 $T_0$ 无关，因为 $h(r)=0$。因此 $\sigma'$ 消去每个这样的项，故下降到唯一 $\sigma:\Gamma_p(E)\to F$。

对任一 $L$，$L\otimes E'\to L\otimes E$ 满射，所以从拉回的等式和自然性得 $\varphi_L=(\operatorname{Id}_L\otimes\sigma)\gamma_{p,L}$。若有两种选择，拉回后因自由情形惟一而相同，又因 $\Gamma_p(h)$ 满射，它们本身相同。

---
