[[pyssage]] » [[pyssage.graph]] » pyssage.graph.draw_angular_correlation


=Draw Angular Correlation Analysis Results=

A function for graphing the results of a [[pyssage.anisotropy.angular_correlation_analysis|angular_correlation_analysis]]. By definition, 0&deg; represents East (right), with positive values moving counter-clockwise (''i.e.'', 90&deg; is North, 180&deg; is West and 270&deg; is South). 

Traditionally these figures have been drawn in using a polar coordinate system. An option is available to alternatively draw the figure in Cartesian coordinates.


==Example Figure==
[[draw_bearing.svg]]


==Usage==
```python
draw_angular_correlation(data: numpy.ndarray, title: str = "", draw_polar: bool = True, figoutput: Optional[FigOutput] = None)
```

{|
|-
! Parameters:
| '''data''': the output values of [[pyssage.anisotropy.angular_correlation_analysis|angular_correlation_analysis]]
|-
! 
| '''title''': a title to display above the figure (default = "")
|-
! 
| '''draw_polar''': a boolean specifying whether the graph should be drawn in polar coordinates (default = True)
|-
! 
| '''figoutput''': an optional object of type [[pyssage.graph.FigOutput|FigOutput]], used to control certain aspects of the figure output such as size and whether to display to screen or save to file
|}
