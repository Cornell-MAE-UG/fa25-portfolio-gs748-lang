---
layout: project
title: "System Dynamics: The Heart as a Control System"
Description: Class Project
---
Teammates: Carlos Calderon, Gary Chau, Albert Zheng

Title: Heart of Gold
Topic of Interest: The Control of the Heart
Abstract: The heart is the system in the body which dictates the flow of blood throughout the body. When the heart can’t regulate the blood flow by itself, it needs external help such as medication or a pacemaker which simulates the control inputs of the system. This system was chosen because it’s a real world control problem that has inputs and where we can model it using a control loop. Thus said, in-depth research on the control inputs and healthy ranges for blood pressure and flow can be studied in order to build the state space model of the heart. This can then be designed with a controller in MATLAB that keeps the blood flow in a healthy range. 

Section 1: Heart Control Inputs; Gary’s Technical Report
Intro: Why the heart needs a control input
The body’s blood pressure is regulated by the baroreflex. The baroreflex is a mechanism of the nervous system that keeps the arterial pressure within a healthy range [1]. There are these stretch sensitive nerve endings that are named baroreceptors that can be found in the carotid sinuses of the neck. They detect the changes in the blood pressure by identifying how much the vessel walls stretch [2]. The signals are then sent to the brainstem where it responds to varying heart rate, the strength of contraction of the heart, and the tightness of the blood vessels. After the pressure decreases, the heart speeds up and the vessels constrict and vise versa for when pressure increases [1],[2]. In system dynamics, the baroreflex represents the controller, the heart and blood vessels are the actuators, and the circulatory system is the variable that is being controlled [3]. 
Heart failure is a major issue in many people in today’s age especially with more people resorting to sedentary lifestyles and unhealthy, unbalanced diets. The failure of the heart happens when the heart is unable to pump blood efficiently and effectively or as intended due to diseases or a damage or overload use of the heart’s muscles. However, the baroreflex is still able to detect the blood pressure changes and sends a signal to make the heart work harder but the heart can’t reach that goal [5]. In system dynamics, the controller is able to function properly but the actuator is not strong enough to execute the intended goal. Now this is where an external control input comes into play. This comes in the form of medication, mechanical pumps like a pace maker, and anything else that needs to help regulate the flow of blood. THis was the primary motivator for the project. 
Modeling the circulatory system
	The easiest way to model the circulatory system is the Windkessel model. The Windkessel model represents the load of the heart using the parameters peripheral resistance and total arterial compliance [11]. This model is similar to that of a simple RC circuit. The blood pressure is represented as P and is like the voltage in an RC circuit while the blood flow represented by Q is like the current. The device that acts as an artificial pump/the heart is the Qin while the stretching arteries are like the capacitor C, and the vessels that are small act like the resistor R. 

The conservation of volume gives the equation CdPdt=Qin-PR. It is a first order system with the time constant tau=RC and also the steady state pressure is P=RQin analogous to the RC circuit. This model however shows that pressure can be controlled in multiple ways; one by changing the R and two by changing the Qin.
Control Inputs:
	The fixes to heart failure are the control inputs of the system. A Vasodilator relaxes the blood vessels which in turn lowers the resistance R. Inotropes weaken the heart pump harder and the pacemaker is the implanted device that helps the heart beat [12].  The left ventricle assist device (LVAD) is also a pump where the blood flow depends on the speed [13]. The Vasodilator lowers R, inotrope raises Qin, a Pacemaker raises Qin through heart rate, and the LVAD pump adds Qin directly. 


	The LVAD pump was chosen as the control input because the speed was directly proportional to the flow of blood within the system while the other methods were more indirect. The input is used in the group’s state space model and closed loop controller. However, a limitation is that a normal person with heart disease would have to use different medications and or different medical devices at once which this model does not necessarily take into account. 

Section 2: Performance Metrics for the Heart; Gwendolyn’s Technical Report
Some of the key metrics for a healthy heart include heart rate, stroke volume, cardiac output, blood pressure, and mean arterial pressure. Heart rate is the speed at which your heart beats or compresses, and the healthy range for an adult is 60 to 100 beats per minute. This could also be thought of as the frequency of the system. [6] Stroke volume is the volume of blood ejected by the heart during each contraction. The healthy range is 60-100 mL per beat. [7] Cardiac output is how much blood your heart can pump in a minute and gives key insights on the strength of the heart. It can be calculated by multiplying the heart rate by the stroke volume. Its healthy range is 4-8 L per minute. Blood pressure is the amount of force your blood needs to travel through your arteries, and a healthy blood pressure reading is below 120/80 mm Hg. Lastly, mean arterial pressure is the average arterial pressure experienced throughout one cardiac cycle. It is calculated using the formula BP +⅓(PP), where BP is blood pressure and PP is pulse pressure. Its healthy range is between 70 and 105 mm Hg (Cleveland Clinic, National Library of Medicine). [8]

