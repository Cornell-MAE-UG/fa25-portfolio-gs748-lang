---
layout: project
title: "Mechanics of Engineering Materials: Torque Wrench Design"
description: Class project
---

5.1 The Baseline Design
5.1.1 Results
1.Results from hand calculation of base design showing maximum normal stress (any-where) and deflection of the load point.
After much experimentation, we decided on the dimensions of the wrench. The length was 24 inches with a width of 0.4375 inches and a thickness of 0.5 inches. The material Tool Steel AISI W1 (Water-hardening) was found to be the most promising with a load point deflection of 1.0896 inches and a maximum normal stress of 37616 psi.
2.Results from FEM calculation of base design. From the FEM find the maximum normal stress (anywhere) and deflection of the load point.
Based on the dimensions and material given above, our maximum normal stress anywhere was 75855 psi and our deflection of the load point was 1.0247 in. 

5.1.2 Questions
1.How do the FEM and hand calculated maximum normal stresses compare? If they differ significantly, why?
Our hand calculations were under half of maximum normal stress from the FEM. This difference may be a result of some geometric simplification made in the calculations as they are not able to fully capture the boundary conditions we made so the load distributions may have been different. 
2.How do the FEM and hand calculated displacements compare? If they differ, why?
The two values are significantly closer together with only about a 0.065 margin of error. This may have occurred because of constraints added to the FEM that were not taken into account in the hand calculations. 

5.2 Your Design
5.2.1 Results
1.Image(s) of CAD model. Must show all key dimensions.
![TorqueWrenchCAD]({{ "assets/images/TorqueWrenchCAD.png" | relative_url }}){: class="projects"}
![TorqueDimensions]({{ "assets/images/TorqueDimensions.png" | relative_url }}){: class="projects"}
2.Describe material used and its relevant mechanical properties.
The material used was Tool Steel AISI W1 (Water-hardening). The Youngs Modulus is an average of 30.3 x 106psi with a tensile strength of 149.5 x 103 psi, a KIC of 30 x 103 psi in and fatigue strength of around 70 x 103 psi. It also has a Poisson's ratio of 0.29. The material is made mostly out of iron with slight percentages of carbon, magnesium, and silicon.
3.Diagram communicating how loads and boundary conditions were applied to your FEM model.
![TorqueDiagram]({{ "assets/images/TorqueDiagram.png" | relative_url }}){: class="projects"}
4.Contour plot of maximum normal stress from FEM
![TorqueContour1]({{ "assets/images/TorqueContour1.png" | relative_url }}){: class="projects"}
![TorqueContour2]({{ "assets/images/TorqueContour2.png" | relative_url }}){: class="projects"}
5.Summarize results from FEM calculation showing maximum normal stress (anywhere) and load point deflection
For the maximum normal stress, we found that the maximum point was at the point of contact where the drive meets the handle in the direction opposite to the force and the minimum was at the same point in the direction the force is acting in. For the load point deflection, we found that the greatest deflection happened the furthest point away the drive and the minimum happened at the top of the drive. 
6.Give weight in lb, cost in USD and summarize recyclability, machinability and corrosion resistance of your design.
The material has a density of 0.2835 lb/in^3 and costs 1.45 USD/lb. It can be recycled, however not a functional recycle, or disposed of in a landfill but it is not biodegradable and can not be burned for energy. It is slightly susceptible to corrosion. It is not suitable for welding, metal casting, metal press forming or metal deep drawing and has limited use for metal cold and hot forming. 

5.2.2 Reflection
This design would clearly be just a first step. A lot of other factors would come into the
process and a lot to know. Address the questions below with a few lines for each question.
1.What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?
Other factors would be the accessibility of the material as well as the carbon footprint that comes with manufacturing not only the wrench, but also the base material. Furthermore, as discussed in the base example, the length of the wrench would be greater than the lever arm, with the grip adding additional inches. The overall ergonomics of the wrench would need to be taken into consideration.
2.What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?
To fully design a torque wrench, we would need to know what tools we have access to for manufacturing, what budget we could have when producing, whether we would be mass producing or not. We would also need to know how to perform a higher level analysis on our piece while also creating a more in depth CAD which would require us to know when the torque wrench would be used. 
3.Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?
We would turn to textbooks, user manuals, material databases, and other people in our field to gain new knowledge and skills we would need for the job. 
4.As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?
Since engineering is so dependent on the latest technology and science, continuing to learn and be aware of new discoveries and new processes would allow us to continue to apply that knowledge in real world scenarios in the most efficient way possible. We envision continuing in our fields by attending scientific conferences, keeping up with scientific journals, and continuing to engage in thoughtful debate and conversation with others in our field. 

