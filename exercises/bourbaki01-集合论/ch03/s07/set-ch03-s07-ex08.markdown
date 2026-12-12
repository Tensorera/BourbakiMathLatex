## 题面

设 $(\mathbf{E}_{\alpha}, f_{\beta\alpha})$ 和 $(\mathbf{F}_{\alpha}, g_{\beta\alpha})$ 是两个集合直接系统，均由同一个有向集 I 索引。对每个 $\alpha \in I$ ，令 $u_{\alpha}$ 为从 $E_{\alpha}$ 到 $F_{\alpha}$ 的映射，并使各 $u_{\alpha}$ 构成一个映射直接系统。设 $G_{\alpha} \subset E_{\alpha} \times F_{\alpha}$ 是 $u_{\alpha}$ 的图。证明 $(\mathbf{G}_{\alpha})$ 是各 $E_{\alpha} \times F_{\alpha}$ 的一个子集直接系统，并且其直接极限可典范地等同于 $u = \lim u_{\alpha}$ 的图。

## 解答

$(x,u_\alpha(x))$ 的像为 $(f_{\beta\alpha}(x),u_\beta(f_{\beta\alpha}(x)))$，故各 $G_\alpha$ 成子系统。令 $E=\varinjlim E_\alpha$、$F=\varinjlim F_\alpha$。将 $G_\alpha$ 的代表 $(x,u_\alpha(x))$ 送到 $(f_\alpha(x),g_\alpha(u_\alpha(x)))=(f_\alpha(x),u(f_\alpha(x)))$，诱导到 $u$ 的图的映射。图上的每个点都有这样的代表，所以满射。若两代表在该图中有相同像，其第一坐标在 $E$ 中相等，于是到某个共同上界后它们的第一坐标已相等；相容性说明其第二坐标在那一层也都是 $u_\gamma$ 对同一个值的像。故两代表在图的直接极限中已相等，证明单射。

---
