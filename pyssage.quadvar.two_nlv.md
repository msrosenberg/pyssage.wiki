[[home|pyssage]] » [[pyssage.quadvar]] » pyssage.quadvar.two_nlv

=Two-Term New Local Variance (2NLV)=

Galiano (1982) proposed a pair of methods (a two-term and a three-term method) for detecting the patch size rather 
than the scale of pattern. These methods calculate the average size of either gaps or patches (whichever is 
smaller); the previously described quadrat variance methods average across both gaps and patches (Dale 1999). 
Galiano’s methods, known as New Local Variance (NLV), are closely related to TTLQV and 3TLQV. The NLVs calculate 
the differences among neighboring TTLQV (or 3TLQV) blocks. The variance for the two-term version of NLV is

<img src="https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+V_%7BN2%7D%5Cleft%28b%5Cright%29+%3D+%5Cfrac%7B%5Cdisplaystyle%5Csum_%7Bi%3D1%7D%5E%7Bn_x+-2b%7D+%5Cleft%7C+%5Cleft%28%5Cdisplaystyle%5Csum_%7Bj%3Di%7D%5E%7Bi%2Bb-1%7Dd_j+-+%5Cdisplaystyle%5Csum_%7Bj%3Di%2Bb%7D%5E%7Bi%2B2b-1%7Dd_j%5Cright%29%5E2+-+%5Cleft%28%5Cdisplaystyle%5Csum_%7Bj%3Di%2B1%7D%5E%7Bi%2Bb%7Dd_j+-+%5Cdisplaystyle%5Csum_%7Bj%3Di%2Bb%2B1%7D%5E%7Bi%2B2b%7Dd_j%5Cright%29%5E2+%5Cright%7C+%7D%7B2b%5Cleft%28n_x+-+2b%5Cright%29%7D" alt="V_{N2}\left(b\right) = \frac{\displaystyle\sum_{i=1}^{n_x -2b} \left| \left(\displaystyle\sum_{j=i}^{i+b-1}d_j - \displaystyle\sum_{j=i+b}^{i+2b-1}d_j\right)^2 - \left(\displaystyle\sum_{j=i+1}^{i+2b}d_j - \displaystyle\sum_{j=i+b+1}^{i+2b}d_j\right)^2 \right| }{2b\left(n_x - 2b\right)}">

==Usage==
```python
two_nlv(transect: numpy.ndarray, min_block_size: int = 1, max_block_size: int = 0, block_step: int = 1,
        wrap: bool = False, unit_scale: Number = 1)
```

{|
|-
! Parameters:
| '''transect''': a one-dimensional numpy.ndarray containing the transect to be analyzed
|-
!
| '''min_block_size''': the smallest block size of the analysis (default = 1)
|-
!
| '''max_block_size''': the largest block size of the analysis (default = 0, indicating 50% of the transect length for two term analyses, 33% for three term analyses)
|-
!
| '''block_step''': the incremental size increase of each block size (default = 1)
|-
!
| '''wrap''': treat the transect as a circle where the ends meet (default = False)
|-
!
| '''unit_scale''': represents the unit scale of a single block (default = 1). Can be used to rescale the units of the output, ''e.g.'', if the blocks are measured in centimeters, you could use a scale of 0.01 to have the output expressed in meters.
|-
|-
! Returns:
| A two-column numpy.ndarray, with the first column containing the scaled block size and the second the calculated variance.
|}

==References==
* Dale, M.R T. (1999) *Spatial Pattern Analysis in Plant Ecology.* Cambridge: Cambridge University Press.

* Galiano, E.F. (1982) Détection et mesure de l'hétérogénéité spatiale des espèces dans les pâturages. ''Acta  OEcologia / OEcologia Plantarum'' 3:269-278.