$$\nabla M(x, y) = |M(x, y) - pool_k(M(x, y))|$$

$$[B_1, \nabla M_1, B_2, \nabla M_2, ..., B_K, \nabla M_K]. \qquad (4)$$

$$L_D = \sum_i | \nabla M_i - B_i^{gt}|$$

$$L_D = L_M + \lambda_1 L_D \qquad (6)$$

$$L_E = - \sum_k^K \sum_i ( \beta y_i^k log Y_i^k + (1 - \beta)(1 - y_i^k) log (1 - Y_i^k)) \qquad (7)$$

$$L_{total} = L_M + \lambda_1 L_D + \lambda_2 L_E \qquad (8)$$