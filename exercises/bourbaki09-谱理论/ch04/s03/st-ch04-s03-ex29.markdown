## 题面

设 $n$ 与 $m$ 是整数，$\mathrm{U} \subset \mathbf{R}^n$ 与 $\mathrm{V} \subset \mathbf{R}^m$ 是开集。我们沿用上一个习题的记号。设 $u$ 是从 $\mathcal{D}(\mathrm{U})$ 到 $\mathcal{D}'(\mathrm{V})$ 中的连续线性映射。

**a)** 存在唯一的连续线性形式 $\widetilde{\kappa}$ ，它定义在子空间 $\mathcal{D}(\mathrm{U})\otimes \mathcal{D}(\mathrm{V})$ （$\mathcal{D}(\mathrm{U}\times \mathrm{V})$ 的）上，使得 $\widetilde{\kappa} (\varphi \otimes \psi) = \langle u(\varphi),\psi \rangle$ 对所有 $(\varphi ,\psi)$ （$\mathcal{D}(\mathrm{U})\times \mathcal{D}(\mathrm{V})$ 中的）成立。

**b)** 存在广义函数 $\kappa(u)$ （在 $U \times V$ 上）延拓 $\widetilde{\kappa}$ ，并且映射 $u \mapsto \kappa(u)$ （从 $\mathcal{L}(\mathcal{D}(U), \mathcal{D}'(V))$ 到 $\mathcal{D}'(U \times V)$ 中的）是连续的。

**c)** 映射 $\kappa$ 是双射（“施瓦茨核定理”；为证明 $\kappa$ 的满射性，给定 U × V 上的广义函数 $\eta$ ，把 $u(\varphi)$ 定义为 V 上的广义函数 $\psi \mapsto \langle \eta, \varphi \otimes \psi \rangle$ 。）

## 解答

设 $B_u(\varphi,\psi)=\langle u\varphi,\psi\rangle$。

**(a, b) 核的构造。** 对固定紧支撑的两个 Fréchet 空间，$B_u$ 分别连续，因此共同连续（由 Baire 定理或一致有界原理）。于是存在有限阶范数控制
$$
|B_u(\varphi,\psi)|\le C\,p_r(\varphi)\,p_s(\psi)
$$
在这两个紧支撑台阶上成立。

先对支撑在一个紧含于 $U\times V$ 的开盒乘积中的 $\eta$，用第 28 题方法写成 $\sum_{j,k}c_{jk}(\theta e_j)\otimes(\zeta e_k)$。这里 $e_j,e_k$ 是相应周期盒的指数函数，$\theta,\zeta$ 是固定测试截断。定义核在 $\eta$ 上的值为 $\sum_{j,k}c_{jk}B_u(\theta e_j,\zeta e_k)$。上面的估计使 $B_u(\theta e_j,\zeta e_k)$ 以至多多项式速度增长，而 $c_{jk}$ 由分部积分估计迅速衰减，故绝对收敛，并受 $\eta$ 的某个有限阶一致导数半范数控制。对于乘积测试函数，展开分解为单独的两组 Fourier 展开，由共同连续性得到原配对。对一般紧支撑，分别在两个投影上取有限个局部单位分解，以小盒乘积分割上述定义。不同分割相容，因为各局部定义在乘积测试函数上相同，而以固定较大紧支撑作上述逼近能检验等式。所得连续泛函就是 $\kappa(u)$，其在代数张量积上的限制给出 (a) 的连续性与唯一性。

再证 $u\mapsto\kappa(u)$ 连续。赋算子空间有界收敛拓扑。固定 $\mathcal D(U\times V)$ 的一个有界集，先做同样的有限盒分割。在一盒内，其 Fourier 系数族在所有迅速衰减半范数中一致有界。可选 $R_m\uparrow\infty$，使每个 $m\ge1$ 对该族有
$$
\sup_\eta\sum_{|(j,k)|\ge R_m}|c_{jk}(\eta)|(1+|(j,k)|)^{2m}\le2^{-m}.
$$
采用 $|(j,k)|=\max(|j|,|k|)$，令 $d(j)$ 为满足 $R_m\le|j|$ 的最大 $m$（若无则为零），$a_j=(1+|j|)^{-d(j)}$，对 $k$ 同样取 $b_k$。两族 $a_j\theta e_j$、$b_k\zeta e_k$ 在各自测试函数空间有界，而按 $R_m\le|(j,k)|<R_{m+1}$ 分组，上式表明 $\sum|c_{jk}(\eta)|/(a_jb_k)$ 对整个测试族一致有界。因此核在该测试族上的强半范数，由有限个形如 $\sup_{\varphi\in P,\psi\in Q}|B_u(\varphi,\psi)|$ 的半范数控制，其中 $P,Q$ 为有界测试集。这正给出所需连续性。

**(c)** 若 $\eta\in\mathcal D'(U\times V)$，定义 $\langle u(\varphi),\psi\rangle=\langle\eta,\varphi\otimes\psi\rangle$。在任何固定的两个紧支撑台阶上，其绝对值由两个有限阶半范数之积控制。故对固定 $\varphi$ 得到分布，且对 $V$ 上的任一有界测试族，把第二半范数取一致上界即可证明 $u$ 在每个 $U$ 的台阶上连续到强对偶。由归纳极限拓扑，$u$ 本身连续。构造给出 $\kappa(u)=\eta$；反之核唯一决定每个 $u(\varphi)$ 的所有配对，所以 $\kappa$ 单射。

---
