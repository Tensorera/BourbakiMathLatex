## 题面

设 $\mathbf{G}$ 为离散群。我们称 $\mathbf{G}$ 为可赋均值的群，如果存在线性型 $u$ ，它定义在 $\ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ 上（I, p. 4），使 $u(x) \geqslant 0$ 对 $x \geqslant 0$ 成立，$u(1) = 1$ ，且 $u(\gamma(s)x) = u(x)$ 对所有 $s \in \mathbf{G}$ 与所有 $x \in \ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ 成立（其中 $(\gamma(s)x)(t) = x(s^{-1}t)$ 对所有 $t \in \mathbf{G}$ 成立）（在左平移下不变）。

**a)** 若令 $\check{x} = x(t^{-1})$ （对 $x\in \ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ 与 $t\in \mathbf{G}$ ），且线性型 $u$ 在左平移下不变，则线性型 $v:x\mapsto u(\check{x})$ 在右平移下不变，换言之，$v(\delta (s)x) = v(x)$ 对所有 $s\in \mathbf{G}$ 与所有 $x\in \ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ 成立（其中 $(\delta (s)x)(t) = x(ts)$ 对所有 $t\in \mathbf{G}$ 成立）。令 $\mathrm{F}_x(s) = u(\delta (s)x)$ （其中 $s\in \mathbf{G}$ ，$x\in \ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ ），则 $\mathrm{F}_{\gamma (t)x}(s) = \mathrm{F}_x(s)$ 与 $\mathrm{F}_{\delta (t)x}(s) = \mathrm{F}_x(st)$ 对所有 $t\in \mathbf{G}$ 成立；由此推出，线性型 $w$ 在 $\ell_{\mathbf{R}}^{\infty}(\mathbf{G})$ 上由 $w(x) = v(\mathrm{F}_x)$ 定义，它在左平移与右平移下都不变，且 $w(x)\geqslant 0$ 对 $x\geqslant 0$ 成立，并有 $w(1) = 1$ 。

\* **b)** 设 K 为非空紧空间，$\Gamma$ 为 K 到自身的全体同胚组成的群的一个子群。证明若 $\Gamma$ 上可以定义均值，则存在 K 上的质量为 1 的测度 $\mu \geqslant 0$ ，它在 $\Gamma$ 下不变。（若 $a \in K$ ，考虑这样的线性映射：它把每个连续实函数 $f$ （$\mathbf{K}$ 上的）对应到函数 $\sigma \mapsto f(\sigma(a))$ （属于 $\ell_{\mathbf{R}}^{\infty}(\Gamma)$ ）。

**c)** 设 $\mathbf{E}$ 为 $\mathbf{R}$ 上的 Hausdorff 拓扑向量空间，$\mathbf{K}$ 为 $\mathbf{E}$ 的非空紧凸子集。设 $\Gamma$ 为 $\mathbf{K}$ 到自身的连续仿射变换组成的群。证明若 $\Gamma$ 上可以定义均值，则存在一点 $b \in \mathbf{K}$ 使 $\sigma(b) = b$ 对所有 $\sigma \in \Gamma$ 成立。（利用 $b$ ) 并考虑 $\mu$ 的重心。）

**d)** 证明离散群 G 上可以定义均值，当且仅当在 G 连续作用的每个非空紧空间 K 上都存在在 G 下不变的非零测度 $\mu$ 。（若 $E = \overline{\mathcal{K}(G)}$ ，考虑 $E' = \ell_{\mathbf{R}}^{1}(G)$ 中的单位球 B，赋以 $\sigma(E', E)$ ，并把每个元素 $x \in \ell_{\mathbf{R}}^{\infty}(\mathbf{G}) = E''$ 对应到它在 B 上的限制。）若 G 可数，则只需上述性质对每个紧可度量化 K 成立即可。 *

## 解答

**a)** 变量取逆把左平移变成右平移，故 $v$ 右不变。左右平移交换，故 $F_{\gamma(t)x}(s)=u(\gamma(t)\delta(s)x)=F_x(s)$。而 $\delta(s)\delta(t)=\delta(st)$，所以 $F_{\delta(t)x}(s)=F_x(st)$。应用 $v$ 的右不变性即得 $w$ 的双边不变性；正性及 $w(1)=1$ 直接跟随。

**b)** 固定 $a\in K$。以左不变均值作用于 $g\mapsto f(g a)$，得到 $C(K;\mathbf R)$ 上归一化的正线性型。Riesz 表示给概率测度 $\mu$。若把 $f$ 与某个 $h$ 的作用复合，对应的群上函数通过左平移 $g\mapsto hg$ 得到，均值不变，故 $\mu$ 不变。

**c)** 在局部凸情形，可取 b) 的不变概率的重心，连续仿射映射保持重心，故得固定点。一般 Hausdorff 拓扑向量空间可用有限平均来证明。给有限个 $s\in\Gamma$ 和 $\eta>0$，存在有限支撑概率 $p$ 于 $\Gamma$，使所有 $\|\gamma(s)p-p\|_1\le\eta$。这可独立地由分离证明：若零不在这些差的向量组成的凸集的范数闭包中，则有有限个有界函数组成的分离泛函，对每个 $p$ 的测试值严格正；取点质量得到一条处处严格正且有统一正下界的平移差之和，与不变均值矛盾。固定 $a\in K$ 并取 $b_p=\sum_g p(g)\,g a$。把两个概率之差分为正负两部，每部质量至多 $\eta/2$；由凸性 $s b_p-b_p$ 属于 $(\eta/2)(K-K)$（系数不足时可用同一 $K$ 点填平）。由于 $K-K$ 紧而有界，这对每个固定 $s$ 都在趋细的有限集和 $\eta\downarrow0$ 的网中趋零。在紧 $K$ 取一簇点，再用各 $s$ 连续，得到共同固定点。

**d)** 正向用 b)（也可直接对 $G$ 而非其作用像取均值）。反向取 $\ell^\infty(G)$ 的状态空间，即归一化正线性型全体，赋以弱星拓扑。它非空且紧，$G$ 的对偶作用连续。若其上有不变非零正测度，归一化后对每个 $f$ 平均连续坐标 $\nu\mapsto\nu(f)$，便得到不变均值。若给的是不变的有符号或复测度，先取总变差。若 $G$ 可数，对任意有限组函数取由它们所有平移及 $1$ 所生成的闭实代数。它可分，故其状态空间弱星紧且可度量，可由同一做法得到其不变状态。用 Hahn–Banach 保持范数延拓到 $\ell^\infty(G)$，范数与在 $1$ 的值同为 $1$ 保证正性。这使全体状态空间中关于任意有限组函数和群元素的不变性约束可同时满足；由闭集的有限交性质，得到全体约束。

---
