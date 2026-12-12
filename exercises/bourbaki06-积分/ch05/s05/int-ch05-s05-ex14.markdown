## 题面

设 $\theta$ 为空间 $\mathcal{L}^{\infty}(\mathrm{T},\mu)$ 上的一个线性形式；为使 $\theta$ 具有 $f\mapsto\int fg d\mu$ 的形式（其中 $g\in\mathcal{L}^{1}(\mathrm{T},\mu)$），必须且只需 $\theta$ 满足下列条件：$1^{\circ}$ 对每个 $\varepsilon>0$，存在 $\delta>0$，使关系 $\mu^{*}(\mathrm{A})\leqslant\delta$ 蕴含 $|\theta(h)|\leqslant\varepsilon$，对每个 $\mu$ -可测函数 $h$（$|h|\leqslant\varphi_{\mathrm{A}}$）；$2^{\circ}$ 对每个 $\varepsilon>0$，存在紧集 K，使对每个 $\mu$ -可积集 B $\subset$ T−K，有 $|\theta(\varphi_{\mathrm{B}})|\leqslant\varepsilon$。（利用 Lebesgue--Nikodym 定理。）

## 解答

必要性成立。若 \(\theta(h)=\int hg\,d\mu\)，对 \(|h|\le1_A\) 用 \(|\theta(h)|\le\int_A^*|g|\,d\mu\)，再用可积函数积分的绝对连续性得条件 1。给定误差，选紧 \(K\) 使 \(\int_{T\setminus K}|g|\) 小于误差，即得条件 2。

但题设的充分性不成立。取离散 \(T=\mathbf N_{>0}\) 的计数测度。普通极限泛函在收敛序列子空间上有界，由 Hahn–Banach 延拓成 \(\ell^\infty\) 上的连续线性泛函 \(\theta\)。它在每个有限支撑序列上为零，但 \(\theta(1)=1\)。取任意 \(\delta<1\) 即满足条件 1，因为只有空集的测度小于 \(1\)。所有可积集合都有限，故条件 2 即使取 \(K=\varnothing\) 也成立。若存在 \(g\in\ell^1\) 表示 \(\theta\)，对每个单点示性函数评价即得 \(g(n)=0\) 对所有 \(n\)，与 \(\theta(1)=1\) 矛盾。

一种充分的修正，是要求泛函已范数连续，并对每个 \(\epsilon>0\) 可取紧 \(K\)，使 \(|\theta(h)|\le\epsilon\) 对所有 \(|h|\le 1_{T\setminus K}\) 成立。此时在每个紧 \(K\) 上，\(A\mapsto\theta(1_A)\) 由条件 1 对小测度集一致连续，从有限可加升级为可数可加，且总变差由泛函范数控制。由 Radon–Nikodym 定理在 \(K\) 上有 \(L^1\) 密度，并由简单函数的一致逼近代表所有支撑在 \(K\) 的评价。取尾界趋零的递增紧集列并拼合其相容密度，可得全局可积密度；尾界保证也代表所有有界函数。

---
