In the SPH method, the field is represented by a kernel approximation.
Under the kernel approximation, the physical quantity 
 ![f](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+f%0A)
 is represented as 

![f(x) = \int f(x') W(|x - x'|, h) dx'](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+f%28x%29+%3D+%5Cint+f%28x%27%29+W%28%7Cx+-+x%27%7C%2C+h%29+dx%27%0A)

 where 
![W](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+W)
 is the kernel function that represents the spread of the particle, and 
![h](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+h)
 is the smoothing length that represents the spread of the kernel function.

The kernel function must satisfy the following three properties:

- It is normalized.
![\int W(\vec{r}, h) dV = 1](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+%5Cint+W%28%5Cvec%7Br%7D%2C+h%29+dV+%3D+1)

- In the limit of 
 ![h \rightarrow 0](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+h+%5Crightarrow+0),
it reduces to
![\delta ](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+%5Cdelta+) function.

- Twice differentiable

![kernel approximation](https://user-images.githubusercontent.com/62641316/113504614-3140b000-9574-11eb-8b45-4bd6cbd5fede.png)

The length corresponding to the radius of the SPH particle (the distance at which the value of the kernel function becomes zero) is called the kernel support radius, and in general, the kernel support radius is 
![H = 2h](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+H+%3D+2h)
.
However, the SPH simulation code GADGET (Springel et al. 2001; Springel 2005; Springel et al. 2020), which is commonly used in the field of astrophysics, uses 
![H = h](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+H+%3D+h)
. 1D_SPH also uses this definition.
Usually, in 3D simulations, the smoothing length is determined so that the number of particles contained within the kernel support radius is a constant value 
![N_H](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+N_H).
In the 1D code, 1D_SPH, the smoothing length is 

![h = \eta \left(\frac{m}{\rho}\right)](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+h+%3D+%5Ceta+%5Cleft%28%5Cfrac%7Bm%7D%7B%5Crho%7D%5Cright%29)

. This is obtained by an iterative method. Here, 
![\eta](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+%5Ceta)
 is a parameter, and the standard value is 
![\eta = 2.4](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+%5Ceta+%3D+2.4)
.

## Cubic spline function
The most standard kernel function is the cubic spline function (Monaghan & Lattanzio 1985) 

![W(r, h) = C
\begin{cases}
1 - 6\left(\frac{r}{h}\right)^2 + 6\left(\frac{r}{h}\right)^3 & \left( 0 < \frac{r}{h} \leq \frac{1}{2} \right)\\
2\left( 1- \frac{r}{h} \right)^3 &\left( \frac{1}{2} < \frac{r}{h} \leq 1\right)\\
0 &\left( 1 < \frac{r}{h} \right)
\end{cases}
](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+W%28r%2C+h%29+%3D+C%0A%5Cbegin%7Bcases%7D%0A1+-+6%5Cleft%28%5Cfrac%7Br%7D%7Bh%7D%5Cright%29%5E2+%2B+6%5Cleft%28%5Cfrac%7Br%7D%7Bh%7D%5Cright%29%5E3+%26+%5Cleft%28+0+%3C+%5Cfrac%7Br%7D%7Bh%7D+%5Cleq+%5Cfrac%7B1%7D%7B2%7D+%5Cright%29%5C%5C%0A2%5Cleft%28+1-+%5Cfrac%7Br%7D%7Bh%7D+%5Cright%29%5E3+%26%5Cleft%28+%5Cfrac%7B1%7D%7B2%7D+%3C+%5Cfrac%7Br%7D%7Bh%7D+%5Cleq+1%5Cright%29%5C%5C%0A0+%26%5Cleft%28+1+%3C+%5Cfrac%7Br%7D%7Bh%7D+%5Cright%29%0A%5Cend%7Bcases%7D%0A)

. where 
![C](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+C)
 is a normalization constant, and in one dimension it is 
![C = \frac{4}{3h}](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+C+%3D+%5Cfrac%7B4%7D%7B3h%7D)
.
The radial derivative of the kernel function is 

![\frac{\partial W(r, h)}{\partial r} = \frac{C}{h}
\begin{cases}
-12\left(\frac{r}{h}\right) + 18\left(\frac{r}{h}\right)^2 & \left( 0 < \frac{r}{h} \leq \frac{1}{2} \right)\\
6\left( 1- \frac{r}{h} \right)^2 &\left( \frac{1}{2} < \frac{r}{h} \leq 1\right)\\
0 &\left( 1 < \frac{r}{h} \right)
\end{cases}](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+%5Cfrac%7B%5Cpartial+W%28r%2C+h%29%7D%7B%5Cpartial+r%7D+%3D+%5Cfrac%7BC%7D%7Bh%7D%0A%5Cbegin%7Bcases%7D%0A-12%5Cleft%28%5Cfrac%7Br%7D%7Bh%7D%5Cright%29+%2B+18%5Cleft%28%5Cfrac%7Br%7D%7Bh%7D%5Cright%29%5E2+%26+%5Cleft%28+0+%3C+%5Cfrac%7Br%7D%7Bh%7D+%5Cleq+%5Cfrac%7B1%7D%7B2%7D+%5Cright%29%5C%5C%0A6%5Cleft%28+1-+%5Cfrac%7Br%7D%7Bh%7D+%5Cright%29%5E2+%26%5Cleft%28+%5Cfrac%7B1%7D%7B2%7D+%3C+%5Cfrac%7Br%7D%7Bh%7D+%5Cleq+1%5Cright%29%5C%5C%0A0+%26%5Cleft%28+1+%3C+%5Cfrac%7Br%7D%7Bh%7D+%5Cright%29%0A%5Cend%7Bcases%7D)
.

The spline series also includes the higher-order Quartic spline (4th order), Quintic spline (5th order),... functions.

## Wendland C2 functions
The Wendland C2 function (Wendland 1995) 

![W(r, h) = C
\begin{cases}
\left(1 - \frac{r}{h} \right)^3 \left( 1 + 3\frac{r}{h} \right) & \left( \frac{r}{h} \leq 1 \right) \\
0 &  \left( \frac{r}{h} > 1 \right) 
\end{cases}](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+W%28r%2C+h%29+%3D+C%0A%5Cbegin%7Bcases%7D%0A%5Cleft%281+-+%5Cfrac%7Br%7D%7Bh%7D+%5Cright%29%5E3+%5Cleft%28+1+%2B+3%5Cfrac%7Br%7D%7Bh%7D+%5Cright%29+%26+%5Cleft%28+%5Cfrac%7Br%7D%7Bh%7D+%5Cleq+1+%5Cright%29+%5C%5C%0A0+%26++%5Cleft%28+%5Cfrac%7Br%7D%7Bh%7D+%3E+1+%5Cright%29+%0A%5Cend%7Bcases%7D)

 is another commonly used kernel function, where the normalization constant is 
![C = \frac{5}{4h}](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+C+%3D+%5Cfrac%7B5%7D%7B4h%7D)
 in one dimension.
The Wendland kernel avoids a numerical instability called pairing instability, which can be seen when the number of neighbours is increased in the spline kernel (Dehnen & Aly 2012).
The derivative of the Wendland C2 function is 

![\frac{\partial W(r, h)}{\partial r} = \frac{C}{h}
\begin{cases}
-\frac{4r}{h}\left(1 - \frac{r}{h} \right)^2  & \left( \frac{r}{h} \leq 1 \right) \\
0 &  \left( \frac{r}{h} > 1 \right) 
\end{cases}
](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+%5Cfrac%7B%5Cpartial+W%28r%2C+h%29%7D%7B%5Cpartial+r%7D+%3D+%5Cfrac%7BC%7D%7Bh%7D%0A%5Cbegin%7Bcases%7D%0A-%5Cfrac%7B4r%7D%7Bh%7D%5Cleft%281+-+%5Cfrac%7Br%7D%7Bh%7D+%5Cright%29%5E2++%26+%5Cleft%28+%5Cfrac%7Br%7D%7Bh%7D+%5Cleq+1+%5Cright%29+%5C%5C%0A0+%26++%5Cleft%28+%5Cfrac%7Br%7D%7Bh%7D+%3E+1+%5Cright%29+%0A%5Cend%7Bcases%7D%0A).

Higher-order C4 and C6 functions are also available in the Wendland series.

## References
- Dehnen, W. and Aly, H., “Improving convergence in smoothed particle hydrodynamics simulations without pairing instability”, <i>Monthly Notices of the Royal Astronomical Society</i>, vol. 425, no. 2, pp. 1068–1082, 2012. doi:10.1111/j.1365-2966.2012.21439.x.
- Monaghan, J. J. and Lattanzio, J. C., “A refined particle method for astrophysical problems”, <i>Astronomy and Astrophysics</i>, vol. 149, no. 1, pp. 135–143, 1985.
- Springel, V., Yoshida, N., and White, S. D. M., “GADGET: a code for collisionless and gasdynamical cosmological simulations”, <i>New Astronomy</i>, vol. 6, no. 2, pp. 79–117, 2001. doi:10.1016/S1384-1076(01)00042-2.
- Springel, V., “The cosmological simulation code GADGET-2”, <i>Monthly Notices of the Royal Astronomical Society</i>, vol. 364, no. 4, pp. 1105–1134, 2005. doi:10.1111/j.1365-2966.2005.09655.x.
- Springel, V., Pakmor, R., Zier, O., and Reinecke, M., “Simulating cosmic structure formation with the GADGET-4 code”, <i>arXiv e-prints</i>, 2020.
- Wendland, H. "Piecewise polynomial, positive definite and compactly supported radial functions of minimal degree." Advances in computational Mathematics 4.1, 389-396, 1995
