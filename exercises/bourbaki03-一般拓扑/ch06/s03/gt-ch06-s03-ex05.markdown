## 题面

若把 $\mathbf{R}^2$ 看作嵌在 $\tilde{\mathbf{R}} \times \tilde{\mathbf{R}}$ 中，而把 $\mathbf{R}$ 看作嵌在 $\tilde{\mathbf{R}}$ 中，证明映射 $(x, y) \to x + y$ （ $\mathbf{R}^2$ 到 $\mathbf{R}$ 中的）可以连续延拓到点 $(\infty, a)$ 与 $(a, \infty)$ （它们属于 $\tilde{\mathbf{R}} \times \tilde{\mathbf{R}}$ ， $a$ 取一切有限值），但不能连续延拓到 $(\infty, \infty)$ 。若把 $\mathbf{R}^2$ 看作嵌在 $\mathbf{P}_2$ 中（ $\mathbf{R}$ 仍看作嵌在 $\tilde{\mathbf{R}}$ 中），则 $x + y$ 可以连续延拓到无穷远直线上除齐次坐标为 $(1, -1, 0)$ 的点以外的所有点。

对乘积 xy 陈述并证明这些结果的类似命题。

## 解答

记 $\widetilde{\mathbf R}=\mathbf R\cup\{\infty\}$ 是加一个无穷点的紧化，故 $x\to\infty$ 意味着 $|x|\to\infty$。

在乘积紧化中，趋于 $(\infty,a)$ 且 $a$ 有限时，$y$ 有界、$|x|\to\infty$，故 $|x+y|\to\infty$；另一侧对称。趋于 $(\infty,\infty)$ 时，$(t,t)$ 上的和趋于 $\infty$，而 $(t,-t)$ 上恒为零，故不能延拓。对于积，在 $(\infty,a)$ 若 $a\ne0$，则 $|y|$ 有正下界，积趋于 $\infty$；若 $a=0$，沿 $(t,0)$、$(t,1/t)$ 分别得 $0,1$，不能延拓。另一侧对称。在 $(\infty,\infty)$，两因子绝对值都趋无穷，积可延拓为 $\infty$。

在射影紧化中，写坐标为 $[u:v:w]$，令目标 $\widetilde{\mathbf R}\simeq\mathbf P_1$ 的仿射坐标为两齐次坐标之比。和由 $[u+v:w]$ 给出，除两坐标同时为零处外连续。在无穷线上只遗漏 $[1:-1:0]$。沿仿射点 $(t,-t)$ 和 $(t,1-t)$ 都趋向它，其和分别为 $0,1$，故确实不能延拓。

积则由齐次式 $[uv:w^2]$ 给出。在无穷线上可于 $uv\ne0$ 的所有点延拓为 $\infty$；只有 $[1:0:0]$ 和 $[0:1:0]$ 待定。前者沿 $(t,0)$、$(t,1/t)$ 分别给积 $0,1$，后者交换两个坐标，因而这两点都不能延拓。

---
