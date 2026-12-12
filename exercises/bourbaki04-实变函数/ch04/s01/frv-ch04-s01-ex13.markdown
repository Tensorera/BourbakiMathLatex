## 题面

\* a) 设 $\mathrm{I} = [t_0, t_0 + c]$ ，并设 $\omega$ 是一个连续实函数，$\geqslant 0$ ，定义在 $\mathrm{I} \times \mathbf{R}$ 上。设 $\mathrm{S}$ 是一个以 $\mathbf{x}_0$ 为中心的球，位于一个完备赋范空间 $\mathrm{E}$ 中，并设 $\mathbf{f}$ 是一个由 $\mathrm{I} \times \mathrm{S}$ 到 $\mathrm{E}$ 中的连续映射，使得对任意 $t \in \mathrm{I}$ 、$\mathbf{x}_1 \in \mathrm{S}$ 与 $\mathbf{x}_2 \in \mathrm{S}$ 有 $\| \mathbf{f}(t, \mathbf{x}_1) - \mathbf{f}(t, \mathbf{x}_2) \| \leqslant \omega(t, \| \mathbf{x}_1 - \mathbf{x}_2 \|)$ 。设 $\mathbf{u}$ 与 $\mathbf{v}$ 是 $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ 的两个积分，定义在 $\mathrm{I}$ 上，取值于 $\mathrm{S}$ ，且满足 $\mathbf{u}(t_0) = \mathbf{x}_1$ 、$\mathbf{v}(t_0) = \mathbf{x}_2$ ；设 $w$ 是 $z' = \omega(t, z)$ 的对应于点 ( $t_0, \| \mathbf{x}_1 - \mathbf{x}_2 \|$ ) 的最大积分 (exerc. 10)，假设它定义在 $\mathrm{I}$ 上；证明在 $\mathrm{I}$ 上有 $\| \mathbf{u}(t) - \mathbf{v}(t) \| \leqslant w(t)$ 。（设 $w(t, \varepsilon)$ 是 $z' = \omega(t, z) + \varepsilon$ 的对应于点 ( $t_0, \| \mathbf{x}_1 - \mathbf{x}_2 \|$ ) 的最大积分，其中 $\varepsilon > 0$ 足够小。证明 $\| \mathbf{u}(t) - \mathbf{v}(t) \| \leqslant w(t, \varepsilon)$ 对每个 $\varepsilon > 0$ 成立（用反证法）。）

b) 在 a) 的假设陈述中，把 I 换成区间 $I' = ]t_{0} - c, t_{0}]$ 。证明：若 w 是 $z' = \omega(t, z)$ 的对应于点 $(t_{0}, \| \mathbf{x}_{1} - \mathbf{x}_{2}\|)$ 的在这个区间上的最小积分，则 $\| \mathbf{u}(t) - \mathbf{v}(t) \| \geqslant w(t)$ 在 $I'$ 上成立（同样方法）。

## 解答

令 $d(t)=\|u(t)-v(t)\|$。$d$ 在紧子区间上绝对连续，且几乎处处满足
$$
|d'(t)|\le \|u'(t)-v'(t)\|\le\omega(t,d(t)).
$$
对连续函数的上微分比较也可用 $D^+d\le\omega(t,d)$，它由范数的三角不等式直接得出，并在相碰点适用。

**a)** 在任一题定紧区间上取扰动方程 $z'=\omega(t,z)+\varepsilon$ 的最大积分 $w_\varepsilon$，由习题 11 可取充分小的 $\varepsilon>0$，使之存在并在 $\varepsilon\to0$ 时一致趋于 $w$。初始时差为零，有严格的右上导数比较。若 $d$ 后来超过 $w_\varepsilon$，在一个正值分支的左端，二者相等而 $D^+(d-w_\varepsilon)\le-\varepsilon$，矛盾。取极限即得上界。

**b)** 改用时间 $s=t_0-t$，$d(t_0-s)$ 满足几乎处处的下微分不等式 $d_s'\ge-\omega(t_0-s,d)$，相应的右下 Dini 导数也满足此界。对反向方程的最小积分使用下扰动 $z_s'=-\omega(t_0-s,z)-\varepsilon$。把 a) 的比较用于 $-d$ 后令 $\varepsilon\to0$，得 $d(t)\ge w(t)$。

---
