## 题面

设 X、Y 是拓扑空间，且 $f: X \to Y$ 是连续映射。设 $(T, p)$ 是 Y-空间。X-空间上的典范下降数据 $\tau$ 在 $Z = X \times_{Y} T$ 上是有效的（IV，第 385 页，命题 1），典范映射 $Z/R_{\tau} \to T$ 是单射且连续的。然而，它不一定是满射，也不一定严格。

## 解答

规范下降数据把 $(x,t)$ 与 $(x',t')$ 等价起来当且仅当 $t=t'$。因此第二投影在商上诱导单射 $j:Z/R_\tau\to T$。它连续是因为商映射的泛性质；像为 $p^{-1}(f(X))$。规范同胚的判定可从开基直接验证：$Z=X\times_Y T$ 的开基由 $Z\cap(U\times V)$ 给出，其中 $U\subset X,V\subset T$ 开，而第二因子的逆像关于 $R_\tau$ 饱和。因此 $Z\to X\times_Y(Z/R_\tau)$ 的逆也连续，下降数据有效。

若 $T=Y$、$p=\operatorname{id}_Y$，且 $f$ 为从单点到二点离散空间的包含，则 $j$ 不满。若仍取 $T=Y$，令 $f:\mathbb R_{\mathrm{disc}}\to\mathbb R_{\mathrm{usual}}$ 为同一集合上的恒等，商 $Z/R_\tau$ 就是离散的 $\mathbb R$，且 $j$ 是连续双射而非同胚，故非严格。

---
