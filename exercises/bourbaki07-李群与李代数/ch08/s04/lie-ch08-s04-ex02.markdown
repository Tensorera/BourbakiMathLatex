## 题面

**第 2 题** ¶

设基域 $k$ 的特征为零。

除非另有明确说明，李代数均假定为有限维的。

本段中所考察的李代数不一定是有限维的。

保留第3节的记号。设 m 是 a 的理想。

**a)** 令 $\alpha$ 和 $\beta$ 为 B 中两个不同的元素。假设当 N 充分大时，(ad $x_{\alpha})^{\mathrm{N}}x_{\beta}$ 属于 $\mathfrak{m}$。证明 $x_{\alpha \beta} \in \mathfrak{m}$。（将§1第2节的结果应用于 $\mathfrak{a} / \mathfrak{m}$，其中赋予适当的 $\mathfrak{sl}(2,k)$-模结构。）

**b)** 证明 $n + \theta n$ 是 a 的最小有限余维理想。证明它也是包含 $(\operatorname{ad} x_{\alpha})^{4}x_{\beta}$ 和 $(\operatorname{ad} x_{-\alpha})^{4}x_{-\beta}$ 的最小理想。

## 解答

**a)** 在 $\mathfrak a/\mathfrak m$ 取由 $x_\alpha,h_\alpha,x_{-\alpha}$ 定义的伴随 $\mathfrak{sl}_2$ 作用。$v=x_\beta\bmod\mathfrak m$ 的权为 $n(\beta,\alpha)=-r$，且被下降算子杀死，因为 $\beta\ne\alpha$。若 $v=0$ 立即有结论；否则题设使上升算子在 $v$ 上最终为零，故它生成有限维最低权模。由 §1 换最高和最低得到，最低权 $-r$ 的此模长 $r+1$，所以 $(\operatorname{ad}x_\alpha)^{r+1}v=0$。这就是 $x_{\alpha\beta}\in\mathfrak m$。

**b)** $\mathfrak n+\theta\mathfrak n$ 是双向 Serre 关系生成的理想，商为给定有限根系的分裂半单代数，故本身有限余维。若 $\mathfrak m$ 有限余维，商上的伴随 $h_\alpha$ 权空间只有有限多个权，而 $(\operatorname{ad}x_\alpha)^N x_\beta$ 的权随 $N$ 加 $2$，故最终为零；对负根方向同理。由 a) 得所有 Serre 元都在 $\mathfrak m$，给出最小性。再令 $\mathfrak m$ 为包含题定四次括号的最小理想，所有更高次括号自然也在其中，a) 给 $\mathfrak n+\theta\mathfrak n\subset\mathfrak m$。反边由 $-n(\beta,\alpha)\le3$ 得出，因为四次括号要么就是 Serre 元，要么是它的进一步括号。

---
