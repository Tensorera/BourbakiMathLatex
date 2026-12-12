## 题面

设 G 是一个豪斯多夫拓扑群，X 是 G 连续地作用其上的一个豪斯多夫拓扑空间；设 $(\mathrm{H}_{\alpha})$ 是 G 的紧正规子群的一个族，它关于关系 $\supset$ 有向，且满足第 3 目的条件 (AP)。令 $X_{\alpha}$ 表示 $X/H_{\alpha}$ 。试证典范映射 $X \to \varprojlim X_{\alpha}$ 是一个同胚。

## 解答

记 \(q_\alpha:X\to X/H_\alpha\) 为轨道商映射。各 \(q_\alpha\) 连续且开，因为开集的饱和是其在 \(H_\alpha\) 下各平移的并。每个纤维是紧轨道，在豪斯多夫 \(X\) 中闭。

任一相容轨道族给出的纤维 \(F_\alpha\subset X\) 非空紧，随指标递减。在任一固定 \(F_{\alpha_0}\) 中对共尾部分用紧性，得到一个公共点。这证明典范映射满。

若 \(q_\alpha(x)=q_\alpha(y)\) 对所有 \(\alpha\) 成立，固定 \(\alpha_0\)，则各集合
\[
 H_\alpha\cap\{g:gx=y\}\qquad(\alpha\ge\alpha_0)
\]
在紧 \(H_{\alpha_0}\) 中闭、非空并有有限交性质，故有公共点。由 (AP) 及 \(G\) 豪斯多夫，\(\bigcap_\alpha H_\alpha=\{1\}\)，所以 \(x=y\)。

最后，对 \(x\) 的任一开邻域 \(U\)，由作用连续性，取单位邻域 \(V\subset G\) 和开邻域 \(W\ni x\)，使 \(VW\subset U\)。由 (AP) 可取 \(H_\alpha\subset V\)，于是 \(q_\alpha^{-1}(q_\alpha(W))=H_\alpha W\subset U\)。因 \(q_\alpha(W)\) 开，典范映射所诱导的逆极限拓扑给出 \(x\) 的这类任意小邻域。因此它是同胚。

---
