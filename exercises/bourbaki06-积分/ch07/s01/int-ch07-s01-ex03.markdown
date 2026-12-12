## 题面

设 $G$ 为局部紧群，$\mu$ 为 $G$ 上的左 Haar 测度，且 $\nu = \Delta_G^{-1/2} \cdot \mu$。证明

$$
\boldsymbol {\gamma} (s) \nu = \Delta_ {\mathrm{G}} (s) ^ {1 / 2} \nu , \quad \boldsymbol {\delta} (s) \nu = \Delta_ {\mathrm{G}} (s) ^ {1 / 2} \nu , \quad \stackrel {\vee} {\nu} = \nu .
$$

## 解答

记 $\Delta=\Delta_G$。按本节作用记号，$\gamma(s)$ 在函数上用 $x\mapsto s^{-1}x$ 拉回，而 $\delta(s)$ 用 $x\mapsto xs$ 拉回。测度与密度同时搬运，且 $\gamma(s)\mu=\mu$、$\delta(s)\mu=\Delta(s)\mu$，所以
\[
\begin{aligned}
\gamma(s)\nu
&=(\Delta(s^{-1}\,\cdot)^{-1/2})\cdot\mu
=\Delta(s)^{1/2}\nu,\\
\delta(s)\nu
&=(\Delta(\,\cdot\,s)^{-1/2})\cdot(\Delta(s)\mu)
=\Delta(s)^{1/2}\nu.
\end{aligned}
\]
反演满足 $\check\mu=\Delta^{-1}\cdot\mu$，反演搬运后的密度为 $\Delta(\,\cdot^{-1})^{-1/2}=\Delta^{1/2}$，故 $\check\nu=\Delta^{1/2}\Delta^{-1}\cdot\mu=\nu$。

---
