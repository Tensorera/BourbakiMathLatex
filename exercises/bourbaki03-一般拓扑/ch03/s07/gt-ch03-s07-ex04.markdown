## 题面

设 $G$ 是一个豪斯多夫拓扑群，$(H_{\alpha})$ 是 $G$ 的紧正规子群的一个族，它关于关系 $\supset$ 有向，且满足第 3 目的条件 (AP)。设 $(L_{\alpha})$ 是 $G$ 的闭子群的一个族，使得 $H_{\alpha} \subset L_{\alpha}$ 对每个 $\alpha \in I$ 成立，且 $L_{\alpha} = H_{\alpha}L_{\beta}$ 对 $\alpha \leqslant \beta$ 成立，并令 $L = \bigcap_{\alpha} L_{\alpha}$ 。试证 $L_{\alpha} = H_{\alpha}L$ 对每个 $\alpha$ 成立（利用命题 3）。

## 解答

固定 \(\alpha\) 及 \(x\in L_\alpha\)。由 \(L_\alpha=H_\alpha L_\beta\)，当 \(\beta\ge\alpha\) 时，紧陪集 \(H_\alpha x\) 与闭集 \(L_\beta\) 相交。由于 \((L_\beta)\) 随指标递减，这些交集在 \(H_\alpha x\) 中有有限交性质。故存在 \(y\in H_\alpha x\) 属于所有 \(\beta\ge\alpha\) 的 \(L_\beta\)。此指标部分共尾，所以 \(y\in L\)，而 \(x\in H_\alpha y\subset H_\alpha L\)。反向包含由 \(H_\alpha,L\subset L_\alpha\) 得到。

---
