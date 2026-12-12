## 题面

a) 证明：若 $f$ 是 $\mathbf{S}_1$ 到 $\mathbf{R}^n$ 中的连续映射，则 $f$ 可以延拓为 $\mathbf{B}_2$ 到 $\mathbf{R}^n$ 中的连续映射[把点 $tx \in \mathbf{B}_2$ （ $t \geqslant 0$ ，$x \in S_1$ ）映为 $tf(x)$ ]。

b) 由此推出：若 $f$ 是 $\mathbf{S}_1$ 到 $\mathbf{S}_n$ 中的连续映射，满足 $f(\mathbf{S}_1) \neq \mathbf{S}_n$ ，则 $f$ 可以延拓为 $\mathbf{B}_2$ 到 $\mathbf{S}_n$ 中的连续映射[利用一个其顶点不属于 $f(\mathbf{S}_1)$ 的球极投影]。(*)

## 解答

**(a)** 定义 $F(0)=0$，$F(tx)=tf(x)$，其中 $x\in\mathbf S_1$、$0<t\le1$。离原点连续。因为 $\mathbf S_1$ 紧，$\|f\|$ 有上界 $M$，故 $\|F(tx)\|\le tM$，在原点也连续。

**(b)** 取遗漏点 $p\in\mathbf S_n$，球极射影给 $\mathbf S_n\setminus\{p\}\simeq\mathbf R^n$。先在坐标中用 (a) 延拓，再用逆射影回到球面。所得连续映射甚至仍遗漏 $p$。

---