Figure 1: Shows the relationship between Cardiac Output and Mean Arterial Pressure [9]
When looking at the heart like a control system, some performance metrics come up, for example, at a steady state, or when the body is at rest, the heart must keep the mean arterial pressure within the healthy range because if it drops too low for too long, blood will not be able to reach the cerebral tissue and this would lead to loss of consciousness, but if the metric is too high, it could cause strain on the heart. This means that the heart must maintain almost zero steady-state error when it comes to this metric. Another example would be when the body requires more oxygen so the heart rate spikes, or the frequency experiences a step change. The time it takes a heart to increase its heart rate to the new required range would be the rise time. On the other hand, how fast the heart returns to its resting rate would be the settling time. Another example would be when the heart is dealing with a disturbance or when the body has an open wound. The heart senses the injury and increases its heart rate and pressure to continue delivering oxygen to the body while also maintaining blood pressure. If the wound is severe and blood loss is high, less blood is able to return to the heart, which lowers the cardiac output and blood pressure, forcing the heart to work even harder. In order to heal the wound, the heart must send oxygen to the injured cells over time, which is why poor heart health can lead to longer healing time. [10]

Section 3: State-Space Model for Artificial Heart; Carlos’ Technical Report

In order to build a state space model for our heart pump, we need to define entries for a set of vectors and matrices in order to decompose what could be one very high-order ordinary differential equation representing the motion of the system into a set of coupled first-order ordinary differential equations that can be more easily solved. These vectors and matrices will need to fit in this framework:

ẋ = [A]x + [B]u
y = [C]x + [D]u

The first step in building a state space model would be to define the inputs, outputs, and state variables to build the u, y, and x vectors. First, the input is constructed as uT = [P d Qin] which includes the measured pressure of the system, the disturbance, and the blood flow. Although the reference pressure Pref would normally be considered an input as well, because it does not change over time it has no effect on the state space model and isn’t needed for u. Next, the output y = [P], which is again the measured pressure. Because the system is closed-loop, P needs to be both an input and an output. For this system it makes sense to define the state vector xT = [u u̇], with u representing the pump speed. This means that ẋT = [u̇ ü].

The next step in building the state space model is defining the matrices A, B, C, and D. If we assume that a PI controller is in use, then:
 u(t) = KP*(Pref- P)+KI*0t(Pref-P) dt
u̇(t)̇=-KP*Ṗ+KI(Pref-P)
ü(t)=-KP*d2Pdt2-KI*Ṗ
Now let’s consider the conservation of volume equation from Section 2:
Ṗ=Qin- PRC
d2Pdt2=-ṖR*C=Qin- PRR*C2

Combining these two equations we get an expression for ü that we can use to construct the matrices A and B:
ü(t)=-KP*(Qin- PRR*C2)-KI*(Qin- PRC)=Qin*(-KIC+-KPR*C2)+P*(KIR*C+KPR2*C2)

A = 00 01  
B = (KIR*C+KPR2*C2)          0  00 (-KIC+-KPR*C2)         0 

Next, we can use the following equation which represents the effect of the blood flow and disturbance on pressure to fill in matrices C and D:

P=R*Qin+d
CT = 0 0
DT =  0 1 R

Using these four matrices and three vectors arranged as shown below thus gives us a complete state-space model for the closed-loop system.

ẋ = [A]x + [B]u
y = [C]x + [D]u

Section 4: Closed-Loop Control of Blood Flow; Albert’s Technical Report
Controller Design
My goal was to design a controller that helps an artificial heart reach a requested blood flow. I chose a proportional-integral (PI) controller because it can respond immediately to a change in the requested flow. The controller regulates the flow delivered by a  left ventricular assist device (LVAD).  It can also continue adjusting the pump command while an error remains. Previous research has investigated developing a similar controller. Wang et al. modeled a rotary blood pump that assists the left ventricle. Their model uses ventricular filing pressure to determine the desired pump flow and motor speed and electrical power to estimate the delivered flow. A PI controller then adjusted motor speed at each heartbeat to reduce the difference between the desired and estimated flow  [14]. I used the same feedback principle but simplified the actuator by treating commanded flow as the input to the pump. 
	I modeled the pump around an initial flow of 5L/min. Let u(t) be the change in commanded flow and x(t) be the change that represents the change in delivered pump flow, both measured in L/min. I assumed a first-order pump response with a time constant of 5 seconds:


	The time constant describes how quickly the modeled pump responds to a command. The connection to our Windkessel mode is through the arterial inflow (Qin). If the native heart’s contribution stays constant, a 1 L/min increase in delivered pump flow produces a 1 L/min increase in arterial flow. The resulting pressure response depends on the resistance and compliance of the circulation. My analysis focuses on how quickly the pump delivers the requested change in flow. 
	Error is defined as e(t) = Qref(t) – Qpump(t). The proportional term responds immediately when the requested flow changes. The integral term accumulates the error as the pump approaches the target. 
	My design target was to cut the 2% settling time in half without introducing overshoot. For a first order system, settling time is proportional to the time constant, so I targeted a closed-loop time constant of 2.5 seconds. The pump transfer function is G(s) = 1/(5s+1). Kp = 2 and Ki = 0.4 s-1 were selected. This gave the controller transfer function C(s) = 0.4(5s+1). Feeding the delivered flow back to controller gives the transfer function: 


