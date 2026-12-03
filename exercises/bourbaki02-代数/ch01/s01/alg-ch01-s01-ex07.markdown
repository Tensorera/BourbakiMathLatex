## 题面

若 $\top$ 是 $\mathbf{E}$ 上的结合律， $a$ 与 $b$ 是 $\mathbf{E}$ 的两个元素，则集合 $\{a\} \top \mathbf{E}, \mathbf{E} \top \{b\}, \{a\} \top \mathbf{E} \top \{b\}, \mathbf{E} \top \{a\} \top \mathbf{E}$ 是 $\mathbf{E}$ 在律 $\top$ 下的稳定子集。

## 解答

用并列记号表示 $\top$，结合性保证同一串因子可按下列方式分组。任取 $x,y,u,v\in E$，有

$$
\begin{aligned}
(ax)(ay)&=a(xay) &&\in \{a\}\top E,\\
(xb)(yb)&=(xby)b &&\in E\top\{b\},\\
(axb)(ayb)&=a(xbay)b &&\in \{a\}\top E\top\{b\},\\
(xay)(uav)&=xa(yuav) &&\in E\top\{a\}\top E.
\end{aligned}
$$

各行涵盖相应集合中任意两个元素的合成，因此四个集合都稳定。

---
