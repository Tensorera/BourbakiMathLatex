## 题面

**第 7 题**

假定所有李代数及其上的模均在 $k$ 上有限维；从 §3 起，假定 $k$ 的特征为零。

设 $\mathfrak{g}$ 是 $\mathfrak{gl}(\mathrm{V})$ 的李子代数。设 $m, n$ 是两个整数 $\geq 0$ ，W 与 $\mathrm{W}'$ 是 $\mathbf{T}^m(\mathrm{V}) \otimes \mathbf{T}^n(\mathrm{V}^*)$ 的两个向量子空间，其中 $\mathrm{V}^*$ 是 V 的对偶。假设 $\mathrm{W}' \subset \mathrm{W}$ ，且 W 与 $\mathrm{W}'$ 在 $\mathfrak{g}$ 于 $\mathbf{T}^m(\mathrm{V}) \otimes \mathbf{T}^n(\mathrm{V}^*)$ 上的自然表示下稳定。证明 W 与 $\mathrm{W}'$ 此时在 $e(\mathfrak{g})$ 下稳定。若用 $\pi$ 表示 $e(\mathfrak{g})$ 由此在 $\mathrm{W/W}'$ 上给出的表示，证明 $\pi e(\mathfrak{g})$ 是 $\pi(\mathfrak{g})$ 的可分解包络（利用定理 1）。

推出 $\operatorname{ad} e(\mathfrak{g})$ 是 $\operatorname{ad} \mathfrak{g}$ 在 $\mathfrak{gl}(\mathfrak{g})$ 中的可分解包络。

## 解答

令 $\rho$ 为 $T^m(V)\otimes T^n(V^*)$ 的自然表示。对 $x\in\mathfrak g$，其矩阵 Jordan 分量满足 $\rho(x_s)=\rho(x)_s,\ \rho(x_n)=\rho(x)_n$（第一章 §3 第 3 题）。右侧是 $\rho(x)$ 的多项式，所以保持 $W,W'$。由本节定理 1 推论 3，$e(\mathfrak g)$ 由这些分量生成，故 $W,W'$ 对其稳定。

Jordan 分解与稳定子空间限制及商相容，因为一个交换的半单、幂零分解在限制和商上仍具同样性质。因此在 $W/W'$ 上，$\pi(x_s),\pi(x_n)$ 正是 $\pi(x)$ 的两个分量。再次用包络的生成描述，$\pi(e(\mathfrak g))=e(\pi(\mathfrak g))$。最后取 $m=n=1$，将混合张量空间识别为 $\operatorname{End}(V)$，取 $W=\mathfrak g,\ W'=0$。其作用为交换子，所得即为 $\operatorname{ad}(e(\mathfrak g))|_{\mathfrak g}$ 是 $\operatorname{ad}\mathfrak g$ 在 $\mathfrak{gl}(\mathfrak g)$ 中的可分解包络。

---
