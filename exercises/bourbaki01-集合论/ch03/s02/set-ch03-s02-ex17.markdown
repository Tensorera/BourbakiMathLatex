## 题面

给定一个序数 $\alpha_0$ ，一个项 $f(\xi)$ 被称为（关于 $\xi$ 的）序数函数符号，定义于 $\xi \geqslant \alpha_0$ ，如果关系“ $\xi$ 是序数且 $\xi \geqslant \alpha_0$ ”蕴含关系“ $f(\xi)$ 是一个序数”； $f(\xi)$ 被称为正规的，如果关系 $\alpha_0 \leqslant \xi < \eta$ 蕴含 $f(\xi) < f(\eta)$ 并且，如果对于每个族 $(\xi_t)_{t \in I}$ （由序数 $\geqslant \alpha_0$ 组成），我们有 $\sup_{t \in I} f(\xi_t) = f(\sup_{t \in I} \xi_t)$ （参见练习 14 (d)）。

(a) 证明：对于每个序数 $\alpha > 0$ , $\alpha + \xi$ 和 $\alpha\xi$ 是为 $\xi \geqslant 0$ 定义的正规函数符号（利用练习 15 (f)）。

(b) 让 $w(\xi)$ 是一个定义在 $\xi \geqslant \alpha_0$ 上的序数函数符号，使得 $w(\xi) \geqslant \xi$ 并且使得 $\alpha_0 \leqslant \xi < \eta$ 蕴含 $w(\xi) < w(\eta)$ 。又设 $g(\xi, \eta)$ 是一个项，使得关系“ $\xi$ 和 $\eta$ 是序数 $\geqslant \alpha_0$ ”蕴含关系“ $g(\xi, \eta)$ 是一个序数，使得 $g(\xi, \eta) > \xi$ ''.

定义一个项 $f(\xi, \eta)$ ，具有以下性质：(1) 对每个序数 $\xi \geqslant \alpha_0$ , $f(\xi, 1) = w(\xi)$ ；(2) 对每个序数 $\xi \geqslant \alpha_0$ 以及每个序数 $\eta > 1$ , $f(\xi, \eta) = \sup_{0 < \zeta < \eta} g(f(\xi, \zeta), \xi)$ （使用第2节中的准则C60）。证明若 $f_1(\xi, \eta)$ 是另一个具有这两个性质的项，则 $f(\xi, \eta) = f_1(\xi, \eta)$ 对于所有 $\xi \geqslant \alpha_0$ 以及所有 $\eta \geqslant 1$ 。证明对每个序数 $\xi \geqslant \alpha_0$ , $f(\xi, \eta)$ 是关于 $\eta$ 的正规函数符号（对所有 $\eta \geqslant 1$ 有定义）。证明 $f(\xi, \eta) \geqslant \xi$ 对于所有 $\eta \geqslant 1$ 并且 $\xi \geqslant \alpha_0$ ，以及 $f(\xi, \eta) \geqslant \eta$ 对于所有 $\xi \geqslant \sup (\alpha_0, 1)$ 和 $\eta \geqslant 1$ 。此外，对每一对序数 $(\alpha, \beta)$ ，使得 $\alpha > 0$ , $\alpha \geqslant \alpha_0$ ，以及 $\beta \geqslant w(\alpha)$ ，存在唯一一个序数 $\xi$ 使得

$$
f (\alpha , \xi) \leqslant \beta <   f (\alpha , \xi + 1),
$$

并且我们有 $\xi \leqslant \beta$ .

(c) 如果我们取 $\alpha_0 = 0$ , $w(\xi) = \xi + 1$ , $g(\xi, \eta) = \xi + 1$ ，那么 $f(\xi, \eta) = \xi + \eta$ 。如果我们取 $\alpha_0 = 1$ , $w(\xi) = \xi$ , $g(\xi, \eta) = \xi + \eta$ ，那么 $f(\xi, \eta) = \xi \eta$ .

(d) 证明：如果关系 $\alpha_0 \leqslant \xi \leqslant \xi'$ , $\alpha_0 \leqslant \eta \leqslant \eta'$ 蕴含 $g(\xi, \eta) \leqslant g(\xi', \eta')$ ，则关系 $\alpha_0 \leqslant \xi \leqslant \xi'$ , $1 \leqslant \eta \leqslant \eta'$ 蕴含 $f(\xi, \eta) \leqslant f(\xi', \eta')$ 。如果关系 $\alpha_0 \leqslant \xi \leqslant \xi'$ , $\alpha_0 \leqslant \eta < \eta'$ 蕴含 $g(\xi, \eta) < g(\xi, \eta')$ 并且 $g(\xi, \eta) \leqslant g(\xi', \eta)$ ，则关系 $\alpha_0 \leqslant \xi < \xi'$ 并且 $\eta \geqslant 0$ 蕴含 $f(\xi, \eta + 1) < f(\xi', \eta + 1)$ .

(e) 假设 $w(\xi) = \xi$ 并且关系 $\alpha_0 \leqslant \xi \leqslant \xi'$ , $\alpha_0 \leqslant \eta < \eta'$ 蕴含 $g(\xi, \eta) < g(\xi, \eta')$ 并且 $g(\xi, \eta) \leqslant g(\xi', \eta)$ 。进一步假设，对于每个 $\xi \geqslant \alpha_0$ , $g(\xi, \eta)$ 是关于 $\eta$ 的正规函数符号（定义于 $\eta \geqslant \alpha_0$ ），并且，每当 $\xi \geqslant \alpha_0$ , $\eta \geqslant \alpha_0$ ，以及 $\zeta \geqslant \alpha_0$ 时，我们有结合性关系

$$
g (g (\xi , \eta), \zeta) = g (\xi , g (\eta , \zeta)).
$$

证明：如果 $\xi \geqslant \alpha_0$ , $\eta \geqslant 1$ ，以及 $\zeta \geqslant 1$ ，那么

$$
g (f (\xi , \eta), f (\xi , \zeta)) = f (\xi , \eta + \zeta)
$$

（ $g$ 关于 $f$ 的“分配性”）且

$$
f (f (\xi , \eta), \zeta) = f (\xi , \eta \zeta)
$$

（ $f$ 的“结合性”）。

## 解答

---
