## 题面

设 $\mathrm{T},\mathrm{X},\mathrm{Y}$ 为三个局部紧空间，$\pi : \mathrm{T} \to \mathrm{X}$、$\pi': \mathrm{X} \to \mathrm{Y}$ 为普遍可测映射。则 $\pi' \circ \pi$ 普遍可测。（设 $\mu$ 为 $\mathrm{T}$ 上的正测度。为证 $\pi' \circ \pi$ 是 $\mu$ -可测的，化归于 $\mathrm{T}$ 紧且 $\pi$ 连续的情形，并利用 $\pi'$ 对 $\pi(\mu)$ 可测这一事实。）

## 解答

固定任意正测度 \(\mu\) 于 \(T\)、紧 \(L\subset T\) 和 \(\epsilon>0\)。由 \(\pi\) 对 \(\mu\) 可测，取紧 \(K\subset L\) 使 \(\mu(L\setminus K)<\epsilon/2\) 且 \(\pi|_K\) 连续。因 \(K\) 上限制测度有限，\(\pi|_K\) 对它适当。其像测度是 \(X\) 上的正 Radon 测度，所以 \(\pi'\) 对它可测，由普遍可测性。依本节命题 3，\(\pi'\circ\pi|_K\) 对 \(K\) 上限制测度可测。再取紧 \(K'\subset K\) 使 \(\mu(K\setminus K')<\epsilon/2\)，且复合限制连续。于是整体复合在每个紧集上有任意小测度亏损的连续限制，即对 \(\mu\) 可测。任意 \(\mu\) 均适用，故复合普遍可测。

---
