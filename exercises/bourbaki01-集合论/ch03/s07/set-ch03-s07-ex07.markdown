## 题面

设 I 是一个有向集，并令 $(\mathbf{E}_{\alpha}, f_{\beta\alpha})$ 是相对于I的一个集合直接系统。对于每个 $\alpha \in I$ ，让 $f_{\alpha}: E_{\alpha} \to E = \lim E_{\alpha}$ 为典范映射。在每一个 $E_{\alpha}$ 中，让 $R_{\alpha}$ 为等价关系 $f_{\alpha}(x) = f_{\alpha}(y)$ .

证明，每当 $\alpha \leqslant \beta$ 时，映射 $f_{\theta \alpha}$ 与等价关系 $\mathbf{R}_{\alpha}$ 和 $\mathbf{R}_{\beta}$ 相容。设 $\mathbf{E}_{\alpha}^{\prime} = \mathbf{E}_{\alpha} / \mathbf{R}_{\alpha}$ ，并令 $f_{\beta \alpha}^{\prime}$ 为从 $\mathbf{E}_{\alpha}^{\prime}$ 到 $\mathbf{E}_{\beta}^{\prime}$ 中的映射（过渡到商集后由 $f_{\beta \alpha}$ 诱导）。证明 $f_{\beta \alpha}^{\prime}$ 是单射，且 $(\mathbf{E}_{\alpha}^{\prime}, f_{\beta \alpha}^{\prime})$ 是一个集合直接系统，并定义一个从 $\mathbf{E}$ 到 $\lim_{\alpha \to 0} \mathbf{E}_{\alpha}^{\prime}$ 的典范双射。

## 解答

由于 $f_\beta f_{\beta\alpha}=f_\alpha$，有
$$
xR_\alpha y\quad\Longleftrightarrow\quad f_{\beta\alpha}(x)\,R_\beta\, f_{\beta\alpha}(y).
$$
正向给出诱导映射 $f'_{\beta\alpha}$，反向给出它的单射性。恒等及复合律从原过渡映射下降到商，故得直接系统。

$[x]_{R_\alpha}\mapsto f_\alpha(x)$ 把 $E'_\alpha$ 双射到 $f_\alpha(E_\alpha)\subset E$。这些单射与过渡相容，诸子集随指标增大而包含，且它们的并为 $E$。因此 $E$ 的元素 $f_\alpha(x)$ 可送到 $[x]_{R_\alpha}$ 在新直接极限里的类：若 $f_\alpha(x)=f_\beta(y)$，到共同上界 $\gamma$ 后，两像在 $R_\gamma$ 下等价，故所得类相等。反向由各上述单射诱导，且逐个代表检查为互逆。

---
