# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Heib–Bruschi Conjecture 83 on minimal graphs of Lie algebras with trivial center

## Original statement

    Let \(K\) be an arbitrary field of characteristic zero and \(\mathfrak g\) a finite-dimensional Lie algebra over \(K\) with \(Z(\mathfrak g)=\{0\}\). Fix a basis \(x_1,\ldots,x_n\) satisfying Eq. (7) and let \(G=(V,E)\) be its associated minimal graph. Whenever \([x_j,x_k]=\kappa x_\ell\) for some \(\kappa\in K^\times\), the graph has the directed edge from \(v_j\) to \(v_\ell\) labeled \(v_k\). A subset \(W\subseteq V\) has the ideal-graph-property when every edge starting in \(W\) ends in \(W\).
    
    Does at least one of the following conclusions always hold?
    
    1. The chosen graph \(G\) has no proper nonempty vertex subset with the ideal-graph-property.
    2. The Lie algebra has an internal direct-sum decomposition \(\mathfrak g=\bigoplus_{j\in J}\mathfrak g_j\) into Lie ideals such that \(Z(\mathfrak g_j)=\{0\}\) for each \(j\), and every minimal graph associated with each \(\mathfrak g_j\) has no proper nonempty vertex subset with the ideal-graph-property.

## Source or original work

    Tim Heib and David Edward Bruschi, On the structural properties of Lie algebras via associated labeled directed graphs, arXiv:2601.16161v1 (2026). Conjecture eighty-three in subsection D of section four on page forty-eight. The characteristic-zero assumption is at the start of section four on page twenty-six. See section one on page two for field notation, definition sixteen and equation seven on page seven, algorithm one and definition twenty-eight on page fourteen, and definition seventy-five on page forty-three.

## Definitions and assumptions

    The basis in Eq. (7) satisfies \([x_j,x_k]=\alpha_{jk}x_{\delta(j,k)}\), where \(\alpha_{jk}=-\alpha_{kj}\), \(\delta\) is symmetric and \(x_0=0\), with \(\delta(j,k)=0\) exactly when \(\alpha_{jk}=0\). Such a basis witnesses minimal-graph-admissibility. The conjecture ranges over every choice of such a basis. The summands in (2) are Lie ideals over \(K\) indexed by an arbitrary set \(J\). The condition on each summand ranges over every basis of that summand satisfying Eq. (7).

## Source attribution

Authors: Tim Heib, David Edward Bruschi

Location: Conjecture eighty-three in subsection D of section four on page forty-eight. The characteristic-zero assumption is at the start of section four on page twenty-six. See section one on page two for field notation, definition sixteen and equation seven on page seven, algorithm one and definition twenty-eight on page fourteen, and definition seventy-five on page forty-three.

Tim Heib and David Edward Bruschi posed the conjecture under the characteristic-zero assumption. Trureturing refuted it with the two-dimensional affine Lie algebra. In its chosen basis the bracket of the first vector with the second equals the second vector. The second vertex alone has the ideal graph property. Every nonzero ideal contains the second vector, so an internal direct sum has a summand equal to the whole algebra. Transporting the same basis to that summand rules out the second alternative. The rational field supplies a counterexample of characteristic zero.

Previous manuscript commit: `507cc448637572c353aebde410b6afcaa6c139e6`

## 中文题面

设 \(K\) 为任意特征零域，\(\mathfrak g\) 为 \(K\) 上的有限维李代数，且 \(Z(\mathfrak g)=\{0\}\)。任取满足式 (7) 的一组基 \(x_1,\ldots,x_n\)，令 \(G=(V,E)\) 为其关联的最小图。每当 \([x_j,x_k]=\kappa x_\ell\) 且 \(\kappa\in K^\times\) 时，图中有一条从 \(v_j\) 指向 \(v_\ell\)、标记为 \(v_k\) 的有向边。若每条起点在 \(W\subseteq V\) 中的边，其终点也在 \(W\) 中，则称 \(W\) 具有理想图性质。

下列两个结论是否总有至少一个成立？

1. 所选图 \(G\) 的顶点集没有具有理想图性质的非空真子集。
2. \(\mathfrak g\) 可分解为李理想的内部直和 \(\mathfrak g=\bigoplus_{j\in J}\mathfrak g_j\)，使得每个分量的中心均为 \(Z(\mathfrak g_j)=\{0\}\)，且每个分量的每一个关联最小图的顶点集都没有具有理想图性质的非空真子集。

## 中文来源说明

Tim Heib 与 David Edward Bruschi，《On the structural properties of Lie algebras via associated labeled directed graphs》，arXiv:2601.16161v1（2026）。第四节 D 小节的猜想八十三见第四十八页。特征零的假设见第二十六页第四节开头。域的记号见第二页第一节，可容许基见第七页定义十六和式七，最小图见第十四页算法一和定义二十八，理想图性质见第四十三页定义七十五。
