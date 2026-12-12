## 题面

设 X 是局部紧空间，局部紧群 H 在其中连续且适当地右作用。设 $\beta$ 是 H 上的左 Haar 测度，$\mu$ 是 X 上满足 $\geqslant0$ 的测度。设 h 是 X 上满足 $\geqslant0$ 的连续函数，且 $h^{b}=1$。若 f 是 X 上 $\mu$-可忽略的满足 $\geqslant0$ 的函数，则函数 $(x,\xi)\mapsto f(x)h(x\xi)$ 在 X×H 上是 $(\mu\otimes\beta)$-可忽略的。（存在递减的开集 $\Omega_{1},\Omega_{2},\ldots$，使得 $\mu(\Omega_{n})$ 趋于 0，且 f 在 $\Omega_{1}\cap\Omega_{2}\cap\cdots$ 之外为零。证明 $\int^{*}\varphi_{\Omega_{n}}(x)h(x\xi)d\mu(x)d\beta(\xi)\leqslant\mu(\Omega_{n})$，注意到函数 $(x,\xi)\mapsto\varphi_{\Omega_{n}}(x)h(x\xi)$ 是下半连续的。））

## 解答

取递降开集 $\Omega_n$，使 $\mu(\Omega_n)\to0$ 且 $f=0$ 于 $\bigcap_n\Omega_n$ 外。函数 $1_{\Omega_n}(x)h(x\xi)$ 非负下半连续，由下半连续函数的 Tonelli 公式及 $h^b=1$，
\[
\int^{*}1_{\Omega_n}(x)h(x\xi)\,d(\mu\otimes\beta)(x,\xi)
=\int_{\Omega_n}\left(\int_H h(x\xi)\,d\beta(\xi)\right)d\mu(x)
=\mu(\Omega_n).
\]
若用外积分定义，上式的上界已足够。令 $M=\bigcap_n\Omega_n$，则 $0\le1_M(x)h(x\xi)\le1_{\Omega_n}(x)h(x\xi)$ 对每个 $n$ 成立，故其外积分为零。因此 $\{(x,\xi):x\in M,\ h(x\xi)>0\}$ 是积测度零测，所求 $f(x)h(x\xi)$ 在此集外为零（约定 $0\cdot+\infty=0$），因而零测。

---
