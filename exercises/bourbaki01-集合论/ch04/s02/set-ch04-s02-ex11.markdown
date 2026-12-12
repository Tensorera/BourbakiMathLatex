## 题面

让 $\Sigma$ 是结构的一个种类（在一个理论 $\mathfrak{G}$ 中），它只有一个基集。设 $s \in \mathrm{F}(x)$ 是典型的刻画，并且 $\mathbf{R}\{x, s\}$ 公理 $\Sigma$ . 设 $\mathbf{A}(x)$ 表示物种 $\Sigma$ 在 $x$ 上的结构之集. 设 $\sigma\{x, y, s, t\}$ 是一个满足条件的项 $(\mathrm{MO}_{\mathbf{I}}), (\mathrm{MO}_{\mathbf{II}})$ 以及以下条件：

$(MO_{\mathrm{III}}^{\prime})$ 给定两个集合 $E, E^{\prime}$ （在一个理论中 $C^{\prime}$ 该理论强于 $C$ ) 并赋予结构 $S, S^{\prime}$ 的物种 $\Sigma$ 分别地，如果 $f$ 是……的任意同构 $E$ 到上 $E^{\prime}$ ，那么 $f \in \sigma \{E, E^{\prime}, S, S^{\prime}\}$ .

(a) 让 $I_{x}$ 是 x 到自身的恒等映射。证明关系 $Q\{x, s, t\}$ :

$$
s \in \mathrm{A} (x) \quad \text { 且 } \quad t \in \mathrm{A} (x) \quad \text { 且 } \quad \mathrm{I} _ {x} \in \sigma \left\{x, x, s, t \right\} \cap \sigma \left\{x, x, t, s \right\}
$$

是 $s$ 与 $t$ 之间在 $\mathbf{A}(x)$ 上的等价关系. 设 $\mathbf{B}(x)$ 是商集 $\mathbf{A}(x)/\mathbf{Q}$ ，并且让 $\varphi_x$ 是……的典范映射 $\mathbf{A}(x)$ 到上 $\mathbf{B}(x)$ 。假设关系 $s' \in \mathbf{B}(x)$ 是可迁移的（参见附录中确保这一性质成立的条件），并令 $\Theta$ 表示具有典型刻画的结构的物种 $s' \in \mathfrak{P}(\mathbf{F}(x))$ 以及公理 $s' \in \mathbf{B}(x)$ .

(b) 让 $\overline{\sigma}\{x, y, s', t'\}$ 是所有映射的集合 $f \in \mathcal{F}(x, y)$ 满足以下关系： $s' \in \mathrm{B}(x)$ 并且 $t' \in \mathrm{B}(y)$ 并且存在 $s \in \mathrm{A}(x)$ 并且 $t \in \mathrm{A}(y)$ 使得 $s' = \varphi_x(s)$ 并且 $t' = \varphi_y(t)$ 并且 $f \in \sigma\{x, y, s, t\}$ “。证明，对于结构的物种 $\Theta$ ，项 $\overline{\sigma}$ 满足 $(\mathrm{MO}_{\mathbf{I}})$ , $(\mathrm{MO}_{\mathbf{II}})$ ，以及 $(\mathrm{MO}_{\mathbf{III}})$ 并且我们有

$$
\sigma \left\{x, y, s, t \right\} \subset \overline {{\sigma}} \left\{x, y, \varphi_ {x} (s), \varphi_ {y} (t) \right\}.
$$

## 解答

**(a)** 恒等态射给自反性，交换两结构给对称性，连续复合两个方向的恒等态射给传递性。若 $u:x\to y$ 为双射，$\tau_u$ 为结构迁移，那么
$s\,Q_x\,t\Longleftrightarrow\tau_u(s)\,Q_y\,\tau_u(t)$：在两个方向用结构同构 $u,u^{-1}$ 前后复合即可。因而由 $u$ 迁移一个等价类，所得恰是迁移代表的整个等价类，这也与题设可迁移性的假设相符。

**(b)** 若 $f$ 对一对代表为态射，则用首尾两个方向适当的恒等态射复合可知它对任意一对代表都为态射。因此能固定中间类的同一代表来复合，得到复合公理；恒等公理直接继承。$\Theta$ 的同构 $u$ 把源类迁移到目标类，故可选代表 $s,\tau_u(s)$，对它们 $u$ 为结构同构，进而为 $\bar\sigma$ 态射。反之若 $u$ 有逆 $\bar\sigma$ 态射，对任选代表 $s,t$，前后用 $u^{-1}:t\to s$ 或 $u:s\to t$ 与原来的迁移同构复合，可知 $\tau_u(s)$ 与 $t$ 间两个恒等都是 $\sigma$ 态射。于是 $u$ 迁移源类得到目标类，故为 $\Theta$ 同构。最后，任意 $f\in\sigma\{x,y,s,t\}$ 可用 $s,t$ 作见证，得到题末的包含式。

---
