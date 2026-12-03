## 题面

设 E、F 是希尔伯特空间。双线性映射 $(u,v)\mapsto$ $\mathrm{Tr}(uv)$ 从巴拿赫空间 $\mathcal{L}_1(\mathrm{E};\mathrm{F})'$ 到 $\mathcal{L}(\mathrm{F};\mathrm{E})$ 定义了一个等距同构。

## 解答

对 $x\in F$、$y\in E$，令 $R_{x,y}:E\to F$ 为 $z\mapsto x\langle y,z\rangle$，则 $\|R_{x,y}\|_1=\|x\|\|y\|$ 且 $\operatorname{Tr}(vR_{x,y})=\langle y,vx\rangle$。因此每个 $v:F\to E$ 给出范数不超过 $\|v\|$ 的连续泛函；奇异值分解及绝对收敛证明这一迹估计，秩一算子上取上确界得到等号。

反过来，给定连续泛函 $\ell$，$b(y,x)=\ell(R_{x,y})$ 是关于 $(y,x)$ 的有界半双线性形式，并满足 $|b(y,x)|\le\|\ell\|\|y\|\|x\|$。Riesz 表示给出唯一 $v$ 使 $b(y,x)=\langle y,vx\rangle$。两泛函在有限秩算子上一致，而有限秩算子在迹范数中稠密，故处处一致。

---
