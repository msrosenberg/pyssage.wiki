```
ttlqv(transect: numpy.ndarray, min_block_size: int = 1, max_block_size: int = 0, block_step: int = 1, 
      wrap: bool = False, unit_scale: Number = 1) -> numpy.ndarray:
```

Originally developed by Hill (1973), TTLQV essentially calculates the mean square difference between adjacent blocks 
for each scale. 

| b | b |
|----|----|
| +1 | -1 |

The variance at block size (scale) *b* is

<img src="https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+V_2%5Cleft%28b%5Cright%29%3D%5Cfrac%7B%5Cdisplaystyle%5Csum_%7Bi%3D1%7D%5E%7Bn_x%2B1-2b%7D+%5Cleft%28%7B%5Cdisplaystyle%5Csum_%7Bj%3Di%7D%5E%7Bi%2Bb-1%7Dd_j+-+%5Cdisplaystyle%5Csum_%7Bj%3Di%2Bb%7D%5E%7Bi%2B2b-1%7Dd_j%7D%5Cright%29%5E2%7D%7B2b%5Cleft%28n_x%2B1-2b%5Cright%29%7D" alt="V_2\left(b\right)=\frac{\displaystyle\sum_{i=1}^{n_x+1-2b} \left({\displaystyle\sum_{j=i}^{i+b-1}d_j - \displaystyle\sum_{j=i+b}^{i+2b-1}d_j}\right)^2}{2b\left(n_x+1-2b\right)}">

The value in one block of width *b* is contrasted against the value in the following block, also of width *b*. The 
scale at which the variance peaks is interpreted as the scale of the pattern being investigated. The logical template 
of the analysis is
