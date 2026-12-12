## 题面

令 D 为 C 中的单位圆盘，令 X 为 D 的一个子空间，且是 $S_{1}$ 的一个邻域。令 R 为 X 上的最粗等价关系：对于 $u, v \in S_{1}$，当且仅当点 $f(u)$ 和点 $f(v)$ 满足 $f(u) = f(v)$ 时，识别它们。令 $p\colon X \to X / R$ 为典范满射。令 $T$ 为紧拓扑空间，令 $f\colon S_1 \to T$ 为连续满射。置 $a = f(1)$，并记 $\alpha \in \pi_1(T, a)$ 为由 $t \mapsto f(e^{2\pi it})$ 给出的圈的道路类，它位于 $T$ 中。

**a)** 证明，存在唯一的从 T 到 X/R 的映射 $\sigma$，使得 $\sigma \circ f = p|_{\mathbf{S}_1}$。证明 $\sigma$ 将 T 同胚到其像 $p(\mathbf{S}_1)$。

**b)** 令 r 是满足 0 < r < 1 的实数；假设 X 是由 $z \in D$ 且满足 $r \leqslant |z| \leqslant 1$ 的点所成的集合。证明 X/R 同胚于 f 的映射柱。推出同态 $\sigma_{*}$ 是从 $\pi_{1}(T, a)$ 到 $\pi_{1}(X/R, p(1))$ 的群同构。

**c)** 假设 X = D。证明 X/R 同胚于 f 的映射锥。推出群同态 $\sigma_{*}\colon\pi_{1}(\mathrm{T},a)\to\pi_{1}(\mathrm{X}/\mathrm{R},p(1))$ 是满射，其核是 $\pi_{1}(\mathrm{T},a)$ 中包含 $\alpha$ 的最小正规子群。

**d)** 令 r 是满足 0 < r < 1 的实数；令 $X_{1}$ 为由 $z \in X$ 且满足 $|z| \leqslant r$ 的 z 所成的集合，令 $X_{2}$ 为由 $z \in D$ 且满足 $r \leqslant |z| \leqslant 1$ 的 z 所成的集合；假设 $X_{2} \subset X$。令 $\beta \in \pi_{1}(X_{2}, r)$ 为由 $t \mapsto re^{2\pi it}$ 给出的圈的道路类；令 $\delta \in \varpi_{p(r), p(1)}$ 为由 $t \mapsto p((1 - t)r + t)$ 给出的道路的道路类。

证明，存在唯一的群同态 $\mu$，从 $\pi_1(\mathrm{T},a)*\pi_1(\mathrm{X}_2,r)$ 到 $\pi_1(\mathrm{X} / \mathrm{R},p(1))$，它与同态 $\sigma_*$ 在 $\pi_1(\mathrm{T},a)$ 上一致，并与同态 $v\mapsto \delta^{-1}p_{*}(v)\delta$ 在 $\pi_1(\mathrm{X}_2,p(r))$ 上一致。证明 $\mu$ 是满射，且其核是包含 $\alpha \beta^{-1}$ 的最小正规子群。

## 解答

题面应理解为识别 $u,v\in S_1$ 当且仅当 $f(u)=f(v)$，并在 $X\setminus S_1$ 上不作识别。

**a)** $f$ 是从紧空间到 Hausdorff 紧空间的满射，故为商映射。$p|_{S_1}$ 经过它唯一分解成连续双射 $\sigma:T\to p(S_1)$。逆映射也连续：对 $S_1$ 中闭集 $F$，其在 $X$ 中的饱和集是 $f^{-1}(f(F))$，后者在 $S_1$ 乃至 $X$ 中均闭，因此 $p|_{S_1}$ 到像为闭映射。这正给 $\sigma$ 的同胚性。

**b)** 按径向坐标，环带是 $S_1\times I$。在外端径向层，按 $f$ 的纤维识别，所得商恰为映射柱 $(S_1\times I)\sqcup T/((u,1)\sim f(u))$。两种商由同一纤维关系给出，因此是同胚，$\sigma$ 对应于 $T$ 的典范包含。映射柱沿柱线向目标端形变收缩到 $T$，故得所述 $\sigma_*$ 同构。

**c)** 整个盘是 $S_1$ 的锥，外边界按 $f$ 粘到 $T$ 即为 $f$ 的映射锥。取内盘与外环领圈为两块略交叠的开覆盖，其内盘可缩、外块收缩至 $T$，交是开环带，其圆生成元送到 $T$ 的 $\alpha$。由范坎彭，$\sigma_*$ 满射，核为 $\langle\!\langle\alpha\rangle\!\rangle$。

**d)** 原题第二个因子应使用 $X_1$ 而非 $X_2$。否则取 $X=D$、$T=S_1$、$f=1_{S_1}$，其公式给 $\mathbb Z*\mathbb Z$ 商去识别两生成元，应是 $\mathbb Z$；但实际空间为盘，群平凡。

正确定理取 $\pi_1(T,a)*\pi_1(X_1,r)$，第二个因子中的 $\beta$ 指同一内边界圈在 $X_1$ 中的类。事实上，选 $\epsilon>0$ 足够小，用 $|z|<r+\epsilon$ 的部分与 $|z|>r+\epsilon/2$ 的部分（后者加上外边界的商像）构成开覆盖。第一块径向夹缩到 $X_1$；第二块径向推向外边界，收缩到 $T$。交是一个全环带，其圆分别送到 $X_1$ 中的 $\beta$ 和 $T$ 中的 $\alpha$。若 $X_1$ 还有不接内边界的道路分支，按群胚范坎彭，它们不影响基于 $p(1)$ 的群。外块中沿径线的基点运输由题给 $\delta$ 表示，故第二因子的入射为 $v\mapsto\delta^{-1}p_*(v)\delta$。范坎彭给唯一满同态及核 $\langle\!\langle\alpha\beta^{-1}\rangle\!\rangle$，正是改正因子后的说法。

---
