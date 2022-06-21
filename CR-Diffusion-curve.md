### 21 June 2022

#### 1. Updates
Added Magnetic mirroring/focusing to 1GeV CR propagating through filament ID 4. Left in the figure is without magnetic scaling and the right on is with scaling. <br>
Scaling used is 
![Screen Shot 2022-06-21 at 2 19 59 PM](https://user-images.githubusercontent.com/99752242/174729847-77160c2f-e398-475b-bc11-aa39ae85149a.png), where 
![Screen Shot 2022-06-21 at 2 20 27 PM](https://user-images.githubusercontent.com/99752242/174729910-a9a38d65-a2d9-42db-b386-1c3a05d2867b.png)

![Screen Shot 2022-06-21 at 2 16 28 PM](https://user-images.githubusercontent.com/99752242/174729349-a157c678-036c-4029-94e2-a0960f889f9d.png) <br>

Magnetic field profile used is the one without cut-off. <br>
Magnetic field strength at the edge of the cloud can get as low as ~2 uG, lower than the ISM value of ~5 uG. <br>
Magnetic field profile with and without cut-off produces the same gamma-ray spectrum but different differential number density of CR.<br>
![Screen Shot 2022-06-21 at 2 22 44 PM](https://user-images.githubusercontent.com/99752242/174730288-8f49bb64-8277-49e3-85a1-a6e8620ccdd7.png)<br>
![Screen Shot 2022-06-21 at 2 28 34 PM](https://user-images.githubusercontent.com/99752242/174731227-4c1f078f-1b80-4e81-be55-cd954bb167a2.png)


### 12 April 2022

#### 1. Updates
First, I realised the tiny drop in the diffusion in the decreasing B field region is in fact numerical. The solver I use solve the ODE in their designed step size and use interpolation to find the solution for the s values I input. I then enforce a maximum step size for the solver and the problem is solved. I have tried solving with a few different clouds and the solution is smooth and there is no strange dips.<br>

Second, to tackle the indifferentiable part in the total number density plot from last week, I tried 2 methods. <br>
1. The first being solving the ODE continuously instead of breaking it up into 3 parts.<br>
I did not implement numerical differentiation. I still stick with doing the differentiation by hand because I do not know how to numerical do the algebra to find d^2n/ds^2. But I did define a function that has different form in different position. This function will be solved by the solver odeint.  <br>

The solution of diffusion of CR from the right is shown below. I also zoom into the part which B field strength is changing. 
![Screen Shot 2022-04-12 at 2 53 11 AM](https://user-images.githubusercontent.com/99752242/162809497-ee73c243-58e4-44b5-a715-c99cc11d0392.png) 

The superposition of the diffusion from the left and the right is shown here. <br>
![Screen Shot 2022-04-12 at 3 05 14 AM](https://user-images.githubusercontent.com/99752242/162811555-85103d73-3980-4e25-a394-e6f0b8172eac.png) <br>

However, when I add the two solution together, it is not what I have expected... Indeed the curve is now smooth and there is a bump in the core where B field is the strongest. BUT the edges have higher number density than the centre and the number density in the constant B field region changes fast and it decreases. I expected the number density in the constant B field region to be constant as the B field is constant and definitely not decreasing. I also expected the number density in the core will be the global maximum, not a local maximum. <br>

![Screen Shot 2022-04-12 at 12 21 30 PM](https://user-images.githubusercontent.com/99752242/162879906-e07faf3d-e6ad-4017-88b7-40aa34d2b681.png) <br>

The only way I can think of to interpret this result is that CRs diffuse very fast to the other edge of the cloud so there isn't so much accumulation inside the cloud and the two sides of the cloud holds the most number of CRs. <br>

The ODE is also solved for cloud ID 5 with p = 1.5, R_flat = 0.02 pc and n_c = 7e4 cm^-3. The result is shown below. There is a sharper change in number density around the core and the number density is higher in general which I think is reasonable as the B field of ID 5 is generally stronger than that of ID 1 due to the larger core density (ie. n_c = 7e4 cm^-3 vs 0.4e4 cm^-3), despite the rate of decrease of density is lower (p = 1.5 vs 2.1). 

However, on the other hand, since the rate of decrease of density is lower in ID 5 (p = 1.5 vs 2.1). I also wonder if the result should change less sharply instead of the more sharply seen on the plot. 

![Screen Shot 2022-04-12 at 2 52 34 PM](https://user-images.githubusercontent.com/99752242/162898624-982720ef-a7f0-49ae-9666-aaa4956e9c68.png)

2. Breaking the ODE into 3 parts, solve them separately and combine them <br>
This was what I had done last time but this time I have imposed maximum step size to the solver so the result is better. I also realised I can access the boundary conditions dn/ds in the later two parts despite not knowing the exact flux at that location. I only need to know dn/ds and the solver actually solves this for me so I can get the BC in all regions. <br>   

However, the final result is different from the the one above. Values of the number density is slightly lower. 
![Screen Shot 2022-04-12 at 3 23 11 AM](https://user-images.githubusercontent.com/99752242/162814327-79616a04-7401-4353-a134-1814e98aee90.png) <br>

When I do superposition, the result is completely different from above. This is much more like I expected but there is this discontinuity around 1.75 and 2.25 pc. I am still looking at why this happens. <br>
![Screen Shot 2022-04-12 at 3 25 20 AM](https://user-images.githubusercontent.com/99752242/162814650-e8ea1f70-2b45-473e-86c2-9c1892057529.png) <br>

The bigger problem is which solution to trust. I have looked at the data points of each result, the second method is just slightly off from the first more and more as s increases. This small difference I believe is what made the big difference in the final result after superposition. <br>

### 7 April 2022

#### 1. Updates
This week, I have fixed some wrong calculations from last week. Unfortunately, I am still fixing the diffusion of the CR from both sides of the cloud so I didn't get to start the following steps ie. CR density spectrum and gamma-ray emissivity. <br>

First, I have change the expression of the density profile. I used (s-l) instead of s. l is the centre of the cloud which I set to be 2pc. Then I rewrote the ODE. Now the density profile is consistent with the ODE. I have also generated the results from the new ODE. 

Second, before producing the CR spectrum, I have to consider the diffusion of CR from both sides of the cloud. <br>

In my previous calculation, I have set the left edge of the cloud to be 0 pc, centre to be 10 pc and the right edge of the cloud to the 20 pc. However, I have only simulated the diffusion of CR from the left edge to the centre of the cloud. I completely ignored that CR will also diffuse all the way to the right-edge of the cloud. <br>

Therefore, I have changed 2 things from the previous calculation. <br>
1. The size of my cloud has decreased from 20 pc to 4 pc. Now, the left edge, centre and right edge are 0, 2 and 4 pc respectively. 
2. I have model the diffusion of CRs throughout the whole cloud from 0 to 4 pc, instead of just stopping at the centre like last time. To do so, I have again broken up the cloud into 3 regions, the first from 0 to 1.75 pc, the second from 1.75 to 2.25 pc and the third from 2.23 pc to 4 pc. The first and the third are the constant B field region, and the second is the changing B field region. I then combined all 3 regions to plot the diffusion of CR from the left through out the whole MC. I have attached the density profile, magnetic field profile and diffusion in different regions and combined below. <br>

I think there is something wrong with the region 2-2.25pc -- There is a dip from the middle. I still have not figured out why... <br>

Nevertheless, I have used this result to proceed. I then consider the diffusion of CR from the right side of the cloud. Since I took the cloud to be symmetric about the centre, the diffusion from the right side should be the same as that from the left side, except reflected about the centre. I then add up the number density of CR from the right and from the left at every position s in the cloud and plotted the diffusion of CR in the cloud contribution from diffusion from the left and the right. The result is, however, strange. I believe it is caused by the dip in 2-2.25 pc. Again, I still have not fixed this part. 

![Screen Shot 2022-04-07 at 1 46 11 PM](https://user-images.githubusercontent.com/99752242/162128823-b6d87c5a-6a3e-4abd-8d11-b986eae6c6e1.png)

![Screen Shot 2022-04-07 at 1 46 22 PM](https://user-images.githubusercontent.com/99752242/162128850-605c67ae-6d28-4483-aa7c-d0ffd8b5b6e6.png)

![Screen Shot 2022-04-07 at 1 52 11 PM](https://user-images.githubusercontent.com/99752242/162129524-d827cedf-493e-4be7-87be-fa1735de0a30.png)

![Screen Shot 2022-04-07 at 1 52 28 PM](https://user-images.githubusercontent.com/99752242/162129565-233039e4-4915-41c3-ae67-c4161d6432c8.png)

![Screen Shot 2022-04-07 at 2 51 57 PM](https://user-images.githubusercontent.com/99752242/162137754-f9071968-5077-4831-8457-ca096c0c5a52.png)

![Screen Shot 2022-04-07 at 1 53 07 PM](https://user-images.githubusercontent.com/99752242/162129650-1372be90-6b74-46a6-8313-046d6c225cf6.png)

![Screen Shot 2022-04-07 at 2 02 00 PM](https://user-images.githubusercontent.com/99752242/162130719-3fad1d16-adb2-48e9-924d-08716e071905.png)

![Screen Shot 2022-04-07 at 2 05 49 PM](https://user-images.githubusercontent.com/99752242/162131224-42c6fe02-1538-4f05-ab6a-356e43edb3c4.png)

![Screen Shot 2022-04-07 at 2 48 12 PM](https://user-images.githubusercontent.com/99752242/162137190-50910b3f-9cd9-4526-bfde-532a27c09495.png)


### 1 April 2022

#### 1. Updates

This week, I have dealt with adding magnetic field to the cloud. <br>

I first determined the density of the filamentary cloud. According to Arzoumanian 2011, in the nebula IC5146, there are 27 filamentary structure following a cylindrical density profile. <br>
![Screen Shot 2022-04-01 at 3 39 00 PM](https://user-images.githubusercontent.com/99752242/161217712-dccc169d-4c7b-419d-944f-617cf162afb0.png) <br>
s is the radial position in the cloud with 0 being the centre, n_c is the density at the centre of the filament, R_flat is the characteristic length scale of the flat innermost portion of the profile, the index p describe how fast the density drops from the centre. 

I took data from filamentary structure ID 1 to do the modelling. <br>
![Screen Shot 2022-04-01 at 3 43 38 PM](https://user-images.githubusercontent.com/99752242/161218399-50fba88a-400e-4121-a097-735128ac64a4.png) <br>

The density profile is shown below. Note that this profile starts from the edge of the cloud, not the centre. I kept 0 as the edge of the cloud as I thought it would be easier to compare the result from my previous ones.<br>
![Screen Shot 2022-04-01 at 3 44 25 PM](https://user-images.githubusercontent.com/99752242/161218513-461263b1-8b20-4084-a636-7401a101df76.png) <br>

I then modelled the magnetic field of the cloud according to Crutcher's plot. <br>
![Screen Shot 2022-04-01 at 3 47 11 PM](https://user-images.githubusercontent.com/99752242/161218930-0e699f84-fd24-4f62-9abf-0df84d3743e9.png) <br>

From the plot, the magnetic field strength is constant when density is lower than 300 cm^-3. When density is higher than 300 cm^-3, the magnetic field strength follows a power law. For the filamentary structure ID 1, the density of cloud from 0 pc to 9.6001 pc falls below 300 cm^-1 so the magnetic field strength is constant at 9.955 uG. From 9.6001 pc to 10 pc (where I set to be the centre of the cloud), the magnetic field strength follows a power law. <br> So I broke the magnetic field up into 2 parts, which is also done in Wang 2020.<br>
![Screen Shot 2022-04-01 at 3 56 42 PM](https://user-images.githubusercontent.com/99752242/161220553-8ec35538-b8fd-4282-a3cf-e8caecd105a0.png) <br>
B_0 is 9.995 uG, n_0 is 300 am^-1 and alpha is found to be ~2/3 using data from Crutcher. 

The magnetic field profile is as follows.<br>
![Screen Shot 2022-04-01 at 3 55 41 PM](https://user-images.githubusercontent.com/99752242/161220404-490e1e74-2c2a-4ef3-a7a1-a95fce468330.png) <br>

I then solve the ODE in 2 parts, one in the constant B field region and the other in density-dependent B field region (and hence portion dependent). <br>

Combining the two parts, the diffusion of CR in IC5146 ID 1 is as follows. It looks like a straight line but in fact the end is slightly curved. <br>
![Screen Shot 2022-04-01 at 4 00 53 PM](https://user-images.githubusercontent.com/99752242/161221241-93f585ef-ec80-417c-b6db-18715001761e.png) <br>

Here I show only the diffusion in the density-dependent B field region and I increased the length of the cloud so the centre is at 30pc so to see the power-law effect. This is only for demonstration.<br>
![Screen Shot 2022-04-01 at 4 08 37 PM](https://user-images.githubusercontent.com/99752242/161222522-7652bd57-d255-44f3-bd2d-cccca413927b.png)<br>


### 24 March 2022

#### 1. Updates
1. I tried to find out what happened to the diffusion curve when I added the magnetic field profile. <br>
The first thing I noticed was that the solution did not converge when I increased or decreased the step size. The solution itself is not reliable and it is most probably caused by computational error and I suspect it is because the B field was changing too rapidly. I then tired to construct a slower-changing B field, which I just assumed B field strength increases linearly in position. The solution is much better and it converges. This shows that the spikes and drops in previously solution was indeed due to the fact that the solver was not able to capture the rapidly changing B field. <br>

![Screen Shot 2022-03-24 at 12 06 35 PM](https://user-images.githubusercontent.com/99752242/159840236-ef8745d6-6d30-43cf-bce9-c92411a48030.png) <br>

![Screen Shot 2022-03-24 at 12 06 57 PM](https://user-images.githubusercontent.com/99752242/159840300-5e68bbde-f40f-49e5-91fd-2964cf537b6b.png) <br>

![Screen Shot 2022-03-24 at 12 07 17 PM](https://user-images.githubusercontent.com/99752242/159840332-91d93ed4-ee57-4f22-b57e-bfd21b5a9ed2.png) <br>

#### 2. Discussion/Questions
I am still thinking how to construct a useful magnetic field profile. These are the thoughts and questions I have. <br>

1. From Crutcher's plot on magnetic field strength vs column density, I know that magnetic field strength changes with density of the cloud. So I first need to construct a density profile of the cloud. Since we are interested in the diffuse region of the cloud (zone 2), I should then only consider the density of this region. I am thinking how to construct a reasonable density profile for the diffuse region. Later, I will apply this model to a filamentary cloud, I am also thinking to take into account the density of filamentary cloud when constructing my density profile. <br>
When I have the density profile of the cloud, then I can just take the value of the B field strength from Crutcher's plot. 
![Screen Shot 2022-03-24 at 1 01 05 PM](https://user-images.githubusercontent.com/99752242/159845699-e5ce2471-dc9a-4e44-8f25-91b4f20dcdbe.png)

2. Should I take into account how the B field line changes inside a cloud? When B field line enters the cloud, due to the increase in density, the field lines will have a hourglass shape, pitched in the middle of the cloud. Should I also think about this when I construct my B field profile? Or is it sufficient to just take the data from Crutcher's plot?


### 18 March 2022

#### 1. Updates
1. I have set up an arbitrary magnetic field profile by assuming it follows a power law. <br>
I set the B field strength in the boundary to be 5 uG and that in the densest part of the cloud to be 15 uG (Crutcher 1999). Then I found the corresponding spectral index to be 0.09. <br>
![Screen Shot 2022-03-18 at 2 38 27 PM](https://user-images.githubusercontent.com/99752242/158950081-4713e757-a8de-4ee4-8953-4272e048db78.png) <br>

I then tried to added this to the diffusion equation. Since the B field is position-dependent hence the gyro-radius and the diffusion coefficient, I rewrote and solved the new ODE. <br>

The boundary condition I used was the same as last time. For <img src="https://render.githubusercontent.com/render/math?math={\color{white}\frac{d}{ds}(\frac{dn}{dE}) = \frac{J}{D}}#gh-dark-mode-only">., The value of the gyro-radius I used in the D was taken to be the gyro-radius at the boundary, that is when B = 5 uG as defined in my profile. <br>

However, the resulting diffusion curve was not satisfactory. I hope it will be better once I include a more physical B field profile.  
![Screen Shot 2022-03-18 at 2 52 42 PM](https://user-images.githubusercontent.com/99752242/158951741-0780d07c-56fe-42fa-820e-588c5d9c2604.png)

2. I have written up a python script to extract information on any clouds from the MD catalog. 

3. I have extracted data from the flux spectrum from Padovani 2009 and interpolated the data.   

#### 2. Questions 
1. The magnetic field profile I set up was very arbitrary. How can I obtain magnetic field information for the type of molecular cloud I am working on? In your paper, you mentioned that the B field profile is the position-dependent characteristic B field strength. How do I obtain the characteristic magnetic field profile?

2. I would like to get a more physical picture on what I am simulating. <br>

I am simulating the diffusion of CRs in a molecular cloud as CRs enter the cloud from the ISM. I think the cloud I am simulating looks something like the figure in your paper. So CR would be going from zone 1, the ISM and enter the MD in zone 2 and eventually travels to zone 3. So the boundary I now have in my ODE is the boundary between zone 1 and zone 2. <br>

What I have in mind is that: CRs are travelling in the Alfven velocity in the ISM (zone 1). As they enter the more diffuse part of the cloud, they undergo diffusion. So CRs are travelling slower in zone 2 than in zone 3. However, in the caption of the figure, it says that CRs becomes decreasingly diffusive in zone 2. It seems to be opposite to what I have in mind. So I am not very sure if I have the correct physical picture in mind. <br>

![Screen Shot 2022-03-18 at 3 26 29 PM](https://user-images.githubusercontent.com/99752242/158955863-c86fd6cd-7c73-42d4-b2c3-170143fdc544.png)

3. A question on CR streaming instability. Is it correct to say the following?: CRs are travelling in the speed of light microscopically in the ISM, diffuse part of the MD and dense part of the MD. But macroscopically, CR are travelling in the Alfven velocity in the ISM, diffusion velocity in the diffuse part of the cloud. 
I ask this questions because if CRs are travelling in the speed of light in the densest part of the cloud while in the ISM, they are travelling in the slower Alfven velocity, then aren't CRs gaining energy inside the cloud? So I wonder if it is due to the microscopic and macroscopic velocity. 

### 11 March 2022

#### 1. Updates

This week, I have done 3 things. <br>
1. I changed the form of the diffusion coefficient to account for the turbulent system in the cloud. <br>
The new diffusion coefficient is   
<img src="https://render.githubusercontent.com/render/math?math={\color{white}D(E,s) = D_0[\frac{r_g(E, <|B|s>)}{r_{g,ref}}]^{\delta}}#gh-dark-mode-only">, <br>
where where <img src="https://render.githubusercontent.com/render/math?math={\color{white}<|B|s> = |B(s)|}#gh-dark-mode-only"> , which is the characteristic mean strength of B field at some position s, and <img src="https://render.githubusercontent.com/render/math?math={\color{white}\delta = \frac{1}{2}}#gh-dark-mode-only"> to account for the cloud turbulence system in the cloud. <br>
Here, I assume B = 5 uG, is a constant which does not change with position. So the diffusion coefficient can be written as<br>
<img src="https://render.githubusercontent.com/render/math?math={\color{white}D(E,s) = D_0[\frac{r_g(E, B)}{r_{g,ref}}]^{\frac{1}{2}}}#gh-dark-mode-only">, where <img src="https://render.githubusercontent.com/render/math?math={\color{white}r_g = \frac{\sqrt{2Em}}{qB}}#gh-dark-mode-only">.

2. I computed the differential CR number density at 1GeV at the boundary <img src="https://render.githubusercontent.com/render/math?math={\color{white}\frac{dn}{dE}}#gh-dark-mode-only">. <br>
<img src="https://render.githubusercontent.com/render/math?math={\color{white}\frac{dn}{dE} = N_0(\frac{E}{E_ref})^{-2.1}}#gh-dark-mode-only"> <br>
Energy density = <img src="https://render.githubusercontent.com/render/math?math={\color{white}\int^{E_max}_{E_min}\frac{dn}{dE}EdE}#gh-dark-mode-only"> <br>
This is calculated by considering the the energy density at the boundary, which is 1.4 eV cm^-3, by using the equation <br>
<img src="https://render.githubusercontent.com/render/math?math={\color{white}1.4 = \int^{E_max}_{E_min}N_0(\frac{E}{E_{ref}})^{-2.1}EdE}#gh-dark-mode-only">, <br>
where E_max = 1 PeV, E_min = 1 GeV to account for only high energy CRs and E_ref is set at 1 GeV.
The N_0 is the differential CR number density at 1GeV. In this equation, it is the differential CR number density at 1GeV at the boundary. <br>
Solving for N_0, I found that <br>
<img src="https://render.githubusercontent.com/render/math?math={\color{white}\frac{dn}{dE} = N_0 = 1.87\times 10^{-19} cm^{-3} eV^{-1}}#gh-dark-mode-only">. <br>

3. I fixed the value of <img src="https://render.githubusercontent.com/render/math?math={\color{white}\frac{d}{ds}(\frac{dn}{dE}) = \frac{J}{D}}#gh-dark-mode-only">.
The amended value is <br>
<img src="https://render.githubusercontent.com/render/math?math={\color{white}\frac{d}{ds}(\frac{dn}{dE}) = 5 \times 10^{-20} cm^{-3} pc^{-1} eV^{-1}}#gh-dark-mode-only">, <br>
which is the change of CR number density with respect to location in pc.

The resulting diffusion I obtain is as follow.<br>
![Screen Shot 2022-03-11 at 2 15 29 PM](https://user-images.githubusercontent.com/99752242/157812932-2e57c58c-0fec-4f3c-8771-bc055d27e55f.png) <br>
Sanity check: slope of the straight line equals to J/D. 

#### 2. Questions
1. For boundary conditions, I have used the differential number density ay 1 GeV and differential flux at 1GeV. However, the CRs entering the cloud should have different energies. How physical it is for me to just take the value at 1GeV as my BC? Should I include the spectrum of CR instead? 

2. The molecular cloud I am simulating is a toy cloud. In reality, which type of molecular cloud are we interested in? What is the scale or the stage the cloud? As we want to model the gamma ray emission of CR from molecular cloud and then compare it with the data from Fermi-LAT, I think the cloud I model should depend on the cloud which we are getting Fermi data from?

### 4 March 2022 

#### 1. Updates

This week, I have worked on the 1 dimensional diffusion equation with a constant diffusion coefficient <br>
<img src="https://render.githubusercontent.com/render/math?math={\color{white}\frac{dn}{dt}=\frac{d}{ds}(D_0\frac{dn}{ds})}#gh-dark-mode-only">, <br>
where s is the location into the cloud.  <br>

The initial CR number density n0 is 10^-9 particle cm^-3, which is the CR number density in the ISM. 
The initial dn/ds is taken to be J/D, where J is the flux of 1 GeV CR proton from Padovani 2009. The value of J is 10^-9 particle cm^-2 s^-1 sr^-1 eV^-1 from Padovani. This is the flux of CR proton coming from sources in the ISM, which there are 10^-9 CR protons going through a unit area in unit time in a certain direction per energy. The value I used in my code is J = 10^-9*10^9 cm^-2 s^-2 sr^-1, which I multiplied the value by 1GeV to get rid of the eV^-1 in J. The boundary condition of dn/ds will then be ~10^28, which is >> than n0 = 10^-9. I don't think this is right. Moreover, the value of J is also per solid angle as well, which means direction. But I am dealing with a 1D diffusion, which means CRs will enter the cloud only in one dimension. I don't know how to express J in only one direction. 

Nonetheless, I solved the ode with the the above mentioned BC. The shape is same as expected: a linearly increasing CR density with position in the cloud. The slope of the line is also the same with D/J, which passes the "sanity check". But the values of n are concerning... This is due to the extremely large BC used. 

![Screen Shot 2022-03-04 at 3 14 39 PM](https://user-images.githubusercontent.com/99752242/156716931-3820e050-d985-48cd-9029-e4b54ba0351c.png)

I have also added energy dependence (energy of CR proton) to the constant diffusion coefficient. The diffusion coefficient then becomes <img src="https://render.githubusercontent.com/render/math?math={\color{white}D_0\frac{r_g(E,B)}{r_0(E=1GeV, B=5uG)}}#gh-dark-mode-only"> <br>
The energy dependent part is a constant so it will not change the form of the diffusion curve. It will only scale the curve up and down.

I have tried 3 cases with a fixed B field strength at 5um, they are E = 0.1, 1 and 10GeV. 
For E = 1GeV, the energy dependence part = 1 so there is no change in the plot.

![Screen Shot 2022-03-04 at 3 36 47 PM](https://user-images.githubusercontent.com/99752242/156719912-78fedb67-2304-40af-8536-828c5a18837e.png) <br>

For E = 0.1GeV, the values of n increases by one order. This is because the diffusion coefficient is smaller so the CR protons are diffusing slower, worsening the traffic jam and accumulate more protons in the cloud. 

![Screen Shot 2022-03-04 at 3 36 12 PM](https://user-images.githubusercontent.com/99752242/156719816-da1c24b5-84dc-4785-a15b-9f5184571eee.png) <br>

For E = 10GeV, the values of n are smaller than the case without energy dependence. This is due to a larger diffusion coefficient hence particles are diffusing faster. There is less accumulation of CR in the cloud.

![Screen Shot 2022-03-04 at 3 35 32 PM](https://user-images.githubusercontent.com/99752242/156719740-2bd8fd15-ce3c-449a-b29d-bf1ca877d7b3.png) <br>

#### 2. Questions 
1. What form of diffusion coefficient should I use for 1D diffusion. I think the expression <img src="https://render.githubusercontent.com/render/math?math={\color{white}\frac{D_0}{(1+\frac{r}{r_c})^2}}#gh-dark-mode-only"> is not applicable anymore because this expression means the diffusion coefficient will decrease radially, ie. particles diffuse slower as the radial distance increases. 

2. In the previous meeting, you mentioned there are 2 possible forms of the diffusion curve: an increasing curve when the CR velocity is slower than the diffusion velocity, and a decreasing curve when the CR velocity is larger than the diffusion velocity. I wonder if it is physical to obtain a decreasing diffusion curve which CR density decreases. CRs stream in almost the speed of light so it is impossible for the diffusion velocity to be higher than the speed of. light. Even if the streaming velocity is not as high as the speed of light, it is also hard to imagine a case where diffusion happens faster than CR's original speed. 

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


