## 题面

**a)** 设 E 是一个 Riesz 空间，μ 是 E 上的一个正线性形式，使得关系 μ(| x|) = 0 蕴含 x = 0；于是 μ(| x|) 是 E 上的一个范数，我们假设 E 赋此范数后是完备的。由此推出 E 是完全格序的（Ch. II, §2, 习题 8 e)）。从而（Ch. II, §1, 习题 12 与 13）存在一个局部紧空间 X，它是一族 (Kα) 紧 Stone 空间之和，使得 E 同构于 X 上的一个包含空间 K(X) 的连续数值函数（无论有限与否）所成的空间。把 E 与这个空间等同起来，μ 在 K(X) 上的限制就是 X 上的一个正测度。试证：E 典范地同构于空间 L¹(μ)；更精确地说，对每个定义在 X 上的 μ-可积函数 g，存在一个且仅一个函数 f ∈ E，它关于测度 μ 与 g 等价（注意 E 的每个元素 ≥ 0 都是 K(X) 的元素的一个递增序列的上确界，且 K(X) 在 L¹(μ) 中稠密）。

**b)** 由 a) 推出：对每个紧空间 K，存在一个局部紧空间 S（一族紧 Stone 空间的拓扑和）及 S 上的一个正测度 $\nu$（其支集等于 S），使得 K 上的测度所成的完全格序空间 $\mathcal{M}(\mathrm{K})$（赋以范数 $\|\mu\|$）同构于 $\mathcal{L}^{1}(\nu)$（考虑线性形式 $\mu\mapsto\mu(\mathrm{K})$，在 $\mathcal{M}(\mathrm{K})$ 上）。

## 解答

**a)** 在题给表示中，暂记 $E$ 上的正线性形式为 $m$，$C_c(X)$ 上的测度为 $\mu$。对 $f\in E_+$，令 $\mathcal D=\{\phi\in C_c(X):0\le\phi\le f\}$。它按最大值有向，且逐点上确界为 $f$：在 $f(x)>a>0$ 时，可在开集 $\{f>a\}$ 内取 $C_c$ 函数，在 $x$ 为 $a$ 且介于零与 $a$。令 $s=\sup_{\phi\in\mathcal D}m(\phi)\le m(f)$，并取 $\phi_n\in\mathcal D$ 递增使 $m(\phi_n)\to s$（先选择逼近项，再取有限最大值）。由于非负差的范数等于其 $m$ 值，$\phi_n$ 在 $E$ 中柯西，故收敛到 $f_0\in E$，且 $f_0\le f$。这里用到 Banach 格的正锥闭，这可由 $|x^+-y^+|\le|x-y|$ 直接得到。

对每个 $\phi\in\mathcal D$，$\max(\phi_n,\phi)\in\mathcal D$，故
\[
\|(\phi-\phi_n)^+\|=m(\max(\phi,\phi_n))-m(\phi_n)\le s-m(\phi_n)\to0.
\]
取极限得 $\phi\le f_0$。因 $\sup\mathcal D=f$，故 $f=f_0$ 且 $m(f)=s$。$f$ 下半连续，故 $\mu^*(f)=\sup_{\phi\in\mathcal D}\mu(\phi)=m(f)$。同理对 $f-\phi_n\in E_+$，其上积分等于 $m(f-\phi_n)\to0$，这使 $f$ 为 $\phi_n$ 的 $L^1$ 极限，因而可积。对一般 $f\in E$ 用正、负部分，得到 $f\mapsto[f]_\mu$ 的线性格同态，且等距，因为 $\mu(|f|)=m(|f|)$。它的像由完备性闭，并包含稠密的 $C_c(X)$ 的类，所以等于 $L^1(\mu)$。单射正给出所述代表唯一性。

**b)** 在实有号测度的 Banach 格 $\mathcal M(K)$ 上取 $m(\lambda)=\lambda(K)$。它正且 $m(|\lambda|)=\|\lambda\|$，故满足 a) 的假设。应用 a) 及其中的表示，得到所述紧 Stone 空间之和 $S$ 和正测度 $\nu$。每个非空开集内可取非零非负 $C_c$ 函数 $\phi$，由范数的正定性 $\nu(\phi)=m(\phi)>0$，因而 $\operatorname{supp}\nu=S$。分离的同构空间是 $L^1(\nu)$，或等价地是 $\mathcal L^1(\nu)$ 模掉几乎处处为零的函数；a) 给每个等价类唯一的所述代表。

---
