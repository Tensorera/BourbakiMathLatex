## 题面

设 A 为一个交换环，

$$
\mathrm{M} ^ {\prime} \xrightarrow {u} \mathrm{M} \xrightarrow {v} \mathrm{M} ^ {\prime \prime} \longrightarrow 0
$$

一个 A-模的正合序列，并设 $n$ 为一个整数 $>0$ 。设 $L = \operatorname{Coker}(T^n(u))$ ，于是有正合序列

$$
\mathsf {T} ^ {n} (\mathbf {M} ^ {\prime}) \xrightarrow {\mathsf {T} ^ {n} (u)} \mathsf {T} ^ {n} (\mathbf {M}) \to \mathbf {L} \to 0.
$$

对集合 $\{1, 2, \ldots, n\}$ 的每个子集 J ，我们记

$$
\mathrm{P} _ {J} = \mathrm{N} _ {1} \otimes \mathrm{N} _ {2} \otimes \dots \otimes \mathrm{N} _ {n}, \quad \text { where } \mathrm{N} _ {i} = \mathrm{M} ^ {\prime} \text { if } i \in \mathrm{J}, \mathrm{N} _ {i} = \mathrm{M} \text { if } i \notin \mathrm{J}
$$

$(\mathbf{P}_{\varnothing}$ 因此等于 $\mathsf{T}^n (\mathbf{M}))$ 和

$$
\mathrm{Q} _ {\mathrm{J}} = \mathrm{N} _ {1} \otimes \mathrm{N} _ {2} \otimes \dots \otimes \mathrm{N} _ {n}, \quad \text { where } \mathrm{N} _ {i} = \mathrm{M} ^ {\prime} \text { if } i \in \mathrm{J}, \mathrm{N} _ {i} = \mathrm{M} ^ {\prime \prime} \text { if } i \notin \mathrm{J}
$$

$(Q_{\varnothing}$ 因此等于 $T^{n}(M^{\prime \prime})$ 。）对每个整数 $i$ （满足 $0 \leqslant i \leqslant n$），设 $P^{(i)}$ 表示 $T^{n}(M)$ 的子模，它由诸 $\mathbf{P}_{\mathbf{J}}$ （$\mathbf{J}$ 取遍满足 $\operatorname{Card}(\mathbf{J}) = i$ 的一切子集）的像的并集生成；并设 $\mathbf{L}^{(i)}$ 为 $\mathbf{P}^{(i)}$ 在 $\mathbf{L}$ 中的典范像。

(a) 证明存在一个典范的满同态

$$
\bigoplus_ {\operatorname{Card} (J) = i} Q _ {J} \rightarrow L ^ {(i)} / L ^ {(i + 1)}
$$

(参见 II, § 5, 第 6 号, 命题 6)。

(b) 若序列 $0 \to \mathbf{M}' \xrightarrow{u} \mathbf{M} \xrightarrow{v} \mathbf{M}'' \to 0$ 是正合的且分裂，证明在 (a) 中定义的同态是双射。

## 解答

**(a)** 对每个固定 $J$，把在 $J$ 中的因子用 $u$ 映到 $M$，其他因子保持不变，得到 $P_J\to P^{(i)}$。若任一 $j\notin J$ 的因子换成 $u(M')$ 中的元素，则其像已经属于 $P^{(i+1)}$。对这些因子使用张量积对商的右正合性，该映射通过 $Q_J$ 因子化到 $L^{(i)}/L^{(i+1)}$。各 $P_J$ 的像按定义共同生成，故这些典范映射的直和满射。

**(b)** 写 $M\simeq M'\oplus M''$，兼容 $u,v$。按哪些因子来自 $M'$ 展开张量积，得到 $\mathsf T^n(M)\simeq\bigoplus_J Q_J$。此时 $P^{(i)}$ 恰是 $|J|\ge i$ 的诸部分之和，而取余核 $L$ 只消去 $J=\{1,\ldots,n\}$ 的一项。因此当 $0\le i<n$ 时，所定义映射识别为直和各 $|J|=i$ 分量上的恒等，故双射。若也要求 $i=n$，则取 $L^{(n+1)}=0$ 后目标仍为零，源一般为 $T^n(M')\ne0$，故 (b) 的范围需为 $i<n$。

---