Flow response and results: 
To test the controller, a step in requested pump flow from 5 to 6 L/min at t=5s was specified. I compared the predicted responses with and without feedback. For my test, 2% of the 1L/min step is 0.02L/min. I therefore measure settling time from the instant the request changed until the delivered flow entered and remained within 5.98-6.02 L/min.
	For a first order step response, the fractions of the initial error remaining after an elapsed time ts = e^-ts/τ. Setting that fraction to 0.02 gives, . Using MATLAB, I was able to determine that the PI controller cut the predicted settling time in half from 19.6s to 9.8s. Both responses approached 6L/min without overshoot. 

MATLAB response plot: 


The faster response requires a larger initial pump command. Immediately after the step, the flow rate error is 1L/min and the integral term is zero. With Kp = 2, the controller initially request a 2L/min increase above baseline, equivalent to a total command of 7L/min. The delivered flow is still 5L/min at that instant and rises gradually toward 6L/min. The controller therefore meets the settling-time target for the assumed pump dynamics, provided that the actuator can accept the initial command. A physical pump with a lower command limit could take longer to settle. 








Sources: 
[1] IEEE, "Baroreflex," IEEE Technology Navigator. [Online]. Available: https://technav.ieee.org/topic/baroreflex/ (accessed Dec. 3, 2026).
[2] M. Armstrong, C. C. Kerndt, and R. A. Moore, "Physiology, Baroreceptors," in StatPearls. Treasure Island, FL, USA: StatPearls Publishing. [Online]. Available: https://www.ncbi.nlm.nih.gov/books/NBK538172/ (accessed Dec. 3, 2026).
[3] T. Kawada and M. Sugimachi, "Open-loop static and dynamic characteristics of the arterial baroreflex system in rabbits and rats," J. Physiol. Sci., vol. 66, no. 1, pp. 15–41, 2016, doi: 10.1007/s12576-015-0412-5.
[4] B. Obeidou, "A troubling trend: Rising heart failure rates in young adults," Jackson Health System. [Online]. Available: https://jacksonhealth.org/blog/a-troubling-trend-rising-heart-failure-rates-in-young-adults/ (accessed Dec. 5, 2026).
[5] A. Malik, D. Brito, S. Vaqar, and L. Chhabra, "Congestive Heart Failure," in StatPearls. Treasure Island, FL, USA: StatPearls Publishing. [Online]. Available: https://www.ncbi.nlm.nih.gov/books/NBK430873/ (accessed Dec. 5, 2026).
[6] Cleveland Clinic Medical, “Heart Rate,” June 4, 2026. https://my.clevelandclinic.org/health/diagnostics/heart-rate (accessed Dec. 7, 2026).
[7] Cleveland Clinic Medical, “Cardiac Output,” June 17, 2022. https://my.clevelandclinic.org/health/diagnostics/23344-cardiac-output (accessed Dec. 7, 2026).
[8] National Library of Medicine, “Physiology, Mean Arterial Pressure,” Cleveland Clinic, https://www.ncbi.nlm.nih.gov/books/NBK538226/ (accessed Dec. 7, 2026).
[9] Klabunde, Richard E., “Cardiovascular Physiology Concepts,” November 3, 2023. 
https://cvphysiology.com/blood-pressure/bp006 (accessed Dec. 7, 2026).
[10] Wikipedia, “Heart.” https://en.wikipedia.org/wiki/Heart (accessed Dec. 7, 2026).
[11] N. Westerhof, J.-W. Lankhaar, and B. E. Westerhof, "The arterial Windkessel," Med. Biol. Eng. Comput., vol. 47, no. 2, pp. 131–141, Feb. 2009, doi: 10.1007/s11517-008-0359-2.
[12] "Advanced Heart Failure Treatments," Emory Healthcare. [Online]. Available: https://www.emoryhealthcare.org/centers-programs/advanced-heart-failure-therapy-center/treatments (accessed Dec. 7, 2026).
[13] "LVAD Controller Interface," University Hospitals Birmingham NHS Foundation Trust. [Online]. Available: https://www.uhb.nhs.uk/services/cardiac-surgery/heart-and-lung-transplant-unit/left-ventricular-assist-device-lvad/controller-interface/ (accessed Dec. 7, 2026).
[14] F. Wang, S. Wang, Z. Li, C. He, F. Xu, and T. Jing, “A non-invasive physiological control system of a rotary blood pump based on preload sensitivity: Use of Frank–Starling-like mechanism,” Micromachines, vol. 13, no. 11, Art. no. 1981, Nov. 2022, doi: 10.3390/mi13111981. 

