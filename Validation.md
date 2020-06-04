                       
# Validation against the original XBeach

Xbeach is much more flexible and has a lot more [features](features) than XBeach_GPU. XBeach is also more precise than XBeach_GPU. This is due to the fact that XBeach _GPU uses float decimal numbers rather than doubles. This results in the systematic introduction of a 10<sup>-7</sup> error in all the variable in the model. Some of the output variable accumulate this error via advection schemes and other post processes. The table below list the difference between variable calculated by XBeach and XBeach_GPU.
## Waves
![Hrms Validation ](https://cyprienbosserelle.github.io/xbeach_gpu/img/H-Validation.png)
## Hydrodynamics
<table class="wiki-content-table">
<tr>
<td>Variable Name</td>
<td>Error</td>
</tr>
<tr>
<td>H</td>
<td>10<sup>-4</sup> - 10<sup>-3</sup></td>
</tr>
<tr>
<td>U<sub>RMS</sub></td>
<td>10<sup>-5</sup></td>
</tr>
<tr>
<td>F<sub>x</sub>- F<sub>y</sub></td>
<td>10<sup>-5</sup></td>
</tr>
<tr>
<td>zs</td>
<td>10<sup>-5</sup></td>
</tr>
<tr>
<td>uu - vv</td>
<td>10<sup>-5</sup></td>
</tr>
<tr>
<td>zb</td>
<td>10<sup>-3</sup></td>
</tr>
</table>
<p>These errors where calculated in condition where both model used the same equations and the same time steps and using the same boundary conditions.</p>
<p>Although these error may seem significant, they are small compared with assumption made in the model.</p>