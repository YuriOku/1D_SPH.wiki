In the SPH method, the fluid is discretized into SPH particles and handled. To do this, we need the volume 
![dV](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+dV)
 of each particle.
The volume is obtained from the physical quantity 
![Z](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+Z)
 of the SPH particle and the corresponding continuous field 
![y](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+y)
, with 

![dV = \frac{Z}{y}](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+dV+%3D+%5Cfrac%7BZ%7D%7By%7D)
.

## ![Z = m,\,y = \rho](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+Z+%3D+m%2C%5C%2Cy+%3D+%5Crho) 

Calculating the volume element using density as the fundamental quantity is the standard method in the SPH method, which is also called the **Standard SPH** (SSPH).
In this case, the density can be expressed as the kernel sum of the masses as follows:

![\begin{align*}
\rho_i &= \sum_j dV_j \rho_j W(r_{ij}, h_i)\\
 &= \sum_j \frac{m_j}{\rho_j} \rho_j W(r_{ij}, h_i) \\
 &= \sum_j m_j W(r_{ij}, h_i) 
\end{align*}](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+%5Cbegin%7Balign%2A%7D%0A%5Crho_i+%26%3D+%5Csum_j+dV_j+%5Crho_j+W%28r_%7Bij%7D%2C+h_i%29%5C%5C%0A+%26%3D+%5Csum_j+%5Cfrac%7Bm_j%7D%7B%5Crho_j%7D+%5Crho_j+W%28r_%7Bij%7D%2C+h_i%29+%5C%5C%0A+%26%3D+%5Csum_j+m_j+W%28r_%7Bij%7D%2C+h_i%29+%0A%5Cend%7Balign%2A%7D)

In the standard SPH method, the density calculated in the above equation is used to determine other physical quantities.
For example, pressure can be obtained from the equation of state, which in 1D_SPH is the ideal gas equation of state, 

![P = (\gamma - 1)\rho u](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+P+%3D+%28%5Cgamma+-+1%29%5Crho+u)


,where 
![\gamma](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+%5Cgamma)
 is the specific heat ratio and 
![u](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+u)
 is the internal energy per unit mass.

## ![Z = mu,\,y = P/(\gamma - 1)](https://render.githubusercontent.com/render/math?math=%5Ctextstyle+Z+%3D+mu%2C%5C%2Cy+%3D+P%2F%28%5Cgamma+-+1%29) 

In the standard SPH method, other physical quantities are calculated based on the density obtained as the kernel sum. Kernel summation leads to a field distortion, which makes it impossible to treat discontinuously varying densities such as contact discontinuities with high accuracy (Agertz et al. 2007). To solve this problem, Saitoh & Makino (2013) proposed a method to formulate the SPH method using pressure as the basic quantity. This method is called density-independent SPH (DISPH). The basic quantity, pressure, can be obtained as 

![P_i= (\gamma - 1)\sum_j m_j u_j W(r_{ij}, h)](https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+P_i%3D+%28%5Cgamma+-+1%29%5Csum_j+m_j+u_j+W%28r_%7Bij%7D%2C+h%29)

and use this pressure as the basis for calculating other physical quantities.
Since the pressure is constant at the contact discontinuity, DISPH can handle the physical quantities at the contact discontinuity with high accuracy.

## References
- Agertz, O. et al., “Fundamental differences between SPH and grid methods”, <i>Monthly Notices of the Royal Astronomical Society</i>, vol. 380, no. 3, pp. 963–978, 2007. doi:10.1111/j.1365-2966.2007.12183.x.
- Saitoh, T. R. and Makino, J., “A Density-independent Formulation of Smoothed Particle Hydrodynamics”, <i>The Astrophysical Journal</i>, vol. 768, no. 1, 2013. doi:10.1088/0004-637X/768/1/44.