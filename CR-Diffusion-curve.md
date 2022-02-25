### 25 Feb 2022

#### 1. Updates
Previously, I would like to solve for CR diffusion when CRs enter from the ISM into a molecular cloud. Using scipy.integrate.odeint, I solved the ODE <img src="https://render.githubusercontent.com/render/math?math={\color{white}\frac{dn}{dt}=\frac{1}{r^2}\frac{d}{dr}(\frac{D_0}{(1+\frac{r}{r_c})^2}r^2\frac{dn}{dr})}#gh-dark-mode-only">. <br>
The boundary is set to be 0.0001 to 20 pc. At r = 0.0001 pc, n = 10^-9 and dn/dr = 10^-8.  <br>
However, the steady-state solution I obtained is not smooth.    

![Screen Shot 2022-02-25 at 2 04 58 PM](https://user-images.githubusercontent.com/99752242/155663235-903c36d0-6dc6-4d57-833d-fa5773e811bd.png)

I then tried to resolve this problem in the following ways. Unfortunately, none of these solve the problem. <br>
1. Setting <img src="https://render.githubusercontent.com/render/math?math={\color{white}D(r)=D_0=3x10^{28} cm^2s^{-1}}#gh-dark-mode-only">. <br>   
Even a constant diffusion coefficient cannot produce a smooth curve. I suspect it is not the form of the ode causing the issue. 

![Screen Shot 2022-02-25 at 2 06 21 PM](https://user-images.githubusercontent.com/99752242/155663375-ec1cfb37-5372-4596-9332-f66c3e3e6c82.png)

2.  Setting <img src="https://render.githubusercontent.com/render/math?math={\color{white}D(r)=\frac{D_0}{(1+(\frac{r}{r_c})^2)}}#gh-dark-mode-only">

![Screen Shot 2022-02-25 at 2 05 18 PM](https://user-images.githubusercontent.com/99752242/155663268-f3f51eef-79c5-4e38-b2e5-cd302af79a8a.png)

3. Using solve_ivp instead of odeint <br>
The result is even more disastrous... The CR number density even drops below the initial density. 

![Screen Shot 2022-02-25 at 1 25 42 PM](https://user-images.githubusercontent.com/99752242/155659055-fa253633-5eb7-47bd-83b5-af73c739b1d5.png)
![Screen Shot 2022-02-25 at 1 25 51 PM](https://user-images.githubusercontent.com/99752242/155659073-1f31cf9c-6a94-40a0-8c8b-24f40d25a564.png)

4. Cartesean coordinate <br>
I am not sure how to do it... Should I substitute all the r with sqrt(x^2 + y^2)? If this is the case, I will have dx and dy in my ode but neither odeint nor solve_ivp can deal with multivariable. Or should I simply throw away the term 1/r^2 and r^2 in the ode? 

#### 2. Questions 
1. I found that if I change the boundary from [0.0001, 20] pc to [1, 20] pc, while keeping the same BCs (ie. at boundary, n=10^-9 cm^-3 and dn/dr=10^-9 cm^-4), the curve becomes smooth. The values of the solved CR density, n, will be larger as I increase the lower boundary. This led me to wonder if the spikes in the above curves are caused by the small values... 

2. What is the shape I should expect from the diffusion curve? I am trying to simulate the diffusion of CR particles as it enter a MC from the ISM. So I think I should expect the CR number density to decrease as it goes into the MC (ie. a decreasing curve as r increases). But the current shape of the curve shows an increasing number density... Adding a minus sign to the equation cannot solve this as the minus sign will be taken out as a constant, resulting in the same curve as without. 

3. How do I know the solution is correct? Even if the shape of the curve looks right, the values of n might still be off. Is there any way I can check the solution? Perhaps using another solver to cross check? Or comparing with real data?

#### 3. To be continued 

1. Trying the boundary condition as Ddn/dr = j(E) flux through the boundary 
2. When I have a diffusion curve that looks right, I will add the energy dependency to the D to scale the curve. 


