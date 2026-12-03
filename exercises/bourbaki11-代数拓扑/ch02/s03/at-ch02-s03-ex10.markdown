## 题面

设 F 是一个集合，C 是 $F \times F$ 的一个子集，$m: C \to F$ 是一个映射。我们作如下假设：

**(i)** 由 $(f,g)\mapsto(f,m(f,g))$ 与 $(f,g)\mapsto(m(f,g),g)$ 给出的从 C 到 F × F 的映射都是单射；

**(ii)** 若 $f, g, h \in \mathrm{F}$ 使得对 $(f, g)$ 与 $(g, h)$ 属于 C，则对 $(f, m(g, h))$ 与 $(m(f, g), h)$ 属于 C，且有 $m(f, m(g, h)) = m(m(f, g), h)$。

**(iii)** 对每个 $f \in \mathrm{F}$，存在元素 $o(f)$、$t(f)$ 与 $\overline{f} \in \mathrm{F}$（由 (i) 知必然唯一），使得对 $(f, t(f))$、$(o(f), f)$、$(f, \overline{f})$ 与 $(\overline{f}, f)$ 属于 C，且有 $m(f, t(f)) = f = m(o(f), f)$ 及 $m(f, \overline{f}) = o(f)$。

**a)** 证明对每个 $f \in F$，有 $(\overline{f}, f) \in C$ 且 $m(\overline{f}, f) = t(f)$。由此推出 $(o(f), o(f)) \in C$ 且 $m(o(f), o(f)) = o(f)$。再证明 $o(\overline{f}) = t(f)$ 且 $\overline{\overline{f}} = f$。

**b)** 设 S 是 F 中元素 $e$（满足 $(e,e)\in\mathrm{C}$ 且 $m(e,e)=e$）组成的集合；用 $o$ 与 $t$ 表示由 $f\mapsto o(f)$ 与 $f\mapsto t(f)$ 给出的从 F 到 S 的映射。

证明四元组 $\Gamma = (S, F, o, t)$ 是一个箭图，且映射 $m$ 是 $\Gamma$ 上的一个使它成为群胚的合成法则。（这一构造属于 H. BRANDT；参见 “Über eine Verallgemeinerung des Gruppenbegriffes”, Mathematische Annalen (1926), vol. 96, p. 360–366。）

## 解答

---
