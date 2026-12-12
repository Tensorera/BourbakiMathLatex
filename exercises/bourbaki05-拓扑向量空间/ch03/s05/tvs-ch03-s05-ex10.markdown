## 题面

设 $\mathrm{E}_1$ 、$\mathrm{E}_2$ 与 $\mathrm{F}$ 是三个拓扑向量空间，$\mathbf{G}_1$ （相应地，$\mathbf{G}_2$ ）是 $\mathrm{E}_1$ （相应地，$\mathrm{E}_2$ ）的一个处处稠密子空间，$\mathfrak{S}_1$ （相应地，$\mathfrak{S}_2$ ）是 $\mathbf{G}_1$ （相应地，$\mathbf{G}_2$ ）的有界子集的一个族。设 $\mathrm{H}$ 是从 $\mathrm{E}_1 \times \mathrm{E}_2$ 到 $\mathrm{F}$ 中的分别连续双线性映射的一个集；若在 $\mathbf{G}_1 \times \mathbf{G}_2$ 上取诸映射 $u \in \mathrm{H}$ 的限制，所得之集是 $(\mathfrak{S}_1, \mathfrak{S}_2)$ -等度亚连续的，则 $\mathrm{H}$ 亦是。

## 解答

给任意 $F$ 的零邻域，先在其内取闭零邻域 $W$。对 $M\in\mathfrak S_1$，限制族的等度亚连续性给出 $G_2$ 的一个零邻域，使对其中所有 $y$ 和 $x\in M$ 有 $u(x,y)\in W$。取 $E_2$ 中开零邻域 $V$，使 $V\cap G_2$ 含于该邻域。由于 $G_2$ 稠密，$V\cap G_2$ 在 $V$ 中稠密。固定任意 $x\in M$ 和 $u\in H$，由切片 $u(x,\cdot)$ 的连续性与 $W$ 的闭性，把约束延拓到全部 $y\in V$。故对第一族的等度亚连续性已得。交换两变量和两稠密子空间，对每个 $N\in\mathfrak S_2$ 作同样论证，即得另一方向。

---
