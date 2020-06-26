For the input feature map $F^t_{s-2}$ at s-th step (s ≥ 2) and t-level, we use higher level feature maps $F^{t^\prime}{s-1}$ ( $t^{\prime}$ is from 0 to t) 

at s - 1 step to refine it. When s = 1, we refine $F^{t}_{0}$ by $F^{t^\prime}_{0}$ . We perform context capturing by dividing the feature map into G × G 

patches and computing global context for each patch. Specifically, given the feature map $F^{t^\prime}_ {s-1} \in \mathbb{R}^{H×W×C}$ , we obtain patch 

based context $P^{t^\prime}_{G × G} \in \mathbb{R}^{H×W×C}$ by