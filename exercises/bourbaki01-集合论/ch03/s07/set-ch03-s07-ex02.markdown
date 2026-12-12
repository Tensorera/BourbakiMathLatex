## 题面

让 $(\mathbf{E}_{\alpha}, f_{\alpha\beta})$ 是相对于一个有向指标集的集合逆系统，设 $E = \lim E_{\alpha}$ ，并且让 $f_{\alpha}: E \to E_{\alpha}$ 为对每个 $\alpha$ 而言的典范映射。证明：如果所有 $f_{\alpha\beta}$ 都是单射的，那么 $f_{\alpha}$ 是单射的。

## 解答

若 $x,y\in E$ 满足 $f_\alpha(x)=f_\alpha(y)$，对任意 $\beta$ 取共同上界 $\gamma\ge\alpha,\beta$。相容性给出
$$
f_{\alpha\gamma}(x_\gamma)=x_\alpha=y_\alpha=f_{\alpha\gamma}(y_\gamma).
$$
由 $f_{\alpha\gamma}$ 单射得 $x_\gamma=y_\gamma$，再投影到 $\beta$ 得 $x_\beta=y_\beta$。每个坐标都相等，所以 $x=y$。

---
