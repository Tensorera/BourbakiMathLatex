## 题面

¶ (a) 集合 E 上的一个结合律 $(x,y)\mapsto xy$ 是群律，如果存在 $e\in\mathrm{E}$ 使得对所有 $x\in\mathrm{E}$ 有 $ex=x$ ，且如果对每个 $x\in\mathrm{E}$ 存在 $x'$ 使得 $x^{\prime}x=e$ （证明 $xx^{\prime}=e$ ，考察复合 $x^{\prime}xx^{\prime}$ ；由此推出 $e$ 是单位元）。

(b) 证明如果对所有 $x \in E$ ，左平移 $\gamma_{x}$ 是 E 到 E 上的一个映射，并且如果存在某个 $a \in E$ 使得右平移 $\delta_{a}$ 是 E 到 E 上的一个映射，则同样的结论成立。

## 解答

**(a)** 固定 $x$，取 $x'$ 和 $x''$ 使 $x'x=e$ 与 $x''x'=e$。结合律给出
$$
x=(x''x')x=x''(x'x)=x''e.
$$
因而
$$
xx'=(x''e)x'=x''(ex')=x''x'=e.
$$
最后 $xe=x(x'x)=(xx')x=ex=x$，故 $e$ 是双侧单位元，$x'$ 是双侧逆元。

**(b)** 取 $e$ 使 $ea=a$。由 $\gamma_a$ 满射，每个 $x$ 可写作 $at$，所以 $ex=(ea)t=x$。对每个 $x$，取 $z$ 使 $xz=e$，则 $\gamma_x\gamma_z=\mathrm{id}$。因 $\gamma_z$ 满射，$\gamma_x$ 也单射，故可作左消去。再用 $\delta_a$ 满射取 $t$ 使 $ta=e$。由 $t(ae)=(ta)e=e=ta$ 得 $ae=a$。每个 $x=ya$ 于是满足 $xe=y(ae)=x$。此前取到的 $z$ 是右逆，且 $x(zx)=(xz)x=x=xe$，左消去即 $zx=e$。

---
