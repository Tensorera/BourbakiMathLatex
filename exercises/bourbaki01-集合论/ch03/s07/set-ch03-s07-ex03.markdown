## 题面

设 $(\mathbf{E}_{\alpha}, f_{\alpha\beta})$ 和 $(\mathbf{F}_{\alpha}, g_{\alpha\beta})$ 是关于同一指标集 I 的两个集合逆系统。对每个 $\alpha \in I$ ，令 $u_{\alpha}$ 为从 $E_{\alpha}$ 到 $F_{\alpha}$ 的映射，并使各 $u_{\alpha}$ 构成一个映射逆系统。设 $G_{\alpha} \subset E_{\alpha} \times F_{\alpha}$ 是 $u_{\alpha}$ 的图。证明 $(\mathbf{G}_{\alpha})$ 是各 $E_{\alpha} \times F_{\alpha}$ 的一个子集逆系统，并且其逆极限可典范地等同于 $u = \lim u_{\alpha}$ 的图。

## 解答

若 $(x,u_\beta(x))\in G_\beta$，其经积过渡映射的像为
$$
(f_{\alpha\beta}(x),\,g_{\alpha\beta}(u_\beta(x)))
=(f_{\alpha\beta}(x),\,u_\alpha(f_{\alpha\beta}(x)))\in G_\alpha,
$$
其中等号是给定映射的相容性。故各 $G_\alpha$ 组成子系统。把极限中相容的 $(x_\alpha,y_\alpha)$ 分拆为两个坐标族，分别得到 $x\in\varprojlim E_\alpha$ 和 $y\in\varprojlim F_\alpha$，而每项在 $G_\alpha$ 中等价于 $y_\alpha=u_\alpha(x_\alpha)$，即 $y=u(x)$。反向把图中的一对坐标逐层组合，与分拆互逆。

---
