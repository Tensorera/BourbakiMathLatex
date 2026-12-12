## 题面

设 $f$ 是一个数值函数 $\geqslant 0$（定义在 $X$ 上）。

**a)** 试证：要使 $\mu \mapsto \mu^{*}(f)$ 从 $\mathcal{M}_{+}(X)$ 到 $\overline{\mathbf{R}}$ 的映射关于淡拓扑连续，必须（且只须）$f$ 是具有紧支集的连续函数（利用习题 2）。要使 $\mu \mapsto \mu^{*}(f)$ 关于淡拓扑下半连续，必须（且只须，参见命题 4）$f$ 下半连续。

**b)** 试证：要使 $\mu \mapsto \mu^{*}(f)$ 从 $\mathcal{M}_{+}(\mathrm{X})$ 到 $\overline{\mathbf{R}}$ 的映射关于拟强拓扑（Ch. III, §1, 习题 8）连续，必须且只须 $f$ 有界且具有紧支集（方法与 $a$ ) 的类似）。由此推出，对每个在可数个紧集之并的余集上为零的函数 $f \geqslant 0$，映射 $\mu \mapsto \mu^{*}(f)$ 关于拟强拓扑下半连续（利用定理 3）（参见习题 7 b)）。

**c)** 试证：要使 $\mu \mapsto \mu^{*}(f)$ 从 $\mathcal{M}_{+}(\mathrm{X}) \cap \mathcal{M}^{1}(\mathrm{X})$ 到 $\overline{\mathbf{R}}$ 的映射关于超强拓扑（Ch. III, §1, 习题 15）连续，必须且只须 $f$ 有界；对每个函数 $f \geqslant 0$（定义在 $\mathrm{X}$ 上），$\mu \mapsto \mu^{*}(f)$ 关于超强拓扑下半连续。

**d)** 试证：要使 $\mu \mapsto \mu^{*}(f)$ 从 $\mathcal{M}_{+}(\mathrm{X}) \cap \mathcal{M}^{1}(\mathrm{X})$ 到 $\overline{\mathbf{R}}$ 的映射关于弱拓扑（Ch. III, §1, 习题 15）连续，必须且只须 $f$ 在 $\mathrm{X}$ 上连续且在无穷远点趋于 0；要使 $\mu \mapsto \mu^{*}(f)$ 关于弱拓扑下半连续，必须且只须 $f$ 下半连续。

## 解答

先记录一个共同估计。上积分关于正测度可加：
\[
(\mu+\nu)^*(f)=\mu^*(f)+\nu^*(f).
\]
对下半连续 $h$，由定义的 $C_c$ 非负下逼近族向上有向，故 $(\mu+\nu)^*(h)=\mu^*(h)+\nu^*(h)$。对一般 $f$，对所有下半连续上界取下确界时，可将分别逼近两个下确界的上界取最小，得到上式（若某下确界无穷则由单调性）。故当 $\mu^*(f),\nu^*(f)$ 有限时，
\[
|\mu^*(f)-\nu^*(f)|\le|\mu-\nu|^*(f),
\]
因为 $\mu\le\nu+|\mu-\nu|$，反向同理。

**a)** 若映射在零测度处连续，考虑目标邻域 $[0,1[$。其逆像包含由有限个 $C_c$ 测试函数定义的淡邻域（在正锥中）。令 $K$ 为这些函数支集的有限并。若 $x\notin K$，对每个 $t>0$，$t\varepsilon_x$ 都在该邻域，因而 $tf(x)<1$（习题 2），所以 $f(x)=0$。对固定 $x$，$t\varepsilon_x\to0$ 当 $t\downarrow0$，故 $f(x)$ 有限。映射 $x\mapsto\varepsilon_x$ 关于淡拓扑连续，复合便给 $f$ 连续。因此 $f$ 连续且有紧支集。反之，此时上积分就是连续的测试函数值 $\mu(f)$。若该映射下半连续，与 $x\mapsto\varepsilon_x$ 复合得 $f$ 下半连续；反向由 $\mu^*(f)=\sup_{0\le\phi\le f,\ \phi\in C_c}\mu(\phi)$。

**b)** 拟强拓扑的半范数可取 $\lambda\mapsto|\lambda|(\phi)$，其中 $\phi\in C_c^+(X)$。在零处连续时，取定义一个逆像邻域的有限组这些 $\phi$，则其支集并外的任意 $t\varepsilon_x$ 属于该邻域，故 $f$ 在其外为零。又存在一个固定 $t>0$，使每个 $t\varepsilon_x$ 都在该邻域，因为有限组 $\phi$ 都有界，从而 $f(x)<1/t$ 对全体 $x$ 成立。

反过来，若 $0\le f\le M\mathbf 1_K$，其中 $K$ 紧，取 $\phi\in C_c^+(X)$ 使 $\phi\ge1$ 于 $K$。上述估计给出 $|\mu^*(f)-\nu^*(f)|\le M|\mu-\nu|(\phi)$，故连续。若 $f$ 在可数紧集之并外为零，令 $K_n$ 为前 $n$ 个紧集之并，则 $f_n=(f\wedge n)\mathbf 1_{K_n}$ 递增至 $f$。由第 3 目定理 3，$\mu^*(f)=\sup_n\mu^*(f_n)$，是连续映射的上包络，故下半连续。

**c)** 超强拓扑用全变差范数。若连续于零，某个定长小球内映射小于一；用固定正倍数的 $\varepsilon_x$（范数一）得到 $f$ 有界。反之，若 $0\le f\le M$，上述估计给 Lipschitz 界 $M\|\mu-\nu\|$。对一般 $f\ge0$ 取 $f\wedge n$ 并用同一定理，得到下半连续性。

**d)** 弱拓扑用 $C_0(X)$ 测试。$x\mapsto\varepsilon_x$ 在此拓扑连续，且当 $x$ 逃出所有紧集时 $\varepsilon_x\to0$。若映射连续，沿 $t\varepsilon_x$ 知 $f$ 有限，再由上述两个性质得 $f$ 连续且在无穷远处趋零。反过来这样的 $f$ 是 $C_0$ 测试函数，故映射连续。下半连续的必要性仍由点质量复合，充分性由 a) 及弱拓扑细于淡拓扑。

---
