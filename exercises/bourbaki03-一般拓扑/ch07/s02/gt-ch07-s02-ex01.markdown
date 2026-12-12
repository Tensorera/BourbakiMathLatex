## 题面

设 $\varphi$ 是 $\mathbf{R}^n$ 到 $\mathbf{T}^n$ 上的典范同态，$u$ 是 $\mathbf{R}^m$ 到 $\mathbf{R}^n$ 中的一个线性映射。要使 $\varphi \circ u$ 是 $\mathbf{R}^m$ 到 $\mathbf{T}^n$ 中的一个严格态射，必须且只须下列条件之一成立：

a) $\overline{u}^1 (\mathbf{Z}^n)$ 的秩为 $m$ ；或者

b) $u(\mathbf{R}^m)\cap \mathbf{Z}^n$ 的秩等于 $u(\mathbf{R}^m)$ 的维数。

## 解答

令 $V=u(\mathbf R^m)$、$\Gamma=V\cap\mathbf Z^n$。除去 $\ker u$，映射化为 $V\to\mathbf T^n$，其核为 $\Gamma$，故严格性等价于诱导双射 $V/\Gamma\to\varphi(V)$ 是同胚。

$\Gamma$ 离散。若其秩为 $\dim V$，则 $V/\Gamma$ 紧，故该连续双射至 Hausdorff 像为同胚。若映射严格，则像与局部紧群 $V/\Gamma$ 同胚，因而作为 Hausdorff 群 $\mathbf T^n$ 的局部紧子群必闭。确实，一个局部紧子群的紧邻域在环境中闭，它在某环境开邻域内包含子群闭包的交，故子群在闭包内开且闭。于是像紧，$V/\Gamma$ 也紧。若 $\Gamma$ 不张成 $V$，此商仍连续满射到非零实向量空间 $V/\operatorname{span}\Gamma$，与紧性矛盾。因此严格性恰等价于 (b)。

$u^{-1}(\mathbf Z^n)$ 包含 $\ker u$，且其商 $\Gamma$ 的整基可任取提升到 $\mathbf R^m$。提升的实跨度与 $\ker u$ 直和，故 $r(u^{-1}(\mathbf Z^n))=\dim\ker u+r(\Gamma)$。因此 (a) 与 (b) 等价。

---
