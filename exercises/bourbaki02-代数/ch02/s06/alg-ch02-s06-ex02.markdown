## 题面

设 $(\mathbf{E}_{\alpha}, f_{\beta\alpha})$ 是 A-模的一个正向系统。证明 A-模 $\lim_{\rightarrow} E_{\alpha}$ 典范同构于直和 $\bigoplus_{\alpha} E_{\alpha} = F$ 关于子模 N 的商模，N 由形如 $j_{\beta}(f_{\beta\alpha}(x_{\alpha})) - j_{\alpha}(x_{\alpha})$ 的元素生成（对于每个有序对 $(\alpha, \beta)$ （满足 $\alpha \leqslant \beta$ ）以及所有 $x_{\alpha} \in E_{\alpha}$ ），其中诸 $j_{\alpha}: E_{\alpha} \to F$ 是典范单射。

## 解答

记 $q:F\to F/N$ 为投影，置 $i_\alpha=qj_\alpha$。关系的定义保证 $i_\beta f_{\beta\alpha}=i_\alpha$，所以它们是相容族。对任意 A-模 $T$ 及相容族 $g_\alpha:E_\alpha\to T$，由直和的泛性质有唯一 $g:F\to T$ 满足 $gj_\alpha=g_\alpha$。相容性使 $g$ 消去每个关系生成元，所以消去整个 $N$。它因而唯一降为 $\bar g:F/N\to T$，且 $\bar g i_\alpha=g_\alpha$。

这就是正向极限的泛性质，由唯一性给出所需典范同构。还可由该表示看出，在有向指标的情形，每个极限元素可用某一级的一个元素代表，因为有限多个指标可共同推进到一个后续指标。某一级元素的像为零恰当它在某个后续级变成零：若它在直和中属于 $N$，取一个超过该级及表示所用有限多个关系指标的级，映去以后所有关系项相消；反向直接用关系即可。

---
