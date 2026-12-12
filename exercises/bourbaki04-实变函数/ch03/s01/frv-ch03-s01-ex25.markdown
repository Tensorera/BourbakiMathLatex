## 题面

\* 开圆盘 $\Delta$ （ $\mathbf{C}$ 中的）上的亚纯函数构成一个域 $\mathrm{M}(\Delta)$ 。$\mathrm{M}(\Delta)$ 的一个子域 F ，若满足 $u \in \mathrm{F}$ 蕴含 $\mathrm{D}u \in \mathrm{F}$ ，就称为 $\mathrm{M}(\Delta)$ 的一个微分子域。

a) 对每个多项式 $\mathrm{P}(\mathrm{X})=\mathrm{X}^{m}+a_{1}\mathrm{X}^{m-1}+\cdots+a_{m}$ （系数属于 $\mathrm{M}(\Delta)$ ），试证：存在一个开圆盘 $\Delta_{1}\subset\Delta$ （一般说来它与 $\Delta$ 不同心）和一个函数 $f\in\mathrm{M}(\Delta_{1})$ ，满足

$$
\Big (f (z) \Big) ^ {m} + a _ {1} (z) \Big (f (z) \Big) ^ {m - 1} + \dots + a _ {m} (z) = 0
$$

在点 $z \in \Delta_1$ （使 $f$ 与诸 $a_j$ 全纯者）处都成立。若 $F$ 是 $\mathbf{M}(\Delta)$ 的包含诸 $a_j$ 的子域，则称 $\mathbf{M}(\Delta_1)$ 中由 $f$ 与 F 中的函数在 $\Delta_{1}$ 上的限制生成的子域为把 P 的根 f 添加到 F 上而得到的域 $\mathrm{F}(f)$ 。这种措辞上的滥用不会引起混淆，因为限制映射 $g \mapsto g|\Delta_{1}$ （它把 F 映到子域 $\mathrm{M}(\Delta_{1})$ 上）是单射。若 F 是微分域，则 $\mathrm{F}(f)$ 也是微分域。

b) 对每个函数 $a \in \mathbf{M}(\Delta)$ ，试证：存在一个开圆盘 $\Delta_{2} \subset \Delta$ ，使得有一个函数 $g \in \mathbf{M}(\Delta_{2})$ 满足关系 $g'(z) = a(z)$ （在使 g 与 a 全纯的每一点 $z \in \Delta_{2}$ 处）。若 F 是 $\mathbf{M}(\Delta)$ 的包含 a 的子域，则称子域 $\mathrm{F}(g)$ （ $\mathbf{M}(\Delta_{2})$ 中由 g 与 F 中的函数在 $\Delta_{2}$ 上的限制生成者）为把原函数 $\int a dz$ 添加到 F 上而得到的域。若 F 是微分域，则 $\mathrm{F}(g)$ 也是微分域。

c) 对每个函数 $b \in \mathrm{M}(\Delta)$ ，试证：存在一个开圆盘 $\Delta_{3} \subset \Delta$ ，使得有一个 $h \in \mathrm{M}(\Delta_{3})$ 满足关系 $h'(z) = b(z)h(z)$ （在每一点 $z \in \Delta_{3}$ 处，只要 h 与 b 全纯且 $\neq 0$ ）。若 F 是 $\mathrm{M}(\Delta)$ 的包含 b 的子域，则称子域 $\mathrm{F}(h)$ （ $\mathrm{M}(\Delta_{3})$ 中由 h 与 F 中的函数在 $\Delta_{3}$ 上的限制生成者）为把原函数的指数式 $\exp\left(\int bdz\right)$ 添加到 F 上而得到的域。若 F 是微分域，则 $\mathrm{F}(h)$ 也是微分域。

d) 对 M( $\Delta$ ) 的每个子域 F 及每个系数属于 F 的多项式 P(X) = X $^{m}$ + a $_{1}$ X $^{m-1}$ + $\cdots$ + a $_{m}$ ，存在一个域 K ，它是把一些多项式的根逐次添加到 F 上而得到的，使得 K 是 F 的一个伽罗瓦扩张，并且有 P(X) = (X - c $_{1}$ ) \ldots{} (X - c $_{m}$ ) ，其中 c $_{i}$ 是属于 K 的亚纯函数（在适当的圆盘上）。若 F 是微分域，则有 ( $\sigma.g$ )' = $\sigma.g'$ ，对每个 g ∈ K 及 K 在 F 上的伽罗瓦群的每个元素 $\sigma$ 成立。*

## 解答

a) 对系数域 $\mathrm M(\Delta)$ 中的 $P$ 取一个首一不可约因子 $Q$。特征为零，所以 $Q$ 与 $\partial_XQ$ 互素，其判别式是非零亚纯函数。选取点 $z_0$，使 $P,Q$ 的系数及 $P/Q$ 的系数都全纯，且 $Q$ 的判别式在该点非零。$Q(z_0,X)$ 的任一根都是单根，复隐函数定理给出经过它的全纯根 $f(z)$，在 $z_0$ 的小圆盘上也有 $P(z,f(z))=0$。亚纯恒等定理给出限制映射的单射性。

若 $F$ 是微分域，取 $f$ 在 $F$ 上的首一最小多项式 $R(X)$。用 $R^{D}$ 表示只把各系数求导所得到的多项式。由 $R(f)=0$ 得
$$
f'=-R^{D}(f)/(\partial_XR)(f)\in F(f),
$$
分母非零是因为 $R$ 可分。和、积、商法则遂表明 $F(f)$ 是微分域。

b) 在 $a$ 的一个非极点附近取开圆盘。全纯函数 $a$ 在该盘上有全纯原函数 $g$，可将泰勒级数逐项积分得到。由于 $g'=a\in F$，和、积、商法则给出 $F(g)$ 的微分封闭性。

c) 同样先找全纯的局部原函数 $B$，再取 $h=e^B$，它处处非零且 $h'=bh$。这又给出 $F(h)$ 的微分封闭性。

d) 用 a) 取 $P$ 的一个根，除去相应的一次因子，随后在必要时缩小圆盘并重复。所得域是 $P$ 在 $F$ 上的分裂域，特征为零故为有限伽罗瓦扩张。若 $F$ 是微分域，各步保持微分封闭。任一 $F$-自同构 $\sigma$ 保持元素在 $F$ 上的最小多项式，因此将 a) 中用最小多项式给出的导数公式施加 $\sigma$，便得到 $(\sigma g)'=\sigma(g')$。

---
