This project aims to study some cases related to boundary layer transition, a well known phenomenon in Fluid Mechanics but still hard to predict on real cases.

The core of the repository is the implementation of methods that can help predict the boundary layer point of transition on 2D geometries, such as aerodynamic airfoils. It is relevant to point out that these methods work well under certain geometries or conditions, so bear in mind about its limitations and range of application.

## Dynamic mode decomposition (DMD)
The dynamic mode decomposition (DMD) considers the flow to be made up of an overlapping of dynamic modes, each one associated to a specific mechanism or fluid structure that develops within the flow. Each of these can be analyzed and understood in an isolated and simple way if a flow mode decomposition is carried out. As far as boundary layer transition is concerned, the linear stability theory (LST) accomplishes transition prediction by evaluating the spatial growthrate of the TS waves, along with the eN criteria. The DMD method aims for the same objective, but it is based on a completely different physico-mathematical model in comparison with the LST, in terms of the spatial growthrate measurement of the disturbances associated to the TS waves. Once it is applied, it is possible to analyse not only flow transition but also all the flow mechanisms in isolation so that its behaviour and its development is properly understood.

Thus, in this repository one of the multiple versions of DMD is implemented for a very particular case of an airfoil.
The case taken is a natural laminar flow airfoil NLF0416 with these freestream conditions: 
* M = 0.1
* Re = 4000000
* AoA = 1 deg

Furthermore, some validation data about this particular case is available at 

_A transition prediction method for flow over airfoils based on high-order dynamic mode decomposition,
Chinese Journal of Aeronautics_, 
Mengmeng Wu, Zhonghua Han, Han Nie, Wenping Song, Soledad Le Clainché, Esteban Ferrer,
Volume 32, Issue 11, 2019, Pages 2408-2421, ISSN 1000-9361. 

 The way the analysis is performed is as follows:
1. It is assumed that the case is 2D; if it's 3D there's a big chance of introducing a lot of noise to the DMD method, due to the three dimensional structures developed in such configuration. 
The case has been solved with the open-source CFD software SU2, meshed with Hypermesh and Paraview has also been used to ease the postprocessing. 
2. Once the case is solved, the postprocessing begins with the generation of the grid whose points constitute the so called DMD _snapshots_ that will be fed to the DMD solver afterwards. These points are located along the chord of the airfoil and arranged normal to the wall, at the considered point. For example, the following figures show some snapshots arranged at the segment '0010' (covering from the leading edge to the 10% of the airfoil chord):

<img src="https://user-images.githubusercontent.com/29286764/178140012-d0bde375-f9c3-43bc-a49f-ad6e5ff480d2.png" width="600" height="500">
<img src="https://user-images.githubusercontent.com/29286764/178140146-3ba46264-165f-4f2c-8772-6280087f72c7.png" width="600" height="500">

3. Having generated all the points of the grid, it is time to interpolate the solution between the nodes of the mesh and the points of the DMD grid, since the snapshots that will be fed to the DMD solver will carry not only spatial information of the snapshot (where it is located) but also the flow magnitudes at each point of each snapshot. 
This interpolation stage is performed using a Paraview macro, that takes all the points generated in point 2 and interpolates the solution to them.
4. Once the interpolation is done, it is necessary to structure the data coming out of Paraview and arrange it in a _snapshot _format.
After this structuring is done, all the snapshots are fed to the DMD solver and the output is a list of the eigenvalues associated to the fluid structures (eigenvectors) developed in the flow. To 
