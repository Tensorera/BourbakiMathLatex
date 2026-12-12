## 题面

设 $\alpha$ 与 $\beta$ 是两个有限实数，满足 $\alpha < \beta$。证明：若 $\gamma$ 与 $\delta$ 是两个数，满足 $\alpha < \gamma \leqslant \delta < \beta$，则存在实函数 $f$（定义在区间 $[0, a]$ 上），只取值 $\alpha$ 与 $\beta$，使得在整个区间 $[\varepsilon, a]$（对 $\varepsilon > 0$）上 $f$ 是阶梯函数，并且若令 $g(x) = \int_0^x f(t)dt$，则

$$
\liminf _ {x \to 0,   x > 0} \frac {g (x)}{x} = \gamma , \quad \text { and } \quad \limsup _ {x \to 0,   x > 0} \frac {g (x)}{x} = \delta ;\tag{*}
$$

（取 g 为这样的函数：其图象是一条折线，相继各边的斜率为 $\alpha$ 与 $\beta$，其峰点交替地落在直线 $y = \gamma x$ 与 $y = \delta x$ 上（当 $\gamma \neq \delta$），或落在直线 $y = \gamma x$ 与抛物线 $y = \gamma x + x^{2}$ 上（当 $\gamma = \delta$））。

用同样的方法证明：不论 $\gamma$ 与 $\delta$ 有限与否（$\gamma < \delta$），都存在定义在 $[0, a]$ 上的实函数 f，使得在每个区间 $[\varepsilon, a]$（对 $\varepsilon > 0$）上 f 是阶梯函数，积分 $g(x) = \int_{0}^{x} f(t) dt$ 存在，并且仍然有关系式 (*)。

## 解答

取 \(x_0=a\)，令折线顶点为 \((x_n,r_nx_n)\)。若 \(\gamma<\delta\) 有限，令 \(r_{2j}=\gamma,\ r_{2j+1}=\delta\)。当 \(r_n<r_{n+1}\) 时，取
\[
x_{n+1}/x_n=(r_n-\alpha)/(r_{n+1}-\alpha);
\]
当 \(r_n>r_{n+1}\) 时，取 \(x_{n+1}/x_n=(\beta-r_n)/(\beta-r_{n+1})\)。所得线段斜率分别为 \(\alpha,\beta\)，两个固定比率均在 \((0,1)\)，故 \(x_n\downarrow0\)。若 \(\gamma=\delta\)，改取 \(r_{2j}=\gamma,\ r_{2j+1}=\gamma+c/(j+1)\)，其中 \(0<c<\beta-\gamma\)，仍用上述比率。此时第一类比率的负对数之和发散（其项与 \(1/(j+1)\) 同阶），所以 \(x_n\downarrow0\)。

把折线补以 \(g(0)=0\)，在线段内令 \(f\) 为其斜率，在顶点任取允许值。则 \(f\) 在每个 \([\varepsilon,a]\) 上为阶梯函数，且由积分到 \(x_n\) 后取极限知 \(g(x)=\int_0^x f\)。在每段上 \(g(x)/x\) 介于两个端点比值之间（将线性插值除以同样的插值后的 \(x\)，即得凸组合），较低及较高子列达到所给下、上极限。

若允许 \(\gamma,\delta\) 为扩展实数，取实数 \(r_{2j}\to\gamma,\ r_{2j+1}\to\delta\)，再选 \(x_n\downarrow0\) 使 \(x_n|r_n|\to0\)，例如递推 \(x_n\le\min(x_{n-1}/2,2^{-n}/(1+|r_n|))\)。用相同折线和斜率构造，不限制斜率取值。折线在 \(0\) 连续，故反常积分从 \(0\) 到 \(x\) 等于 \(g(x)\)。段内比值夹逼和顶点子列仍给 (*)。

---
