Kinematics 
o 
title 
author 
publisher 
isbnlO I asin 
print isbnl3 
ebook isbnl3 
language 
subject 
publication date 
lcc 
ddc 
subject 
The Kinematics of Robot Manipulators 
McCarthy, J. M. 
0262631059 
9780262631051 
9780585311258 
cover 
Page i 
The Kinematics of Robot Manipulators 
edited by 
J. M. McCarthy 
The MIT Press 
Cambridge, Massachusetts 
London, England 
page_i 
Page ii 
Reprinted from The International Journal of Robotics Research, Special Issue on Robotics Research, 
Volume 5, Number 2, Summer 1986, © 1986 Massachusetts Institute of Technology. "Design and 
Modeling of a Computer-Controlled Planar Manipulator" by Theodore W. Nye, David J. LeBlanc, and 
Raymond J. Cipra and "Coupling Effects of Kinematics and Flexibility in Manipulators" by G. 
Naganathan and A. H. Soni are reprinted from Volume 6, No. 1, Spring 1987, © 1987 Massachusetts 
Institute of Technology. 
New material © 1987 Massachusetts Institute of Technology 
All rights reserved. No part of this book may be reproduced in any form by any electronic or 
mechanical means (including photocopying, recording, or information storage and retrieval) without 
permission in writing from the publisher. 
This book was printed and bound in the United States of America 
Library of Congress Cataloging-in-Publication Data 
The Kinematics of robot manipulators. 
Includes bibliographies. 
1. Robotics. 2. Manipulators (Mechanism) 
3. Kinematics. I. McCarthy, J. M. 
TJ211.K54 1987 670.42'7 86-27369 
ISBN 0-262-63105-9 (pbk.) 
page_ii 
Page v 
Contents 
Introduction 1 
/. M. McCarthy 
Kinematic Analysis of Manipulators Using the Zero Reference Position Description 3 
K. C. Gupta 
Kinematics Simulation of Serial Manipulators 12 
B. Paul and J. Rosa 
Computationally Efficient Kinematics for Manipulators with Spherical Wrists 30 
Based on the Homogeneous Transformation Representation 
Richard P. Paul and Hong Zhang 
Dual Orthogonal Matrices in Manipulator Kinematics 43 
/. M. McCarthy 
Singularities, Configurations, and Displacement Functions for Manipulators 50 
F. L. Litvin, Zhang Yi, V. Parenti Castelli, and C. Innocenti 
A New Method for the Singularity Analysis of Simple Six-link Manipulators 64 
Z. C Lai and D. C H. Yang 
Robotic Bevel-gear Differential Train 73 
F. L. Litvin and Zhang Yi 
The Canonical Inverse Velocity and Acceleration Solutions of a Planar Two-Link 80 
Open Chain 
M. M. Stanisic [caron(s)]i[acute(c)] and G. R. Pennock 
Coupling Effects of Kinematics and Flexibility in Manipulators 89 
G. Naganathan and A. H. Soni 
Geometric Optimization of Serial Chain Manipulator Structures for Working 99 
Volume and Dexterity 
R. Vijaykumar, K. J. Waldron, and M. J. Tsai 
Optimization of the Workspace of a Three-Link Turning-Pair Connected Robot 112 
Arm 
Chih-Chung Daniel Lin and Ferdinand Freudenstein 
On the Nature of Robot Workspace 120 
K. C. Gupta 
page_v 
Page vi 
Mapping the Manipulator Workspace Using Interactive Computer Graphics 130 
A. Kumar and Mayank S. Patel 
Workspace and Mobility of a Closed-Loop Manipulator 139 
Atul Bajpai and Bernard Roth 
Synthesis of 7-R Spatial Motion Generators with Prescribed Crank Rotations and 151 
Elimination of Branching 
George N. Sandor, YongxianXu, and Tzu-Chen Weng 
A Stewart Platform-Based Manipulator: General Theory and Practical Construction 165 
E. F. Fichter 
Design and Modeling of a Computer-Controlled Planar Manipulator 191 
Theodore W. Nye, David J. Leblanc, and Raymond J. Cipra 
Type Selection of Robot and Gripper Kinematic Topology Using Expert Systems 202 
Arthur G. Erdman, Thomas Thompson, and Donald R. Riley 
List of Contributors 209 
page_vi 
J. M. McCarthy INTRODUCTION 
Robot manipulators are general purpose machines intended 
to be adaptable to many different tasks. The design of such 
machines requires knowledge of not only mechanical  
elements such as gears, bearings, and motors but of sensors 
such as shaft encoders, strain gages, and photo-diodes, as 
well as knowledge of control algorithm design, system  
architecture, and data structures. Unlike machines in which 
control for a specific purpose is built into the physical  
design, modern general purpose machines are assemblies of 
actuators and sensors controlled by a computer. It is cleai 
that even in these modern machines there is a relation  
between their physical dimensions and the tasks they can  
perform and that specific placement of the actuators and  
sensors simplifies the control problem. Thus the traditional 
concerns of machine designers appear in a new context. 
This is not all. Modern general purpose machines such as 
robot manipulators, and the yet-to-be human-like robot, are 
linkages that operate in three dimensions and therefore  
require an understanding of the geometry of rigid body  
motion in space. The collection of principles and techniques 
for the application of geometry to the design and analysis 
of mechanical systems is called kinematics. This book is a 
collection of research papers focusing on various aspects of 
the design of modern general purpose machines from the 
particular point of view of kinematics. 
Kinematics appears in science education as that part of 
physics concerned with the position, velocity, and  
acceleration of particles. In the context of machine design and 
analysis kinematics focuses on rigid assemblies of particles, 
rigid bodies, and considers the local and global properties 
of particle trajectories as generated by the constrained  
motion of the body. The relationship between a constraint  
imposed on a rigid body and the properties of the allowed 
trajectories is fundamental to the use of kinematics in  
machine design. Determination of the trajectory properties of 
particles in a body constrained in a given way is called  
kinematic analysis. The inverse problem to determine a  
constraint such that a body has a given set of trajectories is 
called kinematic synthesis. 
At the core of both the analysis of existing machines and 
the design of new ones is the solution of sets of nonlinear 
algebraic equations with parameters obtained from either 
the dimensions of the machine or the designed set of output 
positions. This means that, in general, there are several  
solutions to any given problem, and special cases and singular 
conditions abound. Furthermore, the designer is less often 
interested in a particular solution than in ranges of solutions 
and their relation to the prescribed features of the design. 
Thus the geometric description of these solutions sets is an 
integral part of kinematics in machine design. Deep  
relations linking the geometry of the mechanism to the  
geometry of the purpose of the design are required; the  
kinematics researcher tries to discover these relations. 
Classical results in both kinematic analysis and synthesis 
focus on mechanical constraints assembled so that the  
constrained motion of the output is prescribed by a single input; 
so that the machine has one degree of freedom. Modern 
research extends these results to multiple input systems, 
such as a manipulator where the coordinated motion of each 
axis provides any number of single degree-of-freedom  
output motions. 
The kinematic analysis of mechanisms applied to  
manipulators leads to the closure relations defining the joint  
angles of the manipulator in terms of the required end-effector 
motion. A study of the differential properties of these  
relations identifies the mobility of the manipulator in any  
configuration. Of particular interest are those configurations in 
which, for some reason, there is a reduction in the number 
of solutions in the usually multiple valued closure relations. 
These branch points in the mechanism analysis problem, 
called singular configurations in manipulator kinematics, 
define configurations with extra mobility and as such are a 
problem for the manipulator controller. 
Other issues, such as the mechanical advantage of a 
mechanism and the rotatability of links, are related to the 
notion of the dexterity of a manipulator in its workspace. 
Modern problems in the coordinated control of multiple  
manipulators, such as the fingers of a mechanical hand, reflect 
issues in the analysis and design of multiloop spatial  
mechanisms. The classical technique of kinematic synthesis of a 
mechanism via the definition of precision positions  
translates into the design of a manipulator based on prescribed 
properties of its workspace. 
The challenges to kinematics researchers presented by 
general purpose machines such as the manipulator are  
leading to new perspectives in the design and control of simpler 
machines with two, three, and more degrees of freedom. 
Researchers are rethinking the uses of gear trains, planar 
mechanisms, adjustable mechanisms, and  
computer-controlled actuators in the design of modern machines. Dy- 
1 
namic analysis of these machines and artificial intelligence 
techniques for organizing the design process are also the 
focus of study. Kinematics unites this effort to the extent 
that it is the mathematical representation of the rigid body 
motion that is the desired output of a machine. 
Eighteen papers are presented in this special issue taken 
from ongoing research. This collection is only a small part 
of present kinematics research activity and is not meant to 
be a comprehensive survey of the field. However the range 
of topics and goals of these papers does provide an insight 
into the basic features of modern kinematics. 
This issue is organized so that analysis comes before  
synthesis. The first nine papers present techniques for  
determining the properties of a given manipulator. The  
remaining papers consider the use of these properties for the design 
of specific classes of manipulators. 
The first four papers (Gupta, B. Paul and Rosa, R. P. 
Paul and Zhang, McCarthy) consider the problem of the 
displacement analysis of a manipulator for the purpose of 
control and simulation and present a range of techniques for 
that purpose. The reader will be interested by the  
similarities among these papers as well as by their differences. 
The next three papers (Litvin et al., Lai and Yang, and 
Litvin and Yi) focus on the problem of identifying  
singularities in these displacement relations. These singular  
configurations are problematical in the design of control  
algorithms. 
Stanisic and Pennock present the analysis of a simple  
manipulator using the formalism of instantaneous invariants, 
which is an important tool in the kinematics of mechanisms. 
Naganathan and Soni examine the kinematic effect of  
relaxing the assumption of rigidity of a robot manipulator. 
In the second half of this issue there are five papers on 
the workspace of manipulators (Vijaykumar, Waldron, and 
Tsai; Lin and Freudenstein; Gupta; Kumar and Patel; and 
Bajpai and Roth). These papers are not simply extensions 
of the analysis problem, that of determining the  
performance of a given manipulator. The goal of their study of 
manipulator workspace is to determine basic geometric 
principles and techniques in order to guide the manipulator 
design process. 
Sandor, Xu, and Weng present the design methodology 
for the closed-loop version of the general six-degree-of- 
freedom serial manipulator. This example of kinematic  
synthesis demonstrates both the relative simplicity of present 
manipulator designs and the challenge involved in exploring 
new designs. Fichter discusses in detail a parallel  
manipulator that is a departure from the usual open-loop sequence 
of linked bodies and is reminiscent of multiloop  
mechanisms. Nye, LeBlanc, and Cipra describe the design of a 
high-speed three-link planar manipulator. Finally, Erdman, 
Thompson, and Riley present the use of graph theory and 
list processing in the design of robot grippers. 
I am grateful to all of the authors for their assistance in 
preparing this volume. I hope it provides readers with an 
appreciation of the rich array of challenges, techniques, and 
results associated with the study of the kinematics of robot 
manipulators. 
2 Introduction 
.. c. Gupta Kinematic Analysis of 
Manipulators Using 
the Zero Reference 
Position Description 
Abstract 
This paper presents a new method of kinematic analysis of 
manipulators, called the zero reference position method. In 
this method, the description of the manipulator is in terms of 
the axes directions and locations in the zero reference  
position. This position is a conveniently chosen position in which 
all joint variable values are defined to be zero. This type of 
manipulator description is easy to learn and is not prone to 
errors of interpretation. The governing kinematic equations of 
the manipulator are derived from the principle of similarity. 
In this paper, it is shown that this method leads to a modular 
approach to the closed-form solutions of manipulators with 
ordinary or geared three-roll wrists. Complete solutions for 
six types of contemporary industrial robots are included. 
1. Introduction 
A common description of manipulators is in terms of 
the Denavit-Hartenberg parameters (Denavit and 
Hartenberg 1955; Beggs 1966, p. 121; Bottema and 
Roth 1979, p. 532). By using these parameters, the 
manipulator can be analyzed by using the 4 X 4  
coordinate transformation matrices. Several authors have 
presented closed-form robot solutions along these lines 
(Pieper and Roth 1969; Paul 1981; Lee 1982; Litvin 
and Parenti Castelli 1984). Techniques based upon 
special polygon closures (Duffy 1980) and 3X3 dual 
matrices (Pennock and Yang 1984) have also been 
applied. In this paper we focus upon a recently  
developed method (Gupta 1981) called the zero reference 
The financial support of this work by the U.S. Army Research 
Office under contract number 20125 EG/DAAG29-83-K0144 is 
gratefully acknowledged. 
position method. It is based upon the zero reference 
position description of the axes directions and  
locations, 4X4 screw displacement matrices, and the 
displacement similarity principle. We show that the 
manipulator configurations with an equivalent  
spherical wrist center can be analyzed in a modular way by 
using this method. After presenting the details of the 
solution for an ordinary three-roll wrist and a geared 
three-roll wrist, we demonstrate how these wrist  
solutions can be incorporated into the closed-form  
solutions of six common types of industrial manipulators. 
2. Zero Reference Position Method 
2.1. Manipulator Description 
The zero reference position description of a  
manipulator is a simple one in terms of various axes directions 
and locations. The name zero reference position is 
used because all joint variables are defined to have zero 
values at this position. It is a conveniently chosen 
position, but the choice is otherwise arbitrary; it may 
or may not be physically realizable due to hardware 
considerations. The direction of the /th joint axis in the 
zero position is designated by the unit vector u^ and 
its location by the position vector O^ of any point on 
the joint axis (Fig. 1). In this figure, a typical revolute 
joint axis / with the associated joint variable 0, and a 
prismatic joint axis j with the associated joint variable 
Sj are shown. The actual values of variables in Fig. 1 
are 6n = 0, sj0 = 0. The end-effector position in the 
zero position is defined by the position vector P0, the 
unit axial vector u^, and the unit transverse vector u^. 
The zero reference position descriptions of several 
common types of manipulators shown in Figs. 2 and 3 
are given in Tables 1 and 2, respectively. All of these 
manipulators have a three-roll wrist, as shown in 
Fig. 4. It should be noted that for the manipulators 
Gupta 3 
Fig. 1. Zero reference  
positions of revolute joint axis i, 
prismatic joint axis], and 
the end effector. 
Fig. 2. A. Cartesian and 
three-roll wrist manipulator. 
B. Cylindrical and three-roll 
wrist manipulator. C  
Spherical and three-roll wrist 
manipulator. 
Fig. 3. A. Stanford Arm. 
B. SM 229 manipulator. 
C PUMA. 
(«- a —>|<— b —de- h -J 
SM229 
AT8' 
"b 
1^ 
»4 Hc *6 
-fr 
"7777 
*. X 
CARTESIAN-3 ROLL 
I 
S9* 
H, 
s3 
*—*¦ - 
<?4 Hc o6 U£ 
CYLINDRICAL-3 ROLL 
I 
SPHERICAL-3 ROLL 
Fig. 
shown in Figs. 2A, 2B, and 2C, the wrist center H in 
the zero reference position has been taken at the origin 
(0, 0, 0) in Table 1. The positions shown can be  
considered calibration positions* because the physical 
placement of the wrist center at the point H0 is usually 
* Physically realizable positions that are used to calibrate joint data. 
r ^ ^-^x 
PUMA 
Fig. 3 
not possible in these arrangements. Thus, for example, 
the calibration position indicated in Fig. 2C is as  
follows: elc = o, elc = o, s3c # o, o* = o, e5c = o, e6c = o, 
Hc = (s,c, 0, 0), Pc = (s3c + h, 0, 0), UflC = (1, 0, 0), 
utc = (0, 0, 1). The subscript c distinguishes the  
calibration position from the 0 subscripted zero position. 
For the manipulator in Fig. 3A, the wrist center H in 
the zero position has been taken at H0 = (0, a, 0) in 
Table 2, but shown at the calibration position Hc = 
(¦s3c, a, 0), s3c # 0 in Fig. 3A. 
In order to specify the location of an axis, any point 
on the axis can be specified. For example, in Fig. 3C, 
the zero position locations of axes 4 and 6 are given 
by Q40 = Q<so = (0, a, 0). The distance h in Tables 1 
and 2 is the distance between the wrist center H and 
the end-effector center point P (Fig. 4). 
Three useful positions of the end effector are shown 
in Fig. 5. In the base coincident position, the end- 
effector axial direction coincides with the base Z axis 
and the transverse direction coincides with the base 
Y axis. The zero reference position of the end effector 
has been defined previously. Also shown is the current 
position of the end effector. The 4X4 displacement 
Kinematic Analysis of Manipulators 
Fig. 4. Zero reference  
position of a three-roll wrist 
including the wrist center H0 
and the hand center point P0. 
Z ' 
< 
f 
u40 
9A h 
4 
Table 1. Zero Refere 
Manipulators in Fig. 
Axis No. / / 
Fig. & Type 
1,P 
2, P 
3, P 
2A 4, R 
5, R 
6, R 
1, R 
2, P 
3, P 
2B 4, R 
5, R 
6, R 
1, R 
2, R 
3, P 
2C 4, R 
5, R 
6, R 
* u50 
u60 
o e6 
lc h - 
nee Positi 
2 
uis Dir. 
1,0,0 
0, 1,0 
0,0, 1 
1,0,0 
0,0, 1 
1,0,0 
0,0, 1 
0,0, 1 
1,0,0 
1,0,0 
0,0, 1 
1,0,0 
0,0, 1 
0, 1,0 
1,0,0 
1,0,0 
0,0, 1 
1,0,0 
AUtO 
L-*uao 
po 
H 
//// > X 
on Descriptions of 
Axis Loc. 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
0,0,0 
Hand Data 
Po:(A,0,0) 
!U>:0.0,0) 
u,o:(0,0,l) 
Po:(M,0) 
u^ 1,0,0) 
u,o:(0,0, 1) 
Po:(/r,0,0) 
Ua0:(l,0,0) 
urt:(0,0, 1) 
Table 2. Zero 
Manipulators 
Fig. 
3A 
3R 
3C 
Axis No. i 
& Type 
1,R 
2, R 
3, P 
4, R 
5, R 
6, R 
1,R 
2, R 
3, R 
4, R 
5, R 
6, R 
1, R 
2, R 
3, R 
4, R 
5, R 
6, R 
Reference 
in Fig. 3 
Axis Dir. 
0,0, 1 
0, 1,0 
1,0,0 
1,0,0 
0,0, 1 
1,0,0 
0,0, 1 
1,0,0 
0, 1,0 
1,0,0 
0,0, 1 
1,0,0 
0,0, 1 
0, 1,0 
0, 1,0 
1,0,0 
0,0, 1 
1,0,0 
Likewise, the matrix AH 
Position Descriptions of 
Axis Loc. 
0,0,0 
0,0,0 
0, a, 0 
0, a, 0 
0, a, 0 
0, a, 0 
0,0,0 
0,0,0 
0, a, 0 
0,0,0 
a + b, 0, 0 
0,0,0 
0,0,0 
0,0,0 
£,0,0 
0,a,0 
b + c, a, 0 
0, a,0 
Hand Data 
Po:(h,a,0) 
u*,:* 1,0,0) 
u,o:(0,0, 1) 
P0:(a + b + h, 0, 0) 
iWd^O) 
Urt):(0, 0, 1) 
P0:(b + c + h, a, 0) 
iW.0,0,0) 
u,o:(0,0, 1) 
represents the displacement 
of the end effector from the base coincident position to 
the current position. 
A„=h 
L 
Xua u, 
0 0 
ufl OP] 
0 1 J 
~ ^-I^base- (2) 
The matrix DH represents the displacement of the end 
effector from the zero reference position to the current 
position. 
matrix,* which displaces the end effector from the 
base coincident position to the zero reference position, 
is given by AHO (displacement of an end-effector point 
r:(X, Y,Z, 1)' is also noted). 
_ru/0Xua0 u,o Urf OP( 
Aho 0 0 0 1 
D// — AffAffQ, Xcur — D^Tq . 
(3) 
2.2. Kinematic Equations 
. "1 
0 , r0 = AH(^base. (1) The 3X3 rotation matrix R(0, u), which rotates a 
J body by an angle 6 about an axis u, is given as foil 
* Subscript H refers to the hand or end-effector body. It is not to be 
confused with the wrist center. 
follows 
(Bottema and Roth 1979, p. 530): 
R(0, u) = I + U sin 6 + U2( 1 - cos 0), (4) 
Gupta 5 
Fig. 5. Base coincident, zero 
reference, and current  
positions of the end effector. 
CURRENT' 
////> y 
'BASE COINCIDENT 
'ao 
u 
'to 
ZERO REF' 
where I is the 3 X 3 identity matrix, u is the unit vector 
along the axis of rotation, and U is the 3 X 3 skew- 
symmetric matrix corresponding to the unit vector u. 
U = 
0 -uz 
— w. 
Uy 
0 ~ux 
ur 0 
(5) 
The 4X4 displacement matrix D(0, s, u, Q) displaces 
a body by an angular amount 0 and a linear amount s 
with respect to the axis defined by the direction u and 
location Q. 
D(0, s, u, Q) 
-[: :i 
(6) 
where the 3 X 3 rotation matrix R is defined in Eq. (4) 
and the 3 X 1 vector d representing the displacement 
of a body point coincident with the base origin is  
defined as follows: 
d = su - (R - I)Q. 
(7) 
An important concept in combining the joint  
displacements in a serially linked system is that of  
displacement similarity. Let the joint axes in such a  
system be labelled in the ascending order with the fixed 
base axis being number 1. Consider that all axes other 
than axes / and j (i <j) have been locked, and the 
system is in its zero position. Suppose that the  
parameters (6j, Sj) of the joint axis j are changed first, and 
this is followed by a change in the parameters (0,-, s,) 
of the joint axis /. The resulting end effector  
displacement is as follows (remember that the first  
displacement matrix is written last): 
DH = D(0,-, s„ U/0, QJ • D(0„ Sj, Ujo, Cfo). (8) 
Now we will reverse the order in which the joint 
changes are made. The first change in the parameters 
of joint / displaces theyth joint axis to u7 and Q7, and 
this must be taken into account during the second 
change at joint/ The displacement of the end effector 
in this situation is D'H. 
D^ = D(0j, Sj, u7, Q7) • D(0„ s„ Un, Q^). (9) 
According to the principle of displacement  
similarity, the displacement matrix for (07, Sj) displacement 
with respect to the displaced axis j is obtained from 
that with respect to the zero reference position of the 
axis j as follows (Bottema and Roth 1979, p. 15): 
D(07, Sj, u7, Q7) = D(0„ j„u,o, Q*>) • D(07, *,, u^,, Cfo) 
•Ur\eltslfu0tQn). (10) 
When this result is substituted in Eq. (9), it follows 
that DH = D'H. Thus, the same end-effector position is 
reached regardless of the sequence in which the joint 
parameter changes in joints / and j are made. This 
conclusion can then be extended to the general case of 
an «-jointed serial manipulator. Because the same 
end-effector position is reached from the zero reference 
position irrespective of the sequence in which the joint 
parameters are changed, it is most convenient to  
compute the end-efFector displacement matrix Dwas follows: 
Dtf=D(01,.Sl,ll|O,Qlo) • D(^2»*2»«20»Q2o) 
• • • D(0„)5„,unO,QM)). (11) 
Likewise, the rotation matrix RH can be computed as 
follows: 
R„= R(0,, uI0) • R(02, u20) • • • R(0„, u„o). (12) 
6 Kinematic Analysis of Manipulators 
It should be noted that the only variables on the right- 
hand side of Eq. (11) are the joint parameters (0,-, st). 
For revolute joints, 0 ¥= 0, s = 0; for prismatic joints, 
0 = 0, s # 0. The joint axes directions and locations in 
Eq. (11) are always their zero position values. This 
equation is the governing kinematic equation for a 
general manipulator. It uses the zero reference position 
data that is specified by using only the base coordinate 
system. The usual link coordinate systems and link-to- 
link coordinate transformations are not used. This 
becomes the main advantage of the zero reference  
position method. 
2.3. Three-Roll Wrist Solution 
An important wrist construction is one in which the 
last three joint axes cointersect at a common point H. 
This point is called the wrist center. Kinematically, 
this type of three-jointed construction is equivalent to 
a spherical joint at the wrist center (Pieper and Roth 
1969; Duffy 1980, p. 127). Let these axes be n - 2, 
n — 1, and n. If the angles between the axes (n — 2, 
n — 1) and axes (n — 1, n) are 90 degrees, then all 
orientations of axis n with respect to axis n — 2 are 
possible; otherwise, the orientations of the axis n (with 
respect to axis n — 2) are restricted to a conical  
annular zone (Gupta and Roth 1981; Paul and Stevenson 
1983). In kinematic analysis, the presence of a three- 
roll wrist leads to a decoupling in the solution such 
that joint variable values for joints 1, 2,—,(« — 3) can 
be determined first, and the wrist joint variables can 
be determined later (Pieper and Roth 1969). In  
workspace theory, the presence of a three-roll wrist leads to 
a simple determination of the dexterous workspace 
(Gupta and Roth 1981). In view of these properties of 
a three-roll wrist, it is not surprising that it is the most 
common wrist arrangement in contemporary  
commercial robots. 
The three-roll wrist solution can be incorporated 
into the total robot solution in a modular way by using 
the zero reference position method. In order to  
emphasize this point, we will analyze the three-roll wrist 
as a separate entity and then "add on" this solution to 
the rest of the manipulator solution (Section 2.5). 
Consider the zero reference position of the three-roll 
wrist shown in Fig. 4. In this position, the unit vectors 
along the axes are u^ = (1, 0, 0), u50 = (0, 0, 1), u^ = 
(1,0, 0), and the wrist center is at Hq. The  
end-effector axial unit vector is u^ = (1, 0, 0), the transverse 
vector is u^ = (0, 0, 1), and the center point is P0. The 
distance h = HqP0 — HP represents the hand size. In 
Fig. 4, 04 = 05 = 06 = 0 by definition. 
Let the current position of the end effector be P, ua, 
and u,. Then the current position of the wrist center 
can be obtained. 
H = P-/mfl (13) 
An investigation of the relationship between the  
current position of the wrist center H = (Hx, Hy, Hz) and 
its zero position Hq = (H0x, H0y, H0z) leads to the 
determination of the parameters of joints 1, 2, and 3, 
and this will be done later for specific manipulators 
(Section 2.5). For now it will be assumed that these 
parameters are available. 
Considering the current and the zero reference  
positions of the axial and transverse hand vectors, 
ufl = R1R2R3R4R5ua0, (14) 
u, = R,R2R3R4R5R6u/0, (15) 
where R, = R(0,, u^). Define 
vfl = fR,R2R3)^, v, = (R,R2R3)rur (16) 
Then Eqs. (14) and (16) lead to the following  
expressions: 
Vox = cB5, vay = c64s65, v^ = ^04^05. (17) 
The two sets of 04 and 05 are obtained as follows: 
vaQ = ±(vay2 + vjy\ 
^ = 2arctan(lfk) = 2arctan(TTt)' (18) 
04 = 2 arctan I , f \ ) = 2 arctan (—^—). 
\\+cdJ \vay+vaQJ 
Gupta 7 
Fig. 6. Zero reference  
position of a geared three-roll 
wrist. 
0 uaO 
Table 3. Tabulation Analysis of the Geared Three-Roll 
Wrist 
sum 
o* 
X 
0 
0 
X 
05 
0 
y 
0 
y 
06 
0 
0 
z 
z 
x- 
0. 
x 
-y/t 
— z 
-y/t-z 
02 
X 
+y/t 
— z 
x + y/t- z 
03 
0 
0 
X 
2.4. Geared Three-Roll Wrist Solution 
To determine 06, consider Eqs. (15) and (16). 
vu = s65s96, 
vty = — c94c95s96 — s6Ac96, 
vtz = -s94c95s96 + c94c96. 
Rearranging Eq. (19), 
s65s6e = vu, s95c96 = vtzvay - vtyva 
(19) 
(20) 
Finally, 
= 2 arctan 
= 2 arctan ( ¦ ^ ). (21) 
\vaQ + vtzvay-vtyvaz/ 
The use of the [2 arctan (x)] function is desirable  
because it leads to a unique angle value in the range 
(— n, n). This property of the [2 arctan (x)] function 
has been exploited for robot analysis by Duffy (1980, 
p. 8) and Gupta (1981). A programming alternative is 
to use the Fortran ATAN2 function (Paul 1981, p. 67; 
Lee 1982). 
Equations (18) and (21) represent two sets of wrist 
solutions. In view of Eqs. (17) and (20), these two sets 
of solution are 
(04, 05, 06) and (n + 04, -05, n + 06). (22) 
An interpretation of these as Euler angle sets is given 
in Gupta (1985). 
The three-roll wrist arrangement with joint mounted 
motors has one disadvantage in that it is bulky. A 
novel design that is both compact and sturdy and uses 
remote actuation is the geared three-roll wrist (Fig. 6). 
It represents an interesting modification of the  
mechanical differential. The geared three-roll wrist has 
been investigated by Freudenstein, Longman, and 
Chen (1984) and Gupta (1985). In this section we 
show how to incorporate the geared three-roll wrist in 
a modular way into the robot solution by using the 
zero reference position method. 
The geared three-roll wrist is shown in Fig. 6 in its 
zero reference position (i.e., 0, = 02 = 03 = 0, 04 = 
05 = 06 = 0). The specification of the wrist axes (uw, 
u50, ii^) and the end effector (P0, u^, u^) are the same 
as those of the three-roll wrist considered in Section 
2.3 and shown in Fig. 4. The actuation variables are 
0i , 02 > 03- These are the rotations of three coaxial 
torque tubes. The motors can be mounted at a remote 
location (i.e., away from the wrist axes) within the 
preceding link. The wrist axes variables are 04, 05, and 
06. There is a one-to-one correspondence between the 
actuation variables 0,, 02, and 03 and the wrist axes 
variables 04, 05, and 06. Table 3 can be developed by 
using the principle of superposition. Let / = tan a, 
where lot is the pitch cone angle of the gears on the 
actuation shafts 1 and 2. The first row in Table 3  
represents the case where the wrist joint axis u^ is free 
but joint axes u50 and u^ are locked. The second row 
represents the case where the wrist axis u50 is free but 
axes vl^ and u^ are locked. The third row represents 
the case where the wrist axis u^ is free and the axes u^ 
and u50 are locked. The fourth row is the sum of the 
three rows, and it yields the following relationship 
8 Kinematic Analysis of Manipulators 
between 04, 05, and 06 and 0,, 02, and 03: 
This leads to the system of equations (27). 
0, 
02 
I_03J l_i 
i -\/t -l 
i \/t -l 
o 
o 
04 
L u6 J 
(23) 
By using Eqs. (18) and (21), the actuation variables are 
obtained as in Eq. (24). 
cf), = 2 arctan (—^—) - (2/t) arctan ( , VaQ ) 
- 2 arctan ( ¦ — J, 
\vaQ+vuvay-vtyvaz/ 
02 = 2 arctan (—^—) + (2/t) arctan ( , ^ ) 
- 2 arctan ( ¦ ^ ], (24) 
03 = 2 arctan (—^—). 
Due to the definition of vaQ (Eq. 18), two sets of  
actuation variables are obtained from Eq. (24). In view of 
Eqs. (22) and (23), these are 
(0i, 4>i, 03) and (02, 0,, n + 03). 
2.5. Manipulator Solutions 
(25) 
For a typical illustration of the zero reference position 
method, consider the manipulator shown in Fig. 3B. 
From the current position of the end effector, the 
current position of the wrist center H = (Hx, Hy, Hz) 
can be determined from Eq. (13). The zero reference 
position of the wrist center from Table 2 is Ho = 
(a + b, 0, 0). These two positions of the wrist center 
are related as follows: 
j^J = 1X0,, 0, u,o, Q,0) * D(02, 0, u20, Q20) 
""a + b 
0(6*3,0,1130,030) 
• (26) 
Hx = {a + 6c03)c0, - 6s0,s02s03, 
Hy = {a + 6c03)s0, + 6c0,s02s03, (27) 
7/z = -6c02s03. 
Eliminating 6X and 02 by squaring and adding the 
three equations in (27), we can solve for 03. 
0, = arc cos 
\ 2ab r 
also — 0i 
(28) 
Equation (28) leads to two values: 03 and — 03.  
Rearranging Eq. (27), we get 
//Jtc0, + //>$01 = tf + 6c03, 
-HxsOx + HyC6x = 6s02s03, 
//z = -6c02s03. 
(29) 
The first equation of the system (29) gives the solution 
for 0,. 
where 
*,- 2 arctan (g^a++"gJ. (30) 
HQ = ± [H2X + H2y-(a + 6c03)2]1/2. 
The second and third equations of the system (29) 
yield 02. 
0, = 2 arctan 
\ 1 + c02/ 
The wrist solution is given by Eqs. (18) and (21) for a 
three-roll wrist, or by Eq. (24) for a geared three-roll 
wrist. The vectors va and v, are defined as follows, 
where the subscript n is used to denote a or t: 
vnx ** UfJcO^cO^ — S0,S02S03) + W„y(s0,C03 + C0iS02S03) 
- wnz(c02s03), 
»ny = - "«(S0lC02) + W„y(C0,C02) + W„z(S02), (32) 
vnz = WWf(C0,S03 + S0,S02C03) + Wny(s0,S03 - C0,S02C03) 
+ wnz(c02c03). 
Gupta 9 
In view of Eqs. (28), (30), and (18), there are eight 
solution sets. Some of these solution sets become non- 
distinct when 03 = 0 (Eq. 28) or 05 = 0 (Eq. 18) or the 
wrist center H lies on the surface of a right circular 
torus of toroidal radius a and cross-sectional radius b 
(Eq. 30). This completes the solution for the  
manipulator shown in Fig. 3B. 
The analysis of other manipulators shown in Figs. 2 
and 3 and listed in Tables 1 and 2 can be developed 
along similar lines. These details are omitted, but  
following is a summary of the results: 
Cartesian and Three-Roll (Fig. 2A) 
Eq.(13) 
sx = Hx, s2 = Hy, Sj, = Hz 
v»x = "«x, vHy = uny, vm = unz, n = aort 
Eqs. (18) and (21) or Eq. (24) 
(33) 
Eqs. (18) and (21) or Eq. (24) 
Spherical and Three-Roll (Fig. 2Q 
Set a = 0 in the next case (Stanford Arm). 
Stanford Arm (Fig. 3A) 
Eq.(13) 
HQ = ±(H2x + Hy-a2y2 
02 = arctan (— HJHQ); also n + 02 
s, = -Hz/sd2 
n „ / -aHx + HJiQ \ 
0, = 2 arctan , r * j 
W + H^+aHy + HJlQ/ (35) 
n — a or t 
Vnx = M«xC0,C02 + UnyS0xc62 ~ Unzs62 
vny = -unxsOl + unycei 
Vm = unzcBxs62 + unys6xs62 + un2c62 
Eqs. (18) and (21) or Eq. (24) 
PUMA (Fig. 3Q 
Eq.(13) 
HQ = ±(H2x + Hy-a2)1'2 
fli=2arctan((M) 
*H\ + HI + H\ - a1 - b1 - c2 
03 = arccos 
02 = 2 arctan 
n = a or / 
also — 6? 
[Hl + Hj 
2bc /' 
-(b + cc63)Hz-cse3HQ "I 
+ H\ - a1 + (b + ccBJHq - cs03#z J 
^ = "**c0, cos (82 + 03) + unys6x cos (62 + 03) - unz sin (62 + 03) 
vny = - unxs6x + unyc6x 
vnz = UnxCBi sin (02 + 03) + unysdx sin (02 + 03) + unz cos (02 + 03) 
Eqs. (18) and (21) or Eq. (24) 
(36) 
Cylindrical and Three-Roll (Fig. 2B) 
Eq.(13) 
0, = arctan (HyJHx); also n + 0, 
s2 = Hz,S} = HJc6x 
n = a or t 
Vnx = "nxC0i + "^0,, Vny = - ^0, + UnyC0x, i;„ = W; 
3. Conclusion 
The zero reference position method has been shown to 
be effective for modular closed-form solutions of ma- 
,_.. nipulator configurations with three-roll wrists (ordi- 
^ ' nary or geared). The simplicity of the zero reference 
position description of the manipulator and its subse- 
10 Kinematic Analysis of Manipulators 
quent straightforward analysis are the main  
advantages of this method. 
The advantages of the zero reference position 
method in numerical inverse kinematics have been 
discussed in Gupta and Kazerounian (1985). Its  
applications to manipulator dynamics have been presented 
in Kazerounian and Gupta (1985). 
References 
Beggs, J. S. 1966. Advanced mechanisms. New York: Mac- 
millan. 
Bottema, O., and Roth, B. 1979. Theoretical kinematics. 
Amsterdam: North Holland. 
Denavit, J., and Hartenberg, R. S. 1955. A kinematic  
notation for lower pair mechanisms based on matrices. ASME 
J. Applied Mechanics 77:215 - 221. 
Duffy, J. 1980. Analysis of mechanisms and robot  
manipulators. New York: Wiley-Interscience. 
Freudenstein, F., Longman, R. W., and Chen, C. K. 1984. 
Kinematic analysis of robotic bevel gear trains. ASME J. 
Mechanisms, Transmissions, and Automation in Design 
106:371-376. 
Gupta, K. C. 1981 (Kansas City). A note on position analysis 
of manipulators. Proc. 7th Applied Mechanisms Conf, pp. 
3.1-3.3. Also see: 1984. Mechanism and Machine Theory 
19:5-8. 
Gupta, K. C. 1985. Kinematic analysis of robotic bevel gear 
trains—discussion. ASME J. Mechanisms,  
Transmissions, and Automation in Design 107:142- 143. 
Gupta, K. C, and Roth, B. 1981. Design considerations for 
manipulator workspace. ASME Paper 81-DET-79. Also 
see: 1982. ASME J. Mechanical Design 104:704-711. 
Gupta, K. C, and Kazerounian, K. 1985 (St. Louis, Mo.). 
Improved numerical solutions of inverse kinematics of 
robots. Proc. 1985 IEEE Int. Conf. Robotics and  
Automation, pp. 743-748. 
Kazerounian, K., and Gupta, K. C. 1985 (Kansas City). 
Manipulator dynamics using the extended zero position 
description. Proc. 9th Applied Mechanisms Conf. 2:6.1 - 
6.11. 
Lee, C. S. G. 1982. Robot arm kinematics, dynamics and 
control. Computer 15:62-80. 
Litvin, F. L., and Parenti Castelli, V. 1984 (Atlanta). Robot's 
manipulator: stimulation and identification of the  
configurations, execution of prescribed trajectories. Proc. IEEE 
Int. Conf. Robotics, pp. 34-44. 
Paul, R. P. 1981. Robot manipulators. Cambridge; MIT Press. 
Paul, R. P., and Stevenson, C. N. 1983. Kinematics of robot 
wrists. Int. J. Robotics Res. 2:31-38. 
Pennock, G. R., and Yang, A. T. 1984. Application of dual- 
number matrices to the inverse kinematics problem of 
robot manipulators. ASME Paper 84-DET-33. Also see: 
1985. ASME J. Mechanisms, Transmissions, and  
Automation in Design 107:201 -08. 
Pieper, D. L., and Roth, B. 1969 (Warsaw). The kinematics 
of manipulators under computer control. Proc. 2nd 
IFToMM Int. Congress on Theory of Machines and  
Mechanisms 2:159- 168. 
Gupta 11 
B. Paul 
J. Rosa 
Kinematics Simulation 
of Serial Manipulators 
Abstract 
This paper presents a systematic development for finding 
position, velocity, and acceleration of one or more points of 
interest on one or more links of a serial manipulator. The 
system of equations given is well suited for direct kinematics 
and effectively supplies the influence coefficients or velocity 
Jacobians needed for a subsequent dynamics or kinetostatics 
simulation. An alternative to the Denavit-Hartenberg  
matrices is suggested, and a direct vector statics solution for  
actuator forces and torques is provided. It is shown that all  
velocities and accelerations (linear and angular) are simply 
expressed in terms of certain so-called star matrices. By 
exploiting the skew symmetry of these matrices as well as 
sparseness properties wherever possible, it is shown that the 
arithmetic operation counts can be reduced significantly in 
the calculations. The ideas presented here have been  
implemented in a computer program that was used to partially 
verify the practicality and efficiency of the techniques  
developed. 
1. Introduction 
Several approaches to the problem of kinematics  
analysis for manipulators have been described in the  
literature: e.g., Duffy (1980); R. P. Paul (1981); Thomas 
and Tesar (1982); Coiffet (1983); R. P. Paul, Renaud, 
and Stevenson (1984); Desa and Roth (1985); Lipkin 
and Duffy (1985). These descriptions testify to the 
wide variety of formulations that are possible (e.g., 
based on vectors, homogeneous coordinates, screw 
calculus, tensor analysis, and combinations of these). 
Furthermore, it is known that the efficiency of any 
such method is very sensitive to details of the  
analytical formulation and to the specific numerical  
implementation thereof. Also, the efficiency of any method 
must be weighed against the goals of the user. For 
example, we may classify goals and methods roughly 
by how they answer the following questions: 
A. Is the kinematic state (position velocity,  
acceleration) to be found for the end link only? 
B. Is the kinematic state to be found for all links? 
C. Is only the manipulator Jacobian required? 
D. Are the Jacobians for all links required? 
E. Are there multiple points of interest on several 
links? 
Different goals require different answers, as  
suggested in the following formulation of a few typical 
goals (Y indicates "yes"; N indicates "no"; M indicates 
"maybe", depending on the algorithms used): 
GOALS 
1. Direct kinematic  
analysis of all links 
2. Actuator forces for 
multiple link static 
loading 
3. Direct dynamics 
4. Inverse dynamics 
(kinetostatics) 
5. Inverse kinematics 
ANSWERS TO 
QUESTIONS 
A B C D E 
N Y N N Y 
N M N M Y 
N Y N Y M 
N Y N N Y 
Y N Y N N 
In this paper, we describe a method that is extremely 
well suited to goals 1 -4 and is reasonably efficient for 
goal 5. 
In short, we believe that the technique described 
below will be among the most efficient methods for 
problems where there are one or more points of  
interest on every link and where the determination of the 
manipulator Jacobian only is not a primary goal. Even 
for this secondary goal, we believe that our method 
compares favorably with the best of those described in 
a recent evaluation of six methods for computing the 
manipulator Jacobian (Orin and Schrader 1984). 
12 
Kinematics Simulation of Serial Manipulators 
We will restrict our attention to serial link or serial 
manipulators in which there is one grounded joint 
connecting the first link to the system base and a chain 
of binary links in series, with either a revolute or  
prismatic joint at each end. Although the method can 
hardly be described as totally new, since it utilizes 
many well-known concepts, the details of the  
development are believed to contain several worthwhile and 
possibly new ideas. These include: 
1. Provision for multiple points of interest on any 
link of the system; 
2. A thorough exploitation of skew symmetry in 
certain key matrices; 
3. A systematic presentation of all equations 
required for position, velocity, and acceleration 
determination, as well as angular velocity and 
angular acceleration for each link; 
4. Efficient computation of influence coefficient 
matrices (link Jacobians) needed for dynamics 
analysis; 
5. A direct vector calculation of actuator forces 
needed for static loadings of the links; 
6. A complete operation-count for various phases 
of the computation; 
7. Implementation in a computer program; 
8. Description of an alternative to Denavit-Har- 
tenberg matrices. 
We feel that the analysis is presented in a  
straightforward, well-organized manner that does not require 
a strong background in any recondite subject (beyond 
elementary matrix operations) and that does not tax 
the reader's ability to visualize complicated spatial 
geometry. 
Although we have restricted our attention to  
questions of kinematics, except for a brief (essentially  
geometric) analysis of actuator forces and torques under 
static loading, we have kept in mind the application of 
our results to problems of dynamics (including inverse 
kinetics and general statics). For reasons of space, we 
have not pursued the question of dynamics farther, 
but the interested reader will see a clear path from the 
results of this paper to a full dynamics analysis via the 
d'Alembert-Lagrange virtual work approach as  
described in B. Paul (1984) and Schaffa (1984). 
Although we have tried to use those notational  
conventions that appear to be approaching a state of  
standardization in the field of robotics since the  
publication of R. P. Paul (1981), we have deviated from them 
in the following ways: 
1. Boldfaced lowercase letters represent geometric 
three-vectors, and the corresponding uppercase 
letters represent the associated extended  
vectors; e.g., X = [x' 1]'. 
2. We indicate the frame of reference in which a 
column vector is to be resolved by a right  
superscript as opposed to the left superscript that 
is now frequently used (Kane 1968; R. P. Paul 
1981); i.e., xw is a column vector whose  
elements are resolved in coordinate frame m. 
When m = 0, the resolution is in a global  
reference frame, also called the base frame. 
3. Matrices will generally be represented by  
boldfaced uppercase letters: e.g., R{; and the  
meaning of associated subscripts or superscripts will 
always be explained in context. We shall  
indicate the elements of a matrix in the form (R£)23 
or R£)23, which here denotes row 2, column 3. 
All other notational devices and symbols will be 
defined when first introduced. 
2. Position Transformations 
For a kinematic analysis of manipulators, it is essential 
to utilize a convenient method of expressing the  
coordinates of any point in the system with respect to  
coordinate frames fixed in any link of the system. That 
is, if xw and xm+1 are the position vectors of a point, 
referred to coordinate frames embedded in links m 
and m + 1 respectively, the relationship between the 
two vectors is given by the rigid body transformation 
xw = R! 
,m+\ 
+ P 
w-t-1 
(1) 
where R£+i is an orthogonal matrix (the rotation  
matrix) determined by the angular orientation of the two 
coordinate frames and p£+, is the vector from the 
origin of frame m to that of frame m + 1 (Suh and 
Radcliffe 1978; Bottema and Roth 1979; R. P. Paul 
1981). 
As suggested by Denavit and Hartenberg (1955), it 
is convenient to express Eq. (1) using homogeneous 
Paul and Rosa 13 
Fig. 1. Denavit and  
Hartenberg representation. R. P. 
Paul's notation. 
coordinates in the form 
where 
Xm=[x?xmxml]' 
«miZr 
(2) 
(3) 
is an extended vector (four-dimensional) representation 
of the position vector xw, and 
[D m nm "1 
Rm+1 Pm+1 MA, 
000 1 J (4A) 
is a (4 X 4) transformation matrix. 
For later use, we record the easily verified result that 
the inverse of any matrix T of the form 
T = 
[::]• 
where R is orthonormal, is 
T-. 
-B' ""'']¦ 
(4B) 
The elements of T™+, depend upon the variable 
angles and displacements at the joints of the  
manipulator, upon certain parameters associated with the 
fixed geometry of each link, and upon the nature of 
the kinematic pairs at the joints. In a serial  
manipulator, we may associate one degree of freedom with each 
joint and label the corresponding joint variables with 
the symbols qx, q2, . . . , qF, where Fis the total 
number of such simple joints and hence is the degree 
of freedom of the manipulator. 
Currently, the most commonly used method of 
specifying the matrix T£+i is that introduced by  
Denavit and Hartenberg (1955). It is important to  
recognize that minor—but potentially confusing— 
differences in notation occur in the various 
adaptations of the Denavit and Hartenberg description 
(identified henceforth by DH). The most important of 
these differences pertain to indexing conventions. We 
shall adopt the notation of R. P. Paul (1981) as  
illustrated in Fig. 1. In this notation, the "displacement" of 
Link m-1 x 
Xm-1 
link m relative to link m — 1 is angle 6m (for a revolute 
at axis zm_l), or translation dm (for a prismatic joint at 
axis zw_,). The linear offset am is the length of the 
common perpendicular from axis zw_, to axis zm, and 
axis xm is measured along this line. The angular offset 
am is the angle made by axis zm relative to axis zw_, 
in the sense of a right-handed screw advancing along 
axis xm. The axis ym is defined so as to make the axes 
xm, ym, and zm right-handed. When axes zm and zw_, 
intersect, either direction normal to their common 
plane may be chosen for the positive direction of xm. 
When the axes zm and zw_, coincide, any direction 
normal to this common axis may be chosen for the 
axis of xm. 
With these notational conventions, it may be shown 
(R.P.Paul 1981) that 
•~rm-\ — a = 
c6 —s6ca sdsa amc6 
s8 cOca —cdsa amsB 
0 sa ca dm 
0 0 0 1 , 
, (5) 
where 
C6 = cos 0, 
Ca = cos a, 
S6 = sin 0n 
Sa = sin a, 
(6) 
(7) 
In the original notational of Denavit and Hartenberg 
(1955) (which has usually been adopted by specialists 
in kinematics), the axes xm, ym, and zm are defined as 
14 Kinematics Simulation of Serial Manipulators 
Fig. 2. Modelling method of 
B. Paul and R. Schaffa  
specialized to serial  
manipulators. 
described, but the index m is replaced by m — 1 in the 
terms denoted above by 6m,am, am\ and dm is  
replaced by sm-,. 
The DH formulations described above are compact 
and convenient for serial manipulators, but they have 
their shortcomings. For example, the indexing scheme 
would have to be modified when more than two links 
are attached to any given link. Additional  
modifications would be needed for closed-loop systems.  
Various forms of such modifications have been described 
by Sheth and Uicker (1971) and by B. Paul and R. 
Schaffa (Schaffa 1984). This last mentioned  
formulation has the advantage of eliminating the confusion 
caused by the lack of uniqueness of the DH methods 
when intersecting or coincident joint axes occur. The 
modelling method of Paul and Schaffa, specialized to 
serial manipulators, is illustrated in Fig. 2. 
In this method, a typical link m may be envisioned 
as a bricklike element with a local coordinate frame 
(xm, ym, zm) with unit base vectors (ewl, em2, ew3) 
embedded at one corner Om of the brick. The axis zm 
(of a revolute or prismatic pair) coincides with vector 
ew3. The second joint axis zw+, on link m passes 
through a point Qm located in link m by the local 
position vector 
Vm = [pT,P2,P?Y- 
(8) 
At point Qm, a second set of orthogonal unit base 
vectors (awl, am2, aw3) are embedded in link m, with 
the axis of zm+x aligned along the vector aw3. The 
direction of awt is chosen to suit the modeller's  
convenience. We call ew/ the primary basis for link m and 
aw/ the secondary basis. 
Elements of the rotation matrix that relate these two 
bases are formed from scalar products of the base 
vectors, as follows: 
Rm = [R?] = [ami'emj] 
(9) 
Body m + 1 
Xm40 
OA,=Pr 
Similar modelling is used to define the local  
structure of all links in the system. The links are assembled, 
as shown in Fig. 2, by aligning the base vectors ew+13 
and aw3. The translation of link m + 1 relative to link 
m is defined by the distance dm+l of point Qm+i from 
point Qm. The rotation angle of link m + 1 relative to 
link m is the angle 0m+l between vectors em+u and 
awi measured in the sense of a right-handed screw 
advancing along axis zw+,. 
The transformation matrix relating the bases ew+1>l 
and aw. is simply 
Jm+I — 
cos 6m. 
sin 6mA 
0 
0 
-sin_0w+, 
cos0w+, 
0 
0 
0 
0 
1 
0 
0 
0 
"w-t-l 
1 
(11) 
and the corresponding (4 X 4) transformation matrix is This matrix may be thought of as the joint matrix 
Km = 
1.000 1 J 
(10) 
associated with joint m + 1. 
From these definitions it follows that the point at 
xm+i m ijj^ (or basis) m + 1 is located at xw in link (or 
basis) m such that 
Note that all elements of Kw are constants; i.e., they 
do not change as a result of any joint motions. 
Xm = KmJm+1Xm+1 = T 
w-t-l 
(12) 
Paul and Rosa 15 
Using this method, we see that the transformation 
matrix 
Tm = if m ¥ 
(13) 
relating bodies m and m + 1 is the product of a co«- 
sta«/ body matrix Kw associated with link m and a 
joint matrix Jw+i associated with joint m + 1. Only 
the joint matrix changes when motions occur. In a 
recent publication (Litvin and Parenti Castelli 1985), 
similar factoring of the T matrix into body and joint 
matrices was utilized. 
If T^ is the transformation matrix relating the  
primary basis of link m with the globally fixed axes (x°, 
y°, z°) of ground link O, then the corresponding matrix 
T£+1 for link m + 1 is found recursively from T£, by 
TO —TOTm — TOvmi 
m+1 lmlm+J * w1*- Jm+,- 
(14) 
3. Velocity Analysis 
We wish to determine the velocity of point Pm, which 
is fixed in a moving body m. The extended position 
vector of Pm in the global frame is given by 
X° = X = [xlx2x,\]'. 
(15) 
When the superscript is omitted from a vector, as in 
Eq. (15), it is understood that the implied superscript 
is zero. The homogeneous transformation relating the 
two sets of coordinates is 
X = T°1Xm = TmXm, 
(16) 
where TW = T^. 
The velocity \° (observed and resolved in the global 
frame) of point Pm is found by differentiating Eq. (16): 
\ = \o = Tm\m + TmXm = [xlx2x,0V- (17) 
Since point Pm is fixed in the frame m, the  
components of Xm do not change with time; Xm therefore 
vanishes and 
V = TmXw. 
(18) 
In a system with F degrees of freedom, Tw will depend 
upon F time-varying generalized coordinates, qt. 
Therefore 
tm = -rTm(Ql . . . qF)=2P"*qk, (19) 
dt 
where each element of the matrix 
F 
I 
k~\ 
(20) 
is the partial derivative with respect to qk of the  
corresponding element of matrix Tw. 
The extended velocity vector is therefore found 
from Eq. (18) to be 
F 
I 
*-i 
v=j;p^x\=5;x^k, 
*-i 
where 
XL, = PmkXm(k^ 1,2, 
L mk 
,n 
(21) 
(22) 
Note: We may interpret X'mk as the (extended)  
velocity vector of point Pm when qk = 1 and all other 
values of qr = 0. X'mk may also be interpreted as the 
partial derivative of Xw with respect to qk. Since 
J 4 = 0, the fourth component of the vector X'mk also 
vanishes, and we can recover v from V merely by  
deleting the last row in Eq. (21). Formally, we may write 
*-l 
(23) 
where 
s = 
(3X4) 
10 0 0 
0 10 0 
0 0 10 
(24) 
is a matrix that will merely strip the fourth row from 
any matrix with four rows. 
The vectors X'mk(k = 1, . . . , F) may be assembled 
into a partitioned matrix Uw, of dimensions 3XF, 
16 Kinematics Simulation ot Serial Manipulators 
defined by 
where the DH matrices A* are each a function of a 
single joint variable; i.e., 
U-=S[X^|X^| 
(3XF) 
l^wFJ- 
(25) 
Then the (globally observed and resolved) velocity v 
of any point fixed in frame m is given, via Eq. (23), by 
v = \Jmq. 
(26A) 
The columns of matrix U m, which are the vectors 
SX'„j, correspond to what Kane (1968) has called 
"partial rates of change of position of Point Pm." We 
call Uw the velocity Jacobian for points fixed to 
member m; it is the same matrix of influence  
coefficients as that utilized by B. Paul (1975, 1979) for 
planar problems and in B. Paul (1984) for spatial 
problems. In these references, it is seen that Eq. (26A) 
proves most useful in applications to statics and  
dynamics. However, each point in frame m will have a 
different Uw matrix. If one wishes merely to compute 
the velocity for several different points fixed in frame 
m, it is more convenient to use Eq. (21) in the form 
=(£p"***) 
(26B) 
In this form, one needs to compute the matrix within 
parentheses only once for a given link m, regardless of 
how many points of interest (xm) exist. 
3.1. Specialization to Serial Manipulators 
(with R and P Joints) 
We now consider serial manipulators with only  
revolute (R) or prismatic (P) joints. For such systems, we 
may find the components of the velocity Jacobian l)m 
from the DH representation or from the Paul-Schaffa 
representation (Eq. 14). For present purposes, we will 
use the more familiar DH representation. 
From Eq. (2) it follows that the transformation  
relating the global frame and frame m is given by 
T_ nrO 
= J^l\T\ 
A,A: 
(27) 
Tkk-'= \k = \k{qk). 
(28) 
Variable qk represents an angle 9k if there is a revolute 
joint at axis zk_,; or qk represents a distance dk if 
there is a prismatic joint at axis zk_x. Therefore, 
dT. 
vmk = 1rL = ±i±2 • • • a*_, 
dqk 
dT. 
L*+i 
. . AmUk^m), (29A) 
pmk = —2i = o; (A:>W). 
dqk 
(29B) 
Upon differentiating the expressions for \k given by 
Eq. (5), we find 
o<lk 
(30) 
where 
Q* = 
Q* = 
0 
1 
0 
0 
0 
0 
0 
0 
-1 
0 
0 
0 
0 
0 
0 
0 
0 
0 
0 
0 
0 
0 
0 
0 
0 
0 
0 
0_ 
0 
0 
1 
0 
(for revolute) 
(for prismatic 
(31A) 
(3 IB) 
Now we return to Eqs. (29A) and (29B) and express 
Pmk in the form 
mk — & * m 
Hk 
= (A,A2 . . . Afc-^Q^AfcAjH., . 
= T,_,Q,Tir1; (k*m) 
¦ • A J 
(32) 
(33) 
Paul and Rosa 17 
where 
nrk-i = A, A 
= (A, . . . A^r'CA, . . . Xk.x){Xk . . . A J 
= (T,_ir1Tw. (34) 
Therefore 
P"* - T^.Q^T^,)-' Tw = QfTw, (35) 
where Q* is the result of the similarity transformation 
onQ*: 
QZ-T^CMIV,)-'; {k>\) (36A) 
QT = Qi (36B) 
These Q* matrices play a central role in subsequent 
analyses and may be evaluated very efficiently, as 
demonstrated in Section 6 of this paper. 
The extended velocity vector V is given by Eq. (26B): 
=(ip"***) 
Xw. (26B, repeated) 
Equation (39) is most convenient if we wish to find 
the velocities of several points in member m.  
However, for purposes of dynamics, we also wish to express 
v in terms of the velocity Jacobian Uw. Towards this 
end, we express Eq. (37) in the form 
k-\ 
from which it follows that the velocity Jacobian for 
points on link m is 
U" = S[QTX|Q2*X| . . . QJX| 0 ]. (40) 
3X(F-w) 
3.2. Angular Velocity 
At this point, it is convenient to define the terms dual 
matrix and dual vector* For any vector g, we define a 
skew symmetric matrix G called the dual matrix of g, 
given by: 
The summation may be limited to the range (7 ^ 
k^m) because P"1* vanishes for k > m (see Eq. 29B). 
Upon substitution of Eq. (35) into Eq. (26B,  
repeated), we find 
m m 
V = 2 QlTmqk\m = 2 QW*- <37> 
k-l k-\ 
We now introduce the differentiation operator 
m 
Dw=£q^-Dw_,+Q*^; (m>l), (38A) 
D.-Qta-Q,*!, (38B) 
which permits us to write Eq. (37) in the form 
V = DWX. (39) 
Clearly, Dw operates upon the global position vector 
X of a point fixed in frame m and converts the  
position vector into the velocity vector (globally observed 
and resolved) of that point. 
G = Du g = 
0 -g3 g2 
£3 0 -gx 
L-#2 g\ 
o 
(41 A) 
Similarly, the dual vector of any skew symmetric 
matrix G is 
g = duG = [G3l,Gli,G2l]. 
(4 IB) 
Note that the operator Du produces a matrix (and 
the operator du produces a vector) as implied by the 
use of the leading characters D and d of the operator's 
symbol. 
We will denote by u> the angular velocity vector, 
with respect to the global frame, of any link. The dual 
* There is no widespread agreement on these names. We follow the 
practice of Tensor Analysis (Synge and Schild 1952). In the older 
literature, a dual vector is sometimes called an axial vector. The 
names dual vector and dual matrix are sometimes used to describe 
generalizations of Clifford's and Study's concept of dual number 
(Brand 1947; Bottema and Roth 1979). 
18 Kinematics Simulation of Serial Manipulators 
matrix of co is denned as the skew symmetric matrix 
£1 = w, 0 — a)t = Duco. (42) 
0 
w3 
— co2 
— w3 
0 
w. 
W2 
-w, 
0 
The relationship between the angular velocity matrix 
Q and the rotation matrix R = R°m for link m is given 
by the well-known expression (Frazer et al. 1938; Bot- 
tema and Roth 1979) 
n°w = n = ^R< = RR<, 
(43) 
which is called "Poisson's equation" by Wittenburg 
(1977). We may express Q in terms of previously  
calculated quantities by recalling that R is the principal 
(3 X 5) submatrix (i.e., upper-left) of T = Tw, repre- 
sentable as 
R = T~or/^=r/7a,.y=l,2,3), 
(44) 
where a superscripted caret O denotes the principal 
(3 X 3) submatrix of the corresponding (4 X 4) matrix. 
From Eq. (19) we see that for link m 
Tm = 2 P*% = J (QtTJqk = DwTm. (45) 
F 
2 
k-l k-l 
By partitioning Dw and Tw, we find 
m m Looo o JLooo i J 
L 000 0 J' 
(46A) 
Therefore, 
^m ~~ Tw — DWRW 
(46B) 
and Eq. (43) leads to the conclusion that 
n = d;rwr;„ = d; = -(/>;)*, (47A) 
where the skew symmetry of D^ follows from the 
already established skew symmetry of CI. Note that 
when Dm is available, the angular velocity matrix 
comes free of charge. 
From Eq. (38A) we can also express the angular 
velocity matrix of link m as 
a„=2Qr<7*- 
(47B) 
k-l 
We can therefore interpret Clm as a linear  
combination of angular velocities Q*~ contributed by links 
1 - m. The "strength" of the contribution from link k 
is the joint velocity qk. 
The angular velocity vector of link m follows from 
Eq. (47 A) in the form 
co = du CI = du D; = [Dmj2DmA3Dmai]' (48) 
since 
D~m,ij; = DmJjfor i,j = 1,2,3. 
(49) 
For purposes of dynamics, it is convenient to express 
the angular velocity vector of link m in the form 
G>„ = W"\7=2 
k-l 
W. 
2k 
Qk, 
(50A) 
where Ww is a (3 X F) matrix. The column vectors of 
matrix Ww constitute what Kane (1968) calls "partial 
rates of change of the orientation of body m." We call 
Ww the angular velocity Jacobian of body m. Its  
relationship to Euler's angles is given in B. Paul (1984), 
but it is readily calculated directly as follows from Eqs. 
(48) and (38A): 
com = duD~m=^ du QVqk 
k-l 
Comparing this to Eq. (50A), we see that 
W" = [Du Q^\Du Qfl • • • DuQ*m 
(50B) 
I 0 ], 
IX(F-Af) 
(51 A) 
Paul and Rosa 19 
ww = 
Qh2 ¦ 
GT.I3 • 
LQhi • 
• • C?£,32 
¦ Qm,l3 
• Qm,2\ 
0 
3X(F-M) 
dw=2(Q*^ + Q*^) 
(5 IB) 
Note that the terms (2£iy have all been calculated in 
the process of finding Uw, and are available here at 
zero computational cost. 
Equation (26A), v = \Jmq, and Eq. (50A), co = 
Wmq, may be combined into the single matrix  
expression 
[:]- 
JmQ, 
(52) 
where the partitioned matrix 
= [u1 
Lw'J 
(53) 
is the Jacobian for member m. When m = F, JF is 
commonly called the manipulator Jacobian. A  
different approach to finding the manipulator Jacobian is 
given by R. P. Paul (1981), and a comparison of  
several other methods for calculating its elements is given 
by Orin and Schrader (1984). We emphasize here that 
our main purpose is not merely to calculate JF, but to 
calculate all member Jacobians J', . . . , JF and the 
kinematic state of points of interest on all links. The 
efficiency of this procedure will be discussed in 
Section 6. 
4. Acceleration Analysis 
By differentiating the expression for V in Eq. (39), we 
see that the extended acceleration vector (globally 
observed and resolved) of a point on link m is: 
X = A = V = Dm\ + Dm\ = Dm\ + DmV. (54) 
In this expression, only the matrix Dw has not been 
previously evaluated. To find this term we differentiate 
Eqs. (38A) and (38B) and arrive at 
*-i <55A) 
= Dm_. + Q^qw + Q* qm, (for k > 1) 
D^Q^+Oitfi-Qifli 
(55B) 
Here only the term Q* has not been previously  
calculated. To determine this matrix, we write Eq. (36A) in 
the form 
Qn^.-T^.Q*. (56) 
Therefore 
QJTV, + QHV, = t*-,Q* + T,_,Q,. (57) 
However, Qk vanishes for revolute and prismatic 
joints. See (Eqs. 31A and 3IB). Therefore 
Qt = (f ,_,Q, - Qft^XT*.,)-'. (58) 
From Eqs. (19), (35), and (38A), we find that 
tm = (io^)Tm = DmTm. (59) 
Then from Eq. (58), we find 
Qt = (D^.T^.Q* - Qf D^.T^.XT*..,)-». (60) 
By virtue of Eq. (36 A), we now find the very useful result 
Qf-D^.Qjf-QjfD*.,. (61) 
This matrix is best evaluated by partitioning as follows: 
*-[?r oHD" :ir n 
Lo o JLo oj' 
(62) 
where the index (k— 1) is implied for D~ and d and 
index k is implied for Q*~ and q*. On expansion, we 
find the required submatrices of Qt to be 
or = D;_,Qr-Q*kDkl = -(Or)', (63) 
20 Kinematics Simulation of Serial Manipulators 
q* = D; 
iQ* 
*-Qrd*. 
(64) or 
The last equality in Eq. (63) states that Q* is skew 
symmetric, an important fact that will be proved in 
Section 6. 
Now that the key matrix Q* has been found in 
terms of previously calculated quantities, we can  
evaluate D,, D2, . . . , Dw recursively from Eqs. (55A) 
and (55B) and then find X from Eq. (54). This is  
recommended when there are multiple points of interest 
per link and we do not care to find Jacobians directly. 
However, in problems of dynamics, we do need 
member Jacobians and wish to express the acceleration 
of a point on link m in the form 
a = Uwq + u, 
(65) 
This is achieved by using Eqs. (54), (55A), and (55B) 
to express the extended acceleration vector A in the 
form 
A = 2 QjfXfc + 2 OfXfc + DWV. (66) 
k-\ k-l 
It is readily seen from this result that the  
three-vector of acceleration, a = SA, is given by Eq. (65), where 
\Jm is the velocity Jacobian defined by Eq. (40) and 
(67) 
4.1. Angular Acceleration 
By differentiating Eq. (50A), we find the angular  
acceleration for a point on link m to be 
l) = Wmq + Wmq = Wmq + wm (68) 
where Ww is given by Eqs. (51 A) and (5IB), from 
which we also see that 
(2*32 • 
QU ¦ 
iQhi • 
• Qm,n 
• Qm,\7> 
• (2*i,21 
0 
3X(F-A/) 
W-= <2*.,3 • • • Gi,3 0 . (70) 
Alternatively, we can use Eqs. (47A), (47B), (38A), 
and (38B) to write the recursion formulas: 
D,=Q,0,, 
(71A) 
(m> 1). (71B) 
Once again we see the central role played by the  
matrices Q*~. Because of their crucial importance, we 
shall refer to Q* and Q* as star matrices. 
5. Static Joint Actuator Forces 
For serial manipulators, the reaction forces and  
moments at the joints are statically determinate and may 
be calculated recursively from the outboard end  
inward. To see this, consider Fig. 3. 
The reactions exerted on link n at its primaryjoint 
axis are equipollent to a force F„ and moment M„ 
acting at point On. Therefore, the reactions exerted on 
link n at its^secondary joint axis_must be equipollent 
to force — F„+i and moment — M„+, acting at point 
Qn. The applied system of forces is equipollent to a 
moment M„ and force F„ acting at a given reference 
point Cn on link n. The radius vectors p„ = OnQn and 
r„ = OnCn are indicated in Fig. 3, as are unit vectors 
u„ and u„+, along the primary and secondary joint 
axes of the link. If the link is in equilibrium, it follows 
by summing forces and moments that 
F„ = Fn+1-F„, (72) 
M„ = Mn+1-Mn + pnXFn+1-rnXF„. (73) 
In a system with F links in series, the end link F has 
no secondary joint and we write 
Wm = [DuQ' 
\Du QX\0] 
(69) 
F+l 
= 0; 
M^,=0. 
(74) 
Paul and Rosa 21 
Fig. 3. Free-body diagram of 
link n. 
Fig. 4. Free-body diagram of 
links 4-6 of a six-link  
manipulator. 
Link 6 
Link 5 
secondary 
axis 
Accordingly, we_may_use Eqs. (72^and (73)_to  
recursively evaluate FF, ¥F-{, . . . , F,, and MF, 
MF_„ . . . ,M,. 
If the joint at point On is a revolute, then the motor 
which drives this joint must provide the component of 
M„ in the direction of the revolute axis u„. If we  
denote this motor torque (acting on link n at On) by Tn 
it follows that 
Link 4 
TH = MH-uH. 
(75) 
that for a manipulator with F links, the reactions are 
given explicitly by 
Fi--2F<; 0=1,2, ... ,F), (79) 
s—i 
M,. = -XMJ-r/XFr 2 d,XF„ (80) 
Similarly, if a prismatic joint exists at On, the  
actuator force Pn (exerted on link n at On) is 
$-/+! 
where 
P =FM-u„. 
(76) 
s-\ 
Explicit (nonrecursive) expressions for the joint 
reactions may be derived directly from Eqs. (72)-(74) 
or by induction from Eqs. (77) and (78). These  
expressions follow directly from Fig. 4, which is a free-body 
diagram of the last three links of a six-link manipulator. 
By equating to zero the resultant force and moment 
of the vectors shown in Fig. 4, it follows that the  
reaction force and moment exerted on link 4 are  
equipollent at point 04 to 
df = rf+5>r 
(81) 
Before performing vector sums in any of the foregoing 
equations, all vectors must be resolved in a common 
coordinate frame, which we take to be the global 
frame. Utilizing the notation of Section 2, we refer r, 
and p5 to the global frame by matrix expressions 
F4 = -(F4 + F5 + F6), 
M4 = -(M4 + M5 + M6) - r4 X F4 - (p4 + r5) 
(77) 
(78) 
p,-p? = R0pj. 
(82) 
(83) 
XF5-(p4 + p5 + r6)XF6. 
By induction from this special case, it is readily shown 
Similar expressions could be used for the force and 
moment vectors if they are specified in local  
coordinates. However, F, and M, are most conveniently 
specified directly in the global frame, in which case the 
22 Kinematics Simulation of Serial Manipulators 
matrix form of Eq. (80) is 
M,. = -2M5-R,F,.- f D,F^ (84) 
5-1 S-i+\ 
where the dual matrices of r, and ds are defined by 
R,- 
D - 
0 -r3 r2 
0 
0 
\_-r2 r, „ _,, 
0 -rf3 </2 
tf3 0 -</, 
-d2 dx 0 
An alternative method of finding the joint actuator 
forces is to use the principle of virtual work in the rate 
form (B.Paul 1984, 1985): 
Q<q + ^(F<nvn + M'na)n) = 0, 
(86) 
where 
Qr = Fr when qr = dr (for prismatic joint), 
Qr = Mr when qr = 9r (for revolute joint), 
V„ = velocity of point Cn on link n (see Fig. 3), 
con = angular velocity of link n. 
Utilizing Eqs. (26A) and (50A), we find 
[q' + 2 (F«U" + MJ,W-)J q = 0. (87) 
For a serial manipulator, the joint velocities qr are 
independent, hence 
F 
1 
Q^-S^U"*^^)' 
(88) 
where the algorithms for the velocity Jacobians U" 
and angular velocity Jacobians W have been given in 
Section 3. 
Recalling the definition of the link Jacobian given 
by Eq. (53), we can write 
'-IKK-J-Ji^tiJ-(89) 
For the special case where external forces act only 
on the outermost link (F„ = M„ = 0, for n # F), Eq. 
(85) (89) reduces to 
Q — G/O' 
[mf[ 
(90) 
This special case, which assumes that only the end 
link is subjected to forces, is well known (R. P. Paul 
1981), but the more general result (Eq. 89) will be 
needed for most industrial robots, where the inboard 
links have significant weight. The more general form is 
also needed for dynamics analysis (both inverse and 
direct), where the applied forces F„ and M„ include  
inertia forces. These inertia forces may be computed 
from the kinematic relations given in this paper  
together with information on inertia matrices (B. Paul 
1984, 1985). 
6. Computational Considerations 
In this section we will follow the common practice of 
listing the number of multiplications (Mu) and  
additions (Ad) required for different phases of  
computation. It should be emphasized, however, that these 
numbers, in themselves, do not necessarily constitute 
criteria for overall efficiency of computation. For  
example, one method may excel when the kinematic 
state (position, velocity, and acceleration) is required 
for one point of interest on a specific link, whereas a 
second method may excel when points of interest 
occur on several links. The first method may be best 
for the determination of a manipulator Jacobian, 
whereas the second method would be preferred for an 
inverse dynamics analysis (kinetostatics). In addition, 
a method that is efficient for velocity determination 
may be inefficient for velocity determination may be 
Paul and Rosa 23 
Table 1. Summary of Operation Counts for Matrices 7",, . . . , TN. 
Case 
Additional Relations 
Used 
Multiplications 
(Mu) 
Add/Subtracts 
(Ad) 
For N = 6 
Mu Ad 
1. None 
2. A4j = (0, 0,0, 1) 
3A. A3I=0 
3B. (A, . . .)(• • • AN) 
3C. (A, A2) . . . 
3D. Only TN 
64m — 64 
36m - 36 
33m - 37 
33m - 38 
32.5m - 36 + rem(m/2) 
32m - 35 
48m - 48 320 240 
27m-27 180 135 
24m-28 161 116 
24m-29 160 115 
23.5m - 27-I-rem(m/2) 159 114 
23m-26 157 112 
inefficient for acceleration determination. For these 
reasons, we have developed formulas that give the 
operation counts for each phase of a kinematics  
analysis (position, velocity, acceleration) and have  
segregated the incremental operation count for multiple 
points of interest on each member during each phase 
of the analysis. Detailed derivations of the results 
stated below are given in Rosa (1985). 
The following notation is used: 
N = link number of the outermost link with 
points of interest on it. 
nk = number of points of interest on link k. 
PNG = number of nongrounded prismatic joints 
(excludes any prismatic joint attached to 
ground [base] link). 
^gr = ! (0) if the grounded joint is revolute  
(prismatic). 
Sv = 1 (0) if velocities are (are not) to be computed. 
SA = 1 (0) if accelerations are (are not) to be  
computed. 
In addition, we shall distinguish between Method I, 
which does not utilize sparseness and other special 
properties of certain matrices, and Method II, which 
does. The following notation is used to specify  
operation counts: 
Op(S, M) = incremental number of operations of 
type Op needed to compute state S by 
method M, where 
Op = Mu (multiplications) or Ad (additions 
or subtractions). 
S = P (position) or V (velocity) or A  
(acceleration). 
M = I (sparseness, etc. ignored) II  
(sparseness, etc. used). 
[Example: Mu (V, II) = incremental number of 
multiplications needed for velocities by Method 
H]. 
6.1. Position Determination 
The recursion relations for the position of points on 
link m given by Eqs. (27) and (16) are 
T, = A, 
*w *w-lA 
X = TmX' 
(91) 
The number of arithmetic operations required is 
strongly influenced by the way one utilizes sparsity 
properties (zero elements) of the matrices or any other 
special characteristics (e.g., unity elements, symmetry 
or antisymmetry, etc.). For example, Table 1 shows 
the operation counts for various procedures called cases. 
In Case 1, Eq. (91) is applied directly, but in Case 2, 
it is recognized that the fourth row of the A matrices 
have a special character that can be utilized to avoid 
many multiplications by zeros or ones, thereby  
resulting in a dramatic reduction of operation counts. 
A further modest but significant reduction is  
possible (see Cases 3A-3C) if it is realized (Eq. 5) that 
element A31 is always zero. In Case 3A, the A matrices 
are multiplied from left to right. Case 3B represents a 
slight improvement achieved by the technique of 
Renaud (1981), which breaks Tw into two halves, e.g. 
(A, . . . A3)(A4 . . . A6). This idea may be  
developed further as shown in Case 3C, where the matrices 
24 Kinematics Simulation of Serial Manipulators 
Table 2. Incremental Operation Counts for All Points of Interest 
State 
(Method) 
Multiplications 
Additions/Subtractions 
Position 
(Method I) 
Position 
(Method II) 
Velocity 
(Method I) 
Velocity 
(Method II) 
Acceleration 
(Method I) 
Acceleration 
(Method II) 
Mu(P, I) = 647V- 64 + 16 2 nk 
N 
Mu(P, II) = 33/V- 37 + 9 J nk 
k-\ 
N 
Mu(V, I)= 1537V + 16 2 nk 
k-l 
Mu(V, II) = 18/V- 18- 15PNG 
N 
+ 2nt6GR + 6 2 nk 
k-2 
N 
Mu(A, I)= 1607V+32 2 nk 
k-\ 
Mu(A, II) = 30/V - 30 - 2APNG 
+ 4nxdGR+\2^nk 
k-2 
Ad(P, I) = 48/V-48 + 12 J nk 
*-i 
Ad(P, II) = 24/V - 28 -I- 9 J nk 
N 
Ad(V,I)= 118/V- 16+ 12 2 nk 
Ad(V, II) = 12/V- 12-9PW 
*-2 
Ad(A, I) = 144/V- 16 + 28 2 nk 
Ad(A, II) = 24/V - 24 - 18^ 
+ 2/1,^+15 2"* 
are factored into pairs, e.g. (A, A2)(A3 A4) . . . ; it is 
only slightly better than Case 3B. It is obvious that 
Methods 3A, 3B, and 3C are essentially equal in  
efficiency. Case 3D (multiplying from right to left) does 
not give T*. for k < N; it does give T^, but that is not 
what we seek. 
By taking advantage of the special geometric features 
of a specific manipulator, it is possible to reduce  
operation counts dramatically. For example, most  
commercially available manipulators have link twist angles 
of ak = 0, or 90 degrees or — 90 degrees. This is not 
surprising when one considers that with combinations 
of only these three choices, it is possible to design 486 
distinct six-axis serial manipulators. A study of  
operation counts for the manipulator Jacobian (Orin and 
Schrader 1984) has focussed on such geometries. 
When dealing with a specific manipulator, one may 
take further advantage of specific matrix properties 
(especially zero and unity elements) associated with 
zero values of the parameters ak and dk of the DH 
matrices to achieve very substantial further reductions 
in operation counts. This approach is illustrated for 
the configuration of a six-axis Puma type manipulator 
in R. P. Paul, Renaud, and Stevenson (1984). 
Case 1 represents the most straightforward and naive 
implementation, but it is obviously grossly inefficient. 
The relations leading to Case 3A are very easily  
implemented. The additional programming overhead to 
realize the virtually negligible improvement of Cases 
3B and 3C make those methods less desirable, and 
Case 3D will not be considered further here because 
we desire to find all Tx . . . TN. Furthermore, we 
seek results that are valid for any value of ak.  
Therefore, we will henceforth consider only implementation 
of Cases 1 and 3 A, which we shall designate as 
Method I and Method II respectively. 
Operation counts for position determination,  
including the presence of multiple points of interest on 
each link, are shown in Table 2. Note that the rotation 
matrix for each link is merely the upper-left 3X3 
submatrix of each T matrix, so that rotational  
information is included free of charge in this so-called  
position determination. 
For the particular case of a manipulator with 
six revolute axes and one point of interest on each 
link, the required operation counts are shown in 
Table 3. 
Although the savings for position determination are 
Paul and Rosa 25 
Table 3. Incremental Operation Counts for a Six-Link Manipulator with All Revolute Joints and One Point 
of Interest per Link 
State 
Position 
Velocity 
Acceleration 
Totals 
Multiplications 
Method I 
416 
1084 
1052 
2552 
Method II 
214 
122 
214 
550 
Ratio 
1.94 
8.89 
4.92 
4.64 
Additions/Subtractions 
Method I 
312 
764 
1016 
2092 
Method II 
170 
90 
197 
457 
Ratio 
1.84 
8.49 
5.16 
4.58 
substantial, the savings for velocity, acceleration, and 
the overall problem are even more impressive. 
6.2. Velocity Determination 
It will be assumed that all the matrices Tk required for 
the position determination and the global position 
vectors for all points of interest have been saved and 
are available for velocity determination. Then the 
incremental operation counts required for velocity  
determination are as shown in Table 2. The count is 
based on the use of Eq. (39), which is best suited to 
cases where there is more than one point of interest per 
link. Some savings could be achieved by utilizing Eq. 
(26A), when at most one point of interest exists on 
each link. Table 3 shows that the incremental number 
of multiplications in Method II can be approximately 
one-ninth of those for Method I. This dramatic  
increase in efficiency is due not only to the deletion of 
unnecessary multiplication by ones and zeros, but it is 
also the result of utilizing the skew symmetry of  
several key matrices that are used in the calculation. For 
example, we can evaluate Q* very effectively by  
partitioning it and other matrices as follows: 
QJ- 
[Q*~ q*l 
Looo ol' 
Looo oj,' 
* Looo i J," 
(92) 
Then, after utilizing Eqs. (4A) and (36A), we find 
Qr = R.-.Q^Ri-,, (93) 
and 
q£ = -Qrp*-. + R*-,q*. (94) 
From Eqs. (31 A) and (3IB), we see that 
q: = -(q:)' (95) 
Therefore the transpose of Q£~ formed from Eq. (93) is 
(QJT)' = R*- .(QW-1 - - R*-,Q^Ri-, 
= -or 
(96) 
That is, Q£~ is skew symmetric and can be expressed 
in terms of a dual vector c* in the form 
or = 
0 -C3 C2 
c3 0 -c, 
L-^2 
0 
= Du ct. 
(97) 
J A: 
For the case of a revolute at joint k, Qk is given by Eq. 
(31 A), and from Eq. (96) one finds that the elements 
of the dual vector c* are: 
cl=(R32R2l-RMR22)k^i, (for revolute) (98A) 
c2 = (Rl2RM-RuRn)k^, (98B) 
C3 — (^22^11 "~ ^21^12)*-1 
Then, from Eq. (94) one finds 
(98C) 
26 Kinematics Simulation of Serial Manipulators 
n* = 
Hk 
C\kPl,k-\ ~ Cl,kP\k-\ 
ClJcPiJc-l ~ C3,kP\,k-l 
_ C2,kPl,k-l ~ C\,kP\,k-\ _ 
(for revolute). (99) 
Similarly, for a prismatic joint k one utilizes Eq. (3IB) 
and finds that 
Q*= 0 , 
3X3 
Q?=[*13>*23.*33]i-1. 
(for prismatic) (100 A) 
(100B) 
By exploiting the skew symmetry of Q*~, we can 
reduce the number of operations significantly wherever 
Q* or other matrices dependent on it enter the  
analysis. For example, we may conclude that (Eqs. 38 A and 
38B) 
m 
D* = D*-i + 2Q£q*;(^>D (101) 
*-l 
is likewise skew symmetric and that we need to  
evaluate only three of its nine elements. 
From these last results we see that for a revolute the 
calculation of Q* requires only twelve multiplications 
and six additions, whereas no multiplications or  
additions are needed for a prismatic joint. On the other 
hand, had we merely evaluated Q* directly from Eq. 
(36A) by successive multiplication of three matrices of 
dimension 4 X 4, we would have had to perform 128 
multiplications and 96 additions. Efficiency in the 
calculation of Q* pays handsome dividends in the  
subsequent calculations of the equally important Dw  
matrices (Eqs. 38A and 38B) and the Jacobian matrices 
Uw and Ww (Eqs. 40, 51 A, and 5IB) when these are 
required. The structure of the Q* matrices may be 
further exploited in the determination of accelerations, 
which we discuss next. 
6.3. Acceleration Determination 
Method I is approximately five times higher than for 
Method II (160 TV/30 TV), and the addition count is 
approximately six times greater (144 TV/24 TV). This 
great improvement is due primarily to the exploitation 
of special properties of the matrix 0* • As may be 
seen from Eqs. (54), (55A), (55B), (67), (71 A), and 
(71B), these star matrices play a crucial role in  
determining acceleration of points of interest and the  
angular acceleration of the links. We now prove that 0* is 
skew symmetric and then develop expressions for its 
three independent elements. 
From Eq. (63) we recall that 
Q*=DQ*-Q*D\ 
(102) 
where the indices k and (k — 1) are implied for Q and 
D respectively. Therefore 
(0*7 = (Q*7(D7 - (D7(Q*7 (103) 
But it was proved in Section 3 that both Q*~ and D~ 
are skew symmetric. Therefore 
(0*7=(-q*;x-d~) - (-d-x-q**) (104) 
Having demonstrated the skew symmetry of 0*~, 
we only need to find the three elements of its dual vector 
*i 
e2 
e* J 
where 
DuQ' 
^fc-1,13 Qk,2\ ~ C?*13 £>*-l,21 
£>*-l,21 (?*32 _ £?*21 ^fc-1,32 
_^*-l,32 (?*13 ~~ (?*32 £**-!,13 _ 
(105) 
o* = 
0 
^3 
~e2 
~*3 
0 
*1 
e2 
~ex 
0 
(106) 
We will assume that all matrices required for the prior 
determination of position and velocity have been 
computed and stored. The incremental operation 
counts for determining acceleration are shown in 
Table 2. Note that the multiplication count for 
With this representation, only six multiplications 
and three additions are needed to evaluate this crucial 
matrix. The remaining calculations for a and CI in 
terms of 0*" are straightforward and give rise to the 
operation counts shown in Table 2. 
Paul and Rosa 27 
6.4. Combined Operation Count 
The total operation count for the determination of 
position, velocity, and acceleration may be compactly 
represented by 
OP(M) = OP(P, M) + SyOP(V, M) + SAOP(A, M\ 
(107) 
where the notation is as defined near the beginning of 
this section. 
Table 3 shows typical results. 
6.5. Computer Program 
A FORTRAN program called SERMAN (SERial MA- 
Nipulator) implements many of the ideas we just  
discussed. The program runs well on an IBM PC-XT 
with 512 Kbytes of RAM and 8087 Math Coprocessor. 
At the time this paper was submitted for publication, 
SERMAN had not yet incorporated all of the  
efficiency enhancements we described; these are now 
being added to the program. At present, the position 
calculations in SERMAN are represented by Case 2 in 
Table 1. Minor modifications of the program will 
convert it to the more desirable Case 3A. 
Numerical studies have been done to verify the 
correlation between operation counts and computer 
execution time. In most cases, the ratio of execution 
times was close to the ratio of total multiplications 
required when computing position, velocity, and  
acceleration for one point on each link of a six-revolute 
Puma. No specific data has been presented here  
because we view these trials as tentative, and we expect 
to show significant improvements after the program 
has been revised to include all the enhancements  
described in this paper. 
7. Conclusions 
We have presented a systematic development of  
efficient procedures for finding position, velocity, and 
acceleration of one or more points of interest on one 
or more links of a serial manipulator. The method 
provides the angular velocity and angular acceleration 
of each link as a calculation-free by-product. An  
option in the procedure permits one to efficiently  
calculate the influence coefficients needed for every link if a 
dynamics analysis is to be performed. 
By recognizing and exploiting special properties of 
certain star matrices, denoted by Q* and Q*, the 
number of arithmetic operations required can be  
reduced by a factor of five or six (depending upon the 
specific options chosen). It is shown that almost every 
significant calculation relating to velocities or  
accelerations is simply expressed in terms of these star  
matrices and two closely related "differentiation matrices," 
D and D, which are themselves formed simply from 
the star matrices. Examples of such simple relations 
are given in the next paragraph. 
Angular velocity matrix ilm of link m is the  
principal 3 X 3 submatrix of Dw. The angular velocity Jaco- 
bian Ww for link m consists exclusively of elements of 
Q*, and the velocity Jacobian for the point X on link 
m consists of the row vectors Q* X of all links from m 
inward. The linear velocity of that same point is  
simply V = DWX, and its acceleration is A = DWX + 
DWV. These interpretations help explain why certain 
key matrices are skew symmetric — a property that is 
put to good use in the computations. 
We believe that the notation introduced helps in 
creating order and understanding from what could 
otherwise be considered a chaotic jumble of symbols. 
Furthermore, there is a corresponding reduction in 
computer costs associated with the calculation 
methods that parallel the given analysis. 
Acknowledgments 
Thanks are due to the National Science Foundation 
for support of B. Paul. 
References 
Bottema, O., and Roth, B. 1979. Theoretical kinematics. 
Amsterdam: North-Holland Publishing Co. 
Brand, L. 1947. Vector and tensor analysis. New York: 
Wiley, p. 63. 
Coiffet, P. 1983. Robot technology, Vol. I. Modelling and 
control. Englewood Cliffs, N.J.: Prentice-Hall. 
28 Kinematics Simulation of Serial Manipulators 
Denavit, J., and Hartenberg, R. S. 1955. A kinematic  
notation for lower pair mechanisms based on matrices. J. of 
Applied Mechanics 22. Trans. ASME 11, Series E: 215 — 
221. 
Desa, S., and Roth, B. 1985. Mechanics: kinematics and 
dynamics. In Recent advances in robotics, eds. G. Beni and 
S. J. Hackwood. New York: Wiley. 
Duffy, J. 1980. Analysis of mechanisms and robot  
manipulators. New York: Wiley. 
Frazer, R. A., Duncan, W. J., and Collar, A. R. 1938.  
Elementary matrices. Cambridge, England: Cambridge  
University Press. 
Kane, T. R. 1968. Dynamics. New York: Holt. 
Lipkin, H., and Duffy, J. 1985. A vector analysis of robot 
manipulators. In Recent advances in robotics, eds. G. Beni 
and S. J. Hackwood. New York: Wiley. 
Litvin, F., and Parenti Castelli, V. 1985. Configuration of 
robot manipulators and their identification, and the  
execution of prescribed trajectories, Part 1: Basic concepts. 
Trans. ASME, J. of Mechanisms, Transmissions, and 
Automation in Design 107:170-178. 
Orin, D. E., and Schrader, W. W. 1984. Efficient  
computation of the Jacobian for robot manipulators. Int. J. of 
Robotics Research 3(4):66-75. 
Paul, B. 1975. Analytical dynamics of mechanisms—a 
computer oriented overview. Mechanisms and Machine 
Theory 10:481 -507. 
Paul, B. 1979. Kinematics and dynamics of planar  
machinery. Englewood Cliffs, N.J.: Prentice-Hall. 
Paul, B. 1984. Computer oriented analytical dynamics of 
machinery. In Computer aided analysis and optimization 
of mechanical system dynamics, ed. E. Haug. New York: 
Springer Verlag. 
Paul, B. 1985. Machine Systems. In Mechanical Design and 
Systems Handbook, ed. H. A. Rothbart. New York: 
McGraw-Hill. 
Paul, R. P. 1981. Robot manipulators: mathematics,  
programming and control. Cambridge: MIT Press. 
Paul, R. P., Renaud, M., and Stevenson, C. N. 1984. A 
systematic approach for obtaining the kinematics of  
recursive manipulators based on homogeneous  
transformations. First Int. Symp. on Robotics Res., eds. M. Brady and 
R. P. Paul. Cambridge: MIT Press. 
Renaud, M. 1981 (Tokyo). Geometric and kinematic models 
of a robot manipulator: calculation of the Jacobian matrix 
and its inverse. Proc. 11th Int. Symp. Industr. Robots. 
Rosa, J. 1985. Kinematics of serial robots. Master's Thesis, 
University of Pennsylvania. 
Suh, C. H., and Radcliffe, C. W. 1978. Kinematics and 
mechanism design. New York: Wiley. 
Schaffa, R. B. 1984. Dynamic analysis of spatial  
mechanisms. Ph.D. Thesis, University of Pennsylvania. 
Sheth, P. N., and Uicker, J. J., Jr. 1971. A generalized  
symbolic notation for mechanisms. J. ofEng. for Industry, 
Trans. ASME, Series B, 93:102- 112. 
Synge, J. L., and Schild, A. 1952. Tensor analysis. Toronto: 
University of Toronto Press, p. 247. 
Thomas, M., and Tesar, D. 1982. Dynamic modeling of 
serial manipulator arms. Trans ASME, J. of Dynamic  
Systems, Measurements and Control 104:218-228. 
Wittenburg, J. 1977. Dynamics of systems of rigid bodies. 
Stuttgart: Teubner. 
Paul and Rosa 29 
Richard P. Paul 
Hong Zhang 
Computationally 
Efficient Kinematics 
for Manipulators with 
Spherical Wrists 
Based on the 
Homogeneous 
Transformation 
Representation 
Abstract 
Most manipulators in use today are kinematically simple, 
and closed-form symbolic equations are the most efficient 
means of expressing their kinematics. The analysis presented 
in this paper is based on the use of homogeneous  
transformations to describe position and orientation. Using these 
methods, kinematic equations are obtained directly in a form 
suitable for computer implementation. The equations are 
numerically stable and are obtained almost automatically. 
The resulting equations involve the minimum number of 
mathematical operations. 
1. Introduction 
Robot manipulation tasks may be simply described in 
terms of relationships between coordinate frames 
(Paul 1981). For example, the task of placing a washer 
and nut on a bolt is simply described in terms of a 
This material is based on work supported by the National Science 
Foundation under Grant No. ECS-8411879. Any opinions, findings, 
conclusions, or recommendations expressed in this publication are 
those of the authors and do not necessarily reflect the views of the 
National Science Foundation. 
number of relative positions and orientations of the 
parts with respect to some coordinate frame fixed in 
the bolt. The position and orientation (location) of a 
manipulator performing the above task may also be 
specified in terms of its relative position and  
orientation with respect to the parts. If the position and  
orientation of the bolt is unknown but is to be found by a 
sensor system, then the sensor system need only locate 
the coordinate frame describing the bolt and all the 
task positions will be defined by the composition of the 
relative coordinate frames. The specification of a  
relative position and orientation (location) may be  
expressed in terms of the relationship between two  
coordinate frames. The operation of composition is as 
fundamental to robotics as it is to computer graphics 
(Roberts 1965): that is, given the description of a  
coordinate frame A described with respect to some fixed 
base coordinate frame and the description of a second 
frame B described with respect to frame A, the  
operation of composition yields the description of frame B 
with respect to the base coordinate frame.  
Homogeneous transformations have been used to represent 
position and orientation of coordinate frames, as the 
resulting operation of composition is simply that of 
matrix multiplication. We are concerned here with the 
kinematics of robot manipulators when the position 
and orientation of the manipulator is described in 
terms of homogeneous transformations. Given any 
manipulator, it is possible to obtain symbolic expres- 
30 Computationally Efficient Kinematics 
Fig. 1. Coordinate frames 
for the PUMA 560  
manipulator; 6h i= 1 6 are 
the joint variables, a2, a3, 
d3, d4 are the link parameters. 
sions for the elements of the homogeneous  
transformation describing the position and orientation of the 
last link T„. It is also possible to develop the symbolic 
Jacobian matrix relating Cartesian rates to joint rates 
based on the same methods. The main problem in 
robotics is the solution to the above two relationships 
to obtain the joint coordinates given a desired position 
and orientation and to obtain the joint rates given 
desired Cartesian rates (Renaud 1981; Paul, Renaud, 
and Stevenson 1984). There are two approaches to the 
latter problem—either to obtain a solution for a given 
Cartesian rate or to obtain the inverse of the Jacobian. 
While the latter requires more mathematical  
operations than the former, many kinematics algorithms  
require the inverse of the Jacobian and it is the inverse 
that we obtain in this paper. While these solutions 
may not be done in general, they can be done for most 
available manipulators. We are concerned with such 
manipulators and in obtaining the solutions in a  
numerically stable manner. 
If a manipulator is to be positioned and oriented 
arbitrarily it must possess at least six joints.  
Manipulators with six joints have a small number of solutions 
to the above problems. Manipulators with more than 
six joints have continuous ranges of solutions.  
Manipulators with fewer than six joints frequently possess no 
solution. We are concerned here with six-joint robot 
manipulators. 
While a robot manipulator is a positioning and 
orienting mechanism, robot task performance is  
simplified if the manipulator is a positioning mechanism 
followed by an orienting mechanism, a wrist. If the 
manipulator has this form, then once a position is 
reached, the orientation may be changed without  
affecting the position of the manipulator links that were 
used to obtain the position. Coupling between  
position and orientation, especially when arbitrary changes 
in orientation cause large changes in position,  
adversely affects the performance of tasks such as seam 
welding and complying with external force constraints. 
Most manipulators are designed to provide for the 
decoupling of position and orientation. This  
decoupling is also a sufficient condition for the existence of 
a solution to the inverse kinematics problem. We will 
be concerned in this paper with manipulators with 
spherical wrists that satisfy the above condition. 
In order to demonstrate our method, we will develop 
the kinematics for the Unimation 560 PUMA  
manipulator (Fig. 1). We will first develop the symbolic  
expressions for the elements of the homogeneous  
transformation describing the position and orientation of 
the manipulator (direct kinematics), next we will  
obtain the solution to these equations to obtain the joint 
coordinates given the transform (inverse kinematics). 
We will then turn to the rate relationships: we will 
obtain the Jacobian, relating Cartesian rates to joint 
rates; and we will obtain the Jacobian inverse, relating 
joint rates to Cartesian. 
Of the 16 elements of the homogeneous  
transformation, only 9 need to be stored if only rotation and 
translation are to be represented, as the fourth row 
consists of three zeros and a one, and the first column 
can be retrieved as the vector cross product of the 
second and third columns. With such a representation, 
the operation of composition, C = A X B, requires six 
multiplications and three additions to retrieve the first 
column of A. We then need 18 multiplications and 12 
additions to compute the second two columns of C. 
Finally, we need an additional 9 multiplications and 9 
additions to compute the third column of C. The 
composition of coordinate frames thus involves a total 
of 33 multiplications and 24 additions. The  
composition of coordinate frames in robotics, as in computer 
graphics, is a basic computational task occupying per- 
Paul and Zhang 31 
Fig. 2. The link coordinate 
frames used to define the 
homogeneous transformation 
matrices. 
Joint n-l 
Link n + l 
Link n-2 
haps 50 to 75 percent of the necessary real-time  
computations. 
The inverse relationship between coordinate frames 
is also straightforward for the homogeneous  
transformation. Given 
"x 
fly 
nz 
0 
ox 
Oy 
o2 
0 
ax 
ay 
az 
0 
Px 
Py 
Pz 
1 
A = 
then the inverse A l is given by 
A-' = 
and 6 additions to obtain the components of p, for a 
total of 13 multiplications and 8 additions. 
We will use homogeneous transformations to  
describe position and orientation and in particular to  
describe the position and orientation of the end of a 
six-degrees-of-freedom manipulator given by 
(1) 
T.= 
/ 
? 
7 
Ox 
°y 
oz 
ax 
ay 
az 
Px 
Py 
Pz 
0 0 0 1 
(3) 
nx 
ox 
ax 
0 
ny 
Oy 
ay 
0 
"z 
oz 
az 
0 
-P 
~P 
-P 
1 
n 
0 
a 
(2) 
as the upper-left 3X3 matrix is orthogonal. Thus the 
inverse of a homogeneous transformation is obtained 
using 4 multiplications and 2 additions to obtain the 
two needed components of n, and 9 multiplications 
where the first column or n vector can be retrieved by 
the vector cross product n = o X a. 
2. The Kinematics of the PUMA 560 
Manipulator 
The kinematics of any manipulator can be formulated 
by defining a homogeneous transformation as a  
function of link and joint parameters and variables for 
32 Computationally Efficient Kinematics 
Table 1. PUMA 560 Link and Joint Parameters 
link 
a 
90° 
0° 
-90° 
90° 
90° 
0° 
0 
0 
0 
0 
0 
0 
^3 
0 
0 
each link of the manipulator. The Cartesian location 
of the manipulator is then given simply as the product 
of the link transformation matrices. While this may be 
performed numerically, the symbolic evaluation of the 
product requires fewer arithmetic operations. This 
symbolic multiplication of the transformation matrices 
forms the basis of the inverse kinematics problem. 
For a revolute manipulator, each z'th link is defined 
by the link length a, and the link twist angle ah and 
the /'th joint is defined by the joint distance dt and the 
joint angle 0, (see Fig. 2) (Hartenburg and Denavit 
1964; Pieper 1968). These transformations are known 
as A matrices and are defined in terms of the link and 
joint parameters as 
A = 
cos(0,) — sin(0,)cos(a,) sin(0,)sin(a,) a,cos(0,) 
sin(0,) cos(0,)cos(a() — cos(0,)sin(a,) a(sin(0() 
0 sin(a() cos(a,) dt 
L 0 0 0 1 . 
(4) 
A* = 
Q 
s6 
0 
0 
-s6 
0 
0 
0 0~ 
0 0 
1 0 
0 1 J 
A5 = 
C5 0 -S5 0 
55 0 C5 0 
0-100 
LOO 01 
A4; 
C4 0 54 0 
54 0 -C4 0 
0 1 0 d4 
0 0 0 1 J 
A3 = 
C3 0 -S3 C3a3 
53 0 C3 53a3 
0-10 d) 
L 0 0 0 1 
(5) 
(6) 
A,= 
C2 -S2 0 a2C2 
S2 C2 0 a2S2 
0 0 10 
0 0 0 1 J 
A,= 
C, 0 5, 0 
5, 0 -C, 0 
0 10 0 
L 0 0 0 1 
(7) 
where 
S, = sin (6,) C, = cos (0,). 
As joints 2 and 3 are parallel and the matrix product 
of A2 and A3 involves sines and cosines of the sum of 
92 and 03, we will first replace A2 and A3 with the 
product A23 before multiplying the matrices to obtain 
T6. 
A->i — 
l23 
C23 0 o23 
^23 0 C23 
0-10 
0 0 0 
C23#3 + C2a2 
023fl3 I ij^fl'; 
1 
>2u2 
(8) 
where 
523 = sin (02 + 63) C23 = cos (d2 + 03). 
The Unimate 560 PUMA manipulator is a six- 
degrees-of-freedom manipulator with intersecting wrist 
axes (see Fig. 1). Its link and joint parameters are 
given in Table 1. 
In Table 1, a2 = 43.18 cm, a3 = 1.91 cm,fif} = 
12.54 cm, and d4 = 43.18 cm, respectively. We choose 
a right arm zero position to obtain a natural positive 
rotation of 92 and 03 and positive d3 and a3 (see Fig. 1). 
Once the joint and link offsets are obtained, the 
matrices defining the transformations between link 
coordinate frames may be constructed. The A matrices 
for PUMA 560 are obtained based on the parameters 
given in Table 1 as 
3. Direct Kinematics: The Position and 
Orientation of the Manipulator 
The position and orientation of the manipulator are 
given by the product of the A matrices 
T6 = A, A23 A4 A5 Ag. 
(9) 
We will evaluate this matrix product from right to left, 
making use of intermediate product matrices U(, 
which we will also need for the solution and the  
computation of the Jacobian, as follows: 
Paul and Zhang 33 
U6 = A6, 
U5 = A5U6, 
U4 = A4U5, 
U3 = A3U4, 
U2 = A23U4, 
U, = A,U2. 
(10) 
As we evaluate the U matrices, we will create local 
variables for all elements that are expressions. The 
identifiers of these variables will be of the form UiJk, 
where / refers to the /th U matrix and j and k refer to 
thejth row and /cth column of U,-. Subsequent matrix 
multiplications will then use these local variables in 
place of the expressions. In addition to keeping the 
matrix products simple and indicating those elements 
that are expressions, this also forms the basis of the 
computer program to evaluate T6 most efficiently. 
Thus 
We create four local variables to represent the four 
expressions present in U5: 
^511 = QQ> 
^512 ~ ~ C5S6, 
^521 ~ ^5^-6' 
^522 = ~^S^6- 
(13) 
We then proceed to obtain U4 by premultiplying by A4: 
u4 = 
cAuiu-sAs6 cAuil2-sAc6 -c455 o 
s4uui + c4st sAu5l2 + cAc6 -sAs5 o 
t/521 ^522 C5 dA 
0 0 0 1. 
(14) 
U. = A, 
c6 -s6 0 0 
s6 c6 0 0 
0 0 10 
0 0 0 1 
(11) 
Then we assign local variables 
U4U = C4t/511 — S4S6, 
U4i2 — C4U5X1 — S4C6, 
c/4i3 = — C4S5, 
^421 = ^4^511 "f" C*S6, 
U422 = S4Usi2 + C4C6, 
(/423 = —S4S5. 
Next we premultiply by A3 to obtain U3: 
(15) 
U,= 
C3(/4n ^3^521 
•$3^411 "*" ^-3^521 
-t/421 
0 
C$U4l2 — S3U522 C3(/413 S}C5 S$d4 + C3a^ 
S3U4l2 + C3U522 S3(/413 + C3C5 Qd4 + S^ 
— U422 — U423 d-x, 
0 0 1 
We then assign local variables 
(16) 
Premultiplying by A5, we obtain U5 
U< = 
c5c6 
s5c6 
s6 
0 
-c5s6 
-s5s6 
-c6 
0 
-s5 
Q 
0 
0 
0 
0 
0 
1 
(12) 
^311 = ^3^411 ~~ ^U52i, 
^312 = ^3^412 ~ ^3^522' 
^313 = C3(/413 — S^C5, 
^314 = -^3^4 + C3fl3, 
^321 = ^3^411 + Q^521 > 
t/322 = S3U4l2 "+" C3U5221 
t/323 = S3U4l3 + C3C5, 
Un4 = Cid4 + S3a3. 
As joints 2 and 3 are parallel, we premultiply U4 by 
A23 to obtain U2: 
(17) 
U, 
C23t/411 ^23^521 
^23^411 "+" ^23^521 
-u42l 
0 
£-23^412 — ^23^522 
023t/412 + C23t/522 
— U422 
0 
^-23^413 ~ "^23^5 
^23^413 "*" C-23Q 
— (/423 
0 
~S2^d4 + C2^a-i + C2a2 
Cnd4 + S2ia^ + S2a2 
d> 
1 
(18) 
34 Computationally Efficient Kinematics 
(19) 
There are eight local variables in U2: 
^211 = £-23^411 _ ^23^521' 
U2X2 ~ (-23^412 — ^23^522' 
{/2i3 = C23c/413 ~ >->23^5> 
^214 = ~^23^4 + C23^3 + C2a2, 
U22\ = ^23^411 + ^-"23^521 > 
U222 ~ ^23^412 "*" ^-23^522' 
C/223 = 523^/413 + C23C5, 
^224 = ^23^4 + ^23«3 + ^2«2- 
Finally, premultiplying by A,, we obtain U, = T6 
representing the position and orientation of the end of 
the manipulator: 
followed by the evaluation of the elements of T6 given 
above. This computation corresponds to 6 sine/cosine 
pairs, 34 multiplications, and 17 additions. 
4. Inverse Kinematics 
We now direct our attention to solving for the joint 
coordinates given the transformation T6 describing the 
position and orientation of the end of the  
manipulator. We will first obtain a sequence of V,  
transformations by successively premultiplying T6 by each of the 
U, = T* = 
• Cx U2X2 ~ $\ ^422 ^ 1 ^213 _ ^1 ^423 CX ^214 "*" $1 "3 
? Sx U2X2 + Cx U422 Sx C/213 + C, (/423 Sx U2X4 — C, a3 
^222 ^223 ^224 
0 0 0 1 
(20) 
We can identify the elements of U, = T6 as 
ox — CXU2X2 — Sx U422, 
oy = Sx U2X2 + Cx U422, 
oz= U222, 
ax = CxU2xi — SXU423, 
ay = SxU2xi + CxU423, 
(21) 
az= U223, 
px=CxU2X4 + Sxds, 
py = SxU2x4-Cxdl, 
Pz = ^224- 
A procedure to evaluate the position and orientation 
of the end of the manipulator is the local variable 
assignments: 
^512 = — CSS6, 
^522 ~ ~S$S6, 
^412 = C4(/5i2 — S4C6, 
t/413 = — C4O5, 
U422 = S4U5X2 + C4C6, 
^423 = — S+Ss , 
U222 = S2iU4X2 + C23t/522, 
^223 = ^23^413 + £-23C5 , 
^224 = ^-23"4 "~ $23a3 ' ^2^2' 
^2l2 = ^-"23^412 — ^23^522' 
^213 = ^-23^413 — S2iCi, 
^214 = -^23^4 + C23a3 + a2C2, 
(22) 
A"1 transformations. As the elements of T6 are  
numeric values, each column can be represented by a 
general column 
[x y z w]T, 
(23) 
where x, y, and z represent the numeric values of the 
components of the n, o, a, and p vectors if the first, 
second, third, or fourth columns are specified  
respectively. If one of the first three columns is specified, 
then w = 0; otherwise, w = 1. In evaluating the V,  
matrices, we note that each column is of the same  
functional form and may be evaluated in terms of the  
general column. When a specific column is desired, then 
x, y, z, and w are replaced as described above. We 
shall refer to the elements of the V, matrices by three 
subscripts Vijk, where / refers to the /th V matrix (as in 
the case of the U, matrices). The second two  
subscripts,^, refer to they th row and /cth column of the 
particular matrix. We will have occasion to refer to 
the general column V,-, indicating theyth row of the /th 
V matrix. 
In order to obtain the solution, we will equate these 
V, transformations to the U/+1 matrices. Given that 
T. = Vn = U, 
(24) 
Paul and Zhang 35 
we also have 
A7'T6 = V, = U2, 
A2-1V, = V2 = U3, 
A23 
A4-1 
A?1 
'V, 
v3 
v4 
= v3 
= v4 
= v5 
= u4, 
= u5, 
= u6. 
(25) 
The solution is obtained by solving these matrix  
equations in order. The first equation is solved for 6X, the 
second equation is solved for 62, and so on until the 
final equation is solved for 66. If the equations are 
solved in this order, the left-hand sides are always  
defined. The elements of the matrix of the right-hand 
side, the U matrices, reveal the functional dependence 
of the joint coordinate directly. The elements of  
interest, which may be equated with the matching element 
of the V matrix to obtain an equation, are of the form 
of the sine or cosine of the joint coordinate, a constant 
times the sine or cosine, or as an expression times the 
sine or cosine, or in some cases a more complicated 
expression. 
We must first evaluate the elements of the V,  
transformations starting with V0, which is given as 
V0j=[xyzw]T, 
(26) 
where V0jk are obtained by substituting the  
components of the n, o, a, and p for x, y, and z if k = 1, 2, 3, 
or 4 respectively and substituting 0 for w if k = 1, 2, 
or 3 and substituting 1 for w if k = 4. 
Premultiplying T6 by Aj* we obtain V, 
V.,= 
C, x + Sx y 
2 
Sxx-Cxy 
w 
(27) 
As in the case of the U, matrices, we will define local 
variables for all expressions developed in the  
evaluation of V, matrices. Thus we define 
Vxx = Cxx + Sxy, 
Vxi = Sxx-Cxy. 
Then premultiplying Vly by A2l, we obtain \2j 
(28) 
V2> = 
^21 = C2VXX + S2z — a2w 
V21 = -S2Vu + C2z 
Vy 
13 
w 
(29) 
Premultiplying V, by A23\ we obtain V3; 
v3;' = 
vi\ = C2^VU + S23z - (a2C3 + a3)w 
Vi2 = ~ Vxi + d,w 
va = -S^n + C2iz + a2S)W 
w 
(30) 
Premultiplying by A4 ' we obtain V, 
47 
V4,= 
v« = cAv,x + s<v,2 
y*i = ^33 - dAw 
^43 = S4^3.-C4F32 
w 
(31) 
Finally, premultiplying by A51, we obtain \5j 
v57 = 
Vsi = C5V4X+S5VA2 
w 
(32) 
The solution is now obtained'by solving the six  
equations 
V0 = U,, 
v, = u2, 
v2 = u3, 
v3 = u4, 
v4 = u5, 
v5 = u6. 
(33) 
We first equate V0 to U,: 
_ w _ 
^1^212 -^1^422 C,C72i3 — ^1^423 ^ I ^214 + ^1^3 
S, V2n + C,UA22 S,C/213 + c,C'423 5,U2l4 - Qd3 
^222 U22i U224 
LO 0 0 ] 
(34) 
36 Computationally Efficient Kinematics 
The only two possible element equations that we might 
solve to obtain a solution for 0, are the (1, 4) and (2, 
4) elements. Equating these elements, we obtain 
a singular point located at °°. Note that for a solution 
to exist, r must be greater than d3. 
Next, equating V, to U2, we obtain 
PX=CXU2X4 + Sxd3, 
Py = SXU2X4- Cxd3. 
(35) 
Multiplying the first equation by Sx, the second by C,, 
and subtracting the second from the first we eliminate 
U2X4 to obtain 
S\Px-Cxpy = d3. 
(36) 
Cix+Siy 
z 
Stx- C|.v 
w 
' ? U2l2 
? u222 
9 -u422 
.0 0 
t/2i3 ~S2id4 + ayC^-h a2C2 
^232 C23d4 + a3S2i -f a2S2 
-1/423 d3 
0 1 
(42) 
This equation may be solved by making the following 
trigonometric substitution: Let 
Then 
r sin (f> = p r cos (f) = px with r > 0. (37) 
-iPv 
Once again, the only possible element equations that 
might yield a solution for 02 are the (1, 4) and (2, 4) 
r = +Jp2x + p2y and ^tan"1^. (38) 
Px 
Note in the computer implementation the tan-1  
function is replaced by the atan2 function of two  
arguments, the numerator and denominator, which returns 
values from — n to < n. Making the substitution into 
Eq. (36) we obtain 
elements. Equating them, we obtain 
^114 = -^23^4 + 023^3 + ^2C2, 
V\u = PZ = C23d4 + S23a3 + a2S2. 
In the above equations, Vn4 and Vx24 are known as 
they only depend on 0,, for which we have just  
obtained a solution. Isolating terms S2i and C23 in 
Vu4 - a2C2 = ~S2id4 + C2id), 
Pz ~ a2S2 = C23^4 + S^dy, 
then squaring and adding, we obtain 
(43) 
(44) 
sin (0,-0) = ^, 
(39) 
C2VXX4 + S2pz = 
_al-dl-a\+V]x<+p\ 
2a-. 
(45) 
and 
Let 
0, = tan-1^ + sin-'^. (40) 
Px r 
The sin-1 function is double valued so that a second 
solution exists for 0,: 
r sin (f) = pz rcoscf)= VXX4, with r>0, (46) 
so that 
h = tan"1 ^ + k - sin-1 —. 
Px r 
(41) 
r = +JV2xx4 + pz and 0 = tan"'-^-. 
We substitute Eq. (46) in Eq. (45) to obtain 
(47) 
The two solutions correspond to the shoulder of the 
manipulator appearing on the right- and left-hand 
sides respectively. The two solutions come together at 
cos (02 — <f>) = 
_a\-d\-a\+V\x4 + p\ 
2a?r 
(48) 
If the value of the expression defining the cosine is 
Paul and Zhane 37 
greater than 1, the position defined is beyond the reach 
of the manipulator. If the value of the expression is 
less than 1, then the position is inside the minimum 
position that the manipulator can reach. Defining 
y/ = cos 
then 
_xa\-d\-a\+V\X4 + p\ 
<92 = tan-,-^- + |/', 
M14 
(50) 
where K, 14 = C, px + 5, py. As the cos * function is 
double valued, we have a second solution 
Then 
r = Ja\ + d\ and 
0 = tan-1-^. 
dA 
(55) 
,4<^ Making the trigonometric substitution above, we obtain 
tan ((f) - 03) = 
V, 
V. 
224 
and 
T -1 "3 
?3 = tan ' —- 
(56) 
C2Pz~ S2Vl\4 
?2 = tan-'-^--y. 
K114 
(51) 
If the first solution is used for a right-handed  
configuration of joint 1, the elbow of the manipulator is 
above the line from the shoulder to the wrist, whereas 
in the latter solution it is below the line. If the  
configuration of joint 1 is left-handed, then above and below 
are reversed. A singularity separating the two solutions 
exists when sin (if/) = 0, that is, when the manipulator 
is fully extended or folded back onto itself. 
The next joint coordinate 03 is then obtained from 
the next equation V2 = U3: 
C2Vu + S2z 
-<*2 
S2Vlx + C2z 
*n 
w 
? 
? 
? 
_0 
w 
Ui 
12 
vm 
-u422 
c 
) 
^3.3 
um 
-u423 
0 
-S3dA + C3a3 
C3d4 + S3a3 
d, 
1 J 
(52) 
from which we obtain 
V2i4 = -^d4 + C3a3, 
V224 = C,d4 + S,a,. 
(53) 
As before, we let 
We then will obtain 04 from 
V3 = U4 
or 
v 32 
w 
? 
? 
? 
0 
t/412 
U422 
C/522 
0 
-cAs5 
— S4S5 
c5 
0 
0 
0 
d< 
1 
(58) 
(59) 
We may obtain expressions for the sine and cosine of 
04 as 
S4— TT ^323' 
C4 = -^F313. 
(60) 
Once again there are two solutions for 04: one if sin 05 
is positive and another if it is negative. These two 
solutions are separated by a singularity when sin 05 = 0: 
= ?««-! 323 if « >0j 
04 = tan" 
-V. 
313 
= ?„„-! *™ 
04 = tan 
V: 
if S5<0, 
(61) 
313 
a3 = r sin 0 d4 = r cos (f) with r > 0. (54) 
04 undefined if S5 = 0. 
38 Computationally Efficient Kinematics 
In order to evaluate F323 and F313, we make use of 
their recursive definition to obtain 
^323 = Cxay- Sxaxt 
Vxx, = Cxax + Sxay, (62) 
F313 = C23F113 + S2iaz. 
From the next equation 
V4 = U5, (63) 
we obtain 
C4Vlx+S4V,2 
F33 — d4w 
s*v,x-c4v,2 
w 
? u5X2 -s5 o 
? U522 C5 0 
? -C6 0 0 
0 0 0 1 
and we obtain directly that 
o5 = — C4K313 — o4k323, 
C5 = ~ S2yVxx-i + ClSaz, 
where F3I3 and F323 are defined above and 
05 = tan-^ 
^5 
Finally 
c5v4l + s5v42 
-v43 
-s5v4X + c5v42 
w 
? ~S6 0 0 
? C6 0 0 
? 0 1 0 
LO o o lj 
(64) 
(65) 
(66) 
(67) 
Equations for S6 and C6 are obtained directly by 
equating the first two elements of the second column: 
$6~ Q^412 ^5^422' 
C6 = -F432. 
(68) 
Evaluating the expressions in the right-hand side, we 
obtain 
Table 2. Arithmetic Operations Involved in the Solution 
Joint Mul/Div 
0, 3 
e2 6 
03 4 
04 6 
05 4 
06 H 
Add/Sub Sqrt A tan A sin/A cos Sin + Cos 
1 
5 
4 
3 
2 
7 
1 
1 
0 
0 
0 
0 
1 1 
1 1 
0 1 
0 1 
0 0 
0 0 
Total 37 
22 
S4VX 
32' 
^412 = C-4^312 
^422 = ^332 > 
^432 = $4^1X2 + C4Vn2, 
312 
112 ' ,J230z' 
(69) 
'332 — ^23 ^112 ' ,-23lyz' 
^132 = S\Ox-CxOy, 
Vll2 = CxOx+SxOy, 
06-tan-£. 
(70) 
At times it is necessary to determine the  
configuration of an arm from its joint angles and T6—for  
example, when the system is initialized or when a change 
of configurations occurs between two segments of a 
motion. The following equations define the  
configuration of the PUMA 560. Configuration left or right 
depends on the sign of the expression 
0, = tan-^-*. 
Px 2 
(71) 
A positive sign corresponds to left and a negative sign 
to right. 
An elbow-up or elbow-down configuration can be 
determined by examining the value of the next  
expression and the first configuration in the following way: 
0, = tan_1 
Urn/ 
(72) 
If the arm is left, a positive sign in the above expression 
corresponds to elbow-down and a negative sign to 
elbow-up. However if the arm is right, the sign of the 
Paul and Zhang 39 
Fig. 3. w is the angular 
velocity of the moving frame 
n, o, a; v is its linear velocity. 
above expression yields the opposite result, i.e., a  
positive sign corresponds to elbow-up and a negative sign 
corresponds to elbow-down. 
Finally, a negative sin 05 corresponds to flip and a 
positive sin 05 corresponds to no-flip. It should be 
pointed out that these rules are sensitive to the choice 
of initial configuration or zero position, which is  
assumed to be right in our case. 
[U) 
n 
5. The Jacobian 
We now direct our attention to obtaining the Jacobian 
J, relating joint coordinate rates 0i-06 to the  
Cartesian rates of the end of the manipulator x: 
where 
x = J0, 
X = 6[vx Vy Vz (Ox QJy OJz] T, 
d=[M2M4M6r. 
(73) 
(74) 
The leading superscript indicates the frame with  
respect to which the rates are determined. In order to 
obtain the Jacobian, we first need to be able to  
evaluate the velocity of a coordinate frame described by a 
transformation T with respect to a reference frame 
due to a linear velocity v and angular velocity co acting 
at the origin of the reference frame and described with 
respect to the reference frame (see Fig. 3). The velocity 
of the frame described by the transformation T is 
given by co X p + v. This velocity may be described 
with respect to the frame described by T by projecting 
it along the n, o, and a axes as follows: 
\ = n • ((co X p)+aO, 
7",, — 
^=o-((wXp) + v), 
rvz = a • ((to X p) + v). 
(75) 
The angular velocity of the frame described by T is 
just co projected along the n, o, and a axes respectively. 
1 wx = n • co, 
7V„ — 
co^ 
o • co, 
(76) 
'coz = a • co. 
Consider now a manipulator revolute joint 0, rotating 
about the /-lth link z axis. Let us consider this to be 
the reference frame with the link described by the A, 
transformation. Then with co = 0,k and v = 0, using 
the above relationship between frames with T = A,, we 
obtain the velocity of link / caused by its joint velocity 
0, as 
'[oc^.-^.os^cj^, 
(77) 
Making use of this general relationship, we can  
determine the Cartesian rates in the /th link coordinate 
frame for each of the six joints: 
'[0 0 00 lO]r0,, 
2[0a20 0 0 l]%, 
3[OOtf3O-lO]r03, 
4[0000 10]r<94, 
5[0000-l 0]%, 
6[0 0 00 0 l]r06. 
(78) 
As joints 2 and 3 are parallel, we expect that use of the 
variable 023 = 02 + ^3 wiH result in a simplification. 
Transforming the velocity due to 02 into link 3 using 
T = A3 in the above relationship, we obtain 
}[S3tf2OC3tf2 + tf3O-lO]r02. 
(79) 
We may thus replace the relationship between rates 02 
and 03 with the simplified expression between rates 02 
40 Computationally Efficient Kinematics 
Table 3. Differential Transformations 
Joint Variable Initial Frame Differential Transformation 
and 6 
U2 
I 
1 
2 
23 
4 
5 
6 
1 
2 
3 
4 
5 
6 
23- 
2[Oa2OOOO]r02, 
3[OOtf3O-lO]r023. 
(80) 
We now proceed to transform each of these  
intermediate frame rates into link 6 rates using the  
transformations shown in Table 3 for T in the relationship 
between rates in different frames. 
Performing the transformations, we obtain the  
columns of the Jacobian 
u52l -s6 o 
^522 
-c6 o 
0 1 
(85) 
The upper-right 3X3 submatrix of the Jacobian is 
identically zero, indicating that there is no coupling 
between orientation and position. This is a  
consequence of the spherical wrist and provides for the  
decoupling of position and orientation. We make use of 
this in the inversion of the Jacobian matrix. 
The evaluation of the Jacobian matrix requires 6 
sine and cosine function calls, 46 multiplications, and 
19 additions. If, however, T6 has been evaluated, then 
only an additional 30 multiplications and 11 additions 
are required to compute the Jacobian. This represents 
almost an order of magnitude reduction in the  
number of arithmetic operations needed to compute the 
Jacobian numerically (Orin and Schrader 1984). 
6[Uludy + U42lU2l4 U2l2d> + U422U2l4 
C/213«3 + ^423^214 ^221 ^222 ^223J "\ » 
6[Uma2 Un2a2 U373a2 0 0 O]T02, 
6[- U4ud4 + U52la3 - U4X2d4 + U522as 
- U4nd4 + C5as - U42X - U422 - £/423]r023, 
6[0 0 0(/521(/522C5]^4, 
6[0 0 0-S6-C60]^5, 
6[0 0000 []%. 
The Jacobian matrix has the form 
G" ,° ]¦ 
LJ21 J22J 
where 
(81) 
(82) 
6. Inverse Jacobian 
The Inverse Jacobian may be written in terms of sub- 
matrices as 
J"> = 
Jn 
-l 
0 
— I-'I I-1 I-1 
«j22«j21«jn j22 
J22 may be inverted symbolically to obtain 
j--^i 
j ">"> ~ 
L t/311 
S6 
u. 
521 
512 
0 
0 
-s, 
5 J 
(86) 
(87) 
J„ = 
^211^3 + ^421^214 Unid2 ~U4ud4 + C/521fl3 
V2x2di + C/422C/2U ^322^2 _ ^412^4 + ^522^3 
^213^3+^423^214 ^323^2 ~ U4l3d4 + C,a3 . 
J21 — 
U22\ 
U222 
t/223 
0 
0 
0 
-tf«l 
— U422 
-u42>] 
(83) 
(84) 
JM is too complicated to invert symbolically, and the 
symbolic inverse would not represent a savings in 
arithmetic operations when compared to the number 
of operations required by the following numeric 
method. Considering the three columns of J n as  
vectors a, b, and c, 
J„ = [»bc]. 
(88) 
Paul and Zhant: 41 
Then its inverse is 
J7/ = 
1 
a • bXc 
bXc 
cXa 
aXb 
(89) 
The inversion of the Jacobian requires an additional 
72 multiplications and 31 additions, assuming that the 
Jacobian matrix is available. The Jacobian needs only 
to be updated as the manipulator changes; it is  
normally computed in the background as the manipulator 
moves. The solution to obtain the joint rates given the 
Cartesian rates and the Jacobian inverse takes only 24 
multiplications and 19 additions. 
tions. These computations are normally performed in 
the background at a rate dependent only on the rate of 
change of the manipulator configuration and do not 
represent any significant computational load to the 
manipulator control computer. The above method 
also generates closed-form matrices, which are  
necessary in many control algorithms. Given the Jacobian 
inverse, then a solution to obtain joint rates only  
requires 24 multiplications and 19 additions, almost half 
the number of any other published method (Holler- 
bach and Sahar 1983; Elgazzar 1985). 
References 
7. Conclusion 
Many manipulators in use today are kinematically 
simple and their kinematics are directly obtainable in 
a systematic manner by the methods outlined in this 
paper. The direct kinematic solution for the Unima- 
tion PUMA 560 robot, typical of these manipulators, 
requires only 34 multiplications, 17 additions, and 12 
transcendental function calls. The inverse kinematic 
solution requires 37 multiplications, 22 additions, and 
14 function calls, making the methods equal or  
superior to any published solutions (Featherstone 1983; 
Hollerbach and Sahar 1983; and Elgazzar 1985). All 
the other methods that come close in computational 
complexity are based on the use of Euler angles to 
specify the orientation of the manipulator with a 
spherical wrist. If the composition operation is needed 
and homogeneous transformations are used, then 
additional arithmetic operations are needed to convert 
to Euler angles before these solutions can be used — in 
which case the solution described above is clearly  
superior. This efficiency is a result of the three-column 
representation of homogeneous transformations and 
the orderly use of the common subexpressions. 
The computation of the Jacobian matrix takes 46 
multiplications, 19 additions, and 6 sine and cosine 
calls. The computation of the inverse Jacobian matrix 
takes an additional 72 multiplications and 31 addi- 
Elgazzar, S. 1985. Efficient kinematic transformations for 
the PUMA 560 robot. IEEE J. Robotics and Automation. 
RA-1 3 (September 1983), 142-151. 
Featherstone, R. 1983 (summer). Position and velocity 
transformations between robot end-effector coordinates 
and joint angles. Robotics Research 2(2):35-45. 
Hartenberg, R. S., and Denavit, J. 1964. Kinematic synthesis 
of linkages. New York: McGraw-Hill. 
Hollerbach, J. M., and Sahar, G. 1983 (winter).  
Wrist-partitioned, inverse kinematic accelerations and manipulator 
dynamics. Robotics Research 2(4):61 -76. 
Orin, D., and Schrader, W. W. 1984. Efficient Jacobian 
determination for robot manipulators. Proc. 1st Symp. of 
Robotics Research. Cambridge: MIT Press. 
Paul, R. P. 1981. Robot manipulators: mathematics,  
programming, and control. Cambridge: MIT Press. 
Paul, R. P., Renaud, M., and Stevenson, C. N. 1984. A 
systematic approach for obtaining the kinematics of  
recursive manipulators based on homogeneous  
transformations. Proc. 1st Symp. of Robotics Research. Cambridge: 
MIT Press. 
Pieper, D. L. 1968. The kinematics of manipulators under 
computer control. AIM-72. Stanford, Calif.: Stanford 
University Artificial Intelligence Laboratory. 
Renaud, M. 1981 (Tokyo, Japan). Geometric and kinematic 
models of a robot manipulator: calculation of the  
Jacobian matrix and its inverse. Proc. 11th ISIR. 
Roberts, L. G. 1965. Homogeneous matrix representation 
and manipulation of n-dimensional constructs. Lincoln 
Laboratory, Massachusetts Institute of Technology,  
Document No. MS1045. 
42 Computationally Efficient Kinematics 
j. m. McCarthy jyua\ Orthogonal 
Matrices in 
Manipulator 
Kinematics 
Abstract 
The angular or linear displacements required at each of the 
joints of a robot manipulator to attain a specified position 
and orientation of its hand are obtained by solving the closure 
equations of the manipulator. These equations express the 
fact that the sequence of coordinate transformations between 
each link of the manipulator from its hand to its base must 
equal the transformation from the hand to the base directly. It 
is well known that the 4 X 4 homogeneous form of the point 
coordinate transformation matrix together with special  
coordinate frames adapted to the structure of a manipulator yield 
a standard form of these coordinate transformation matrices 
known as the Denavit-Hartenberg matrix (Paul 1981). It is 
not so well known that the transformation equations of the 
coordinates of lines in these special coordinate frames may be 
second the rotational freedom is restricted. This fact is 
the basis for the choice of particular coordinate frames 
in the links of the manipulators that enable the  
definition of a standard form of the transformation matrix 
relating consecutive coordinate frames, known as the 
Denavit-Hartenberg matrix. 
The system of linked rigid bodies Bh i= 1, . . . , n 
that make up the manipulator can be reduced to a 
skeleton consisting of the lines forming the axes of the 
cylindric joints and the lines defined by the common 
normals to consecutive pairs of these axes forming the 
rigid links of the manipulator (see Fig. 3). We define 
the coordinate frames for bodies Bt and Bi+l by  
choosing the z-axis of each reference frame along the axis of 
the joint and the x-axis of each frame along the  
common normals of succeeding axes (see Fig. 4). The  
displacement of body Bi+[ relative to B{ is specified by 
the rotation angle 6 of Bt about the line L, coinciding 
with its z-axis and the translation by the amount d 
along this line. The position of L(>1 in the reference 
frame of Bi+l relative to the joint axis L, is given by 
the angle a about the common normal between these 
axes (the x-axis of Bi+,) and the distance / along it. 
The parameters a and / are dimensions of the link 
making up /?,-, whereas the parameters 6 and d are the 
joint variables that prescribe the position of Bi+X  
relative to Bt. The coordinate transformation relating the 
position of Bi+i to Bt is made up of a pair of  
transformations, each of which consists of a rotation about 
and translation along a given line. Such a  
transformation is termed a screw displacement. 
2. The Denavit-Hartenberg Matrix 
The relative position of two rigid bodies is represented 
by the point coordinate transformation between a 
reference frame M attached to the displaced body and 
a reference frame F attached to the base body, given 
used as well (Pennock and Yang 1985). Furthermore, by 
introducing dual numbers, the 6X6 matrices that arise  
collapse into 3X3 orthogonal matrices with dual number  
elements, yielding a dual form of the Denavit-Hartenberg  
matrix. Presented here is an elementary development of these 
results. Also discussed is a dual form oftheJacobian of a 
manipulator. 
1. The Manipulator's Skeleton 
A manipulator is a chain of rigid bodies joined in a 
series by either revolute or prismatic joints (for  
example, see Fig. 1). A revolute joint, or hinge, allows only 
pure rotation about its axis, whereas the prismatic 
joint, or slider, allows only pure translation along its 
line of action. Revolute and prismatic joints may be 
considered special cases of the two-degrees-of-freedom 
cylindric joint (see Fig. 2), where in the first case the 
cylindric joint is restrained from sliding and in the 
McCarthy 43 
Fig. 1. A. Example of two Fig. 2. A. Revolute and 
manipulator designs. B. The prismatic joints joining two 
associated kinematic skele- rigid bodies. B. A cylindric 
tons. joint joining two rigid bodies. 
by the matrix expression 
< 
X 
y 
z 
' +" 
d2 
X 
Y 
Z 
' = 
44 Dual Orthogonal Matrices 
Fig. 3. A manipulator as a Fig. 4. The standard refer- 
sequence of rigid bodies ence frames associated with 
linked by cylindric joints and a consecutive pair ofcylin- 
the associated kinematic dric joints used for the Dena- 
skeleton. vit-Hartenberg matrix. 
also written as 
X = Ax + d. (IB) 
The vectors X and x are the coordinates of a generic 
point in the displaced body measured relative to the 
reference frames F and M respectively. The rotation 
matrix A is orthogonal (its transpose Ar equals its 
inverse A-1) and defines the orientation of M relative 
to F; the displacement vector d defines the position of 
the origin of M relative to F. 
Denavit and Hartenberg (1955), Denavit et al. 
(1965), Uicker (1967), Paul (1981), and others have 
demonstrated the utility of replacing the  
transformation equation given in Eq. (1) by the 4 X 4  
homogeneous transformation equation 
X 
Y 
Z 
? = 
an 
a2l 
«31 
0 
a 12 
a 22 
a 32 
0 
«13 
«23 
a 33 
0 
d\ 
d2 
d, 
1 _ 
< 
r -\ 
X 
y 
z 
L i J 
(2) 
This form of the point coordinate transformation 
simplifies its manipulation by computer. 
The sequence of screw displacements relating the 
point coordinates in £,+ , to those measured in Bt are 
now given by the sequence of 4 X 4 transformations 
f - 
X 
z 
.1- 
? = 
cos 6 - 
sin 9 
0 
0 
which becomes 
' x" 
. Y 
z 
.1, 
cos 6 — sii 
sin 6 cos 
0 
. 0 
-sin0 0 
cos0 0 
0 1 
0 0 
1 0 
0 cos a 
0 sin a 
.0 0 
o" 
0 
d 
1. 
0 
— sin a: 
cos a: 
0 
i 6 cos a sin 6 sin a 
6 cos a — cos 6 sin a 
»in a cos a 
0 
0 
/" 
0 
0 
1_ 
< 
V 
X 
y 
y 
x- 
? 
? 
/cos 0 
/sin0 
1 
< 
j 
X 
y 
.1. 
(3) 
(4) 
This 4X4 matrix is the well-known Denavit-Harten- 
berg matrix. 
3. Line Geometry 
To obtain the analog of the Denavit-Hartenberg  
matrix for transformations of line coordinates, we first 
derive the general form of the line coordinate  
transformation matrix. A line L in space is represented as a 
parameterized set of points by the equation 
L(t) = P + /(Q - P), 
(5) 
where P and Q are any two points on the line. If we 
define E = Q — P, then we have the six dimensional 
Plucker coordinate vector (see Woods 1961) of the line 
L, where 
L = (E, P X E), (6A) 
traditionally written as 
L = (A4, Pi*, Pm, Pi*, Psi» Pn)- 
(6B) 
The symbol X denotes the usual vector cross-product. 
The rigid transformation equation relating the line 
coordinates / of L measured in the reference frame M 
to its coordinates L measured in F is obtained from 
transformation equations relating point coordinate 
vectors p, q and P, Q of points on L measured in M 
and F respectively. From Eq. (1) we have 
Q = Aq + d and P = Ap + d. (7) 
Thus we have 
E = Q - P = A(p - q) - Ae. (8) 
We now compute 
P X E = (Ap + d) X (Ae), (9) 
which yields the relation 
PXE = A(pXe) + DAe, (10) 
where the operation d X has been replaced by matrix 
multiplication by the skew symmetric matrix D,  
obtained from the components of d as 
D = 
0 
d, 
-d2 
~d, 
0 
</. 
d2 
~dx 
0 
(11) 
Finally Eqs. (8) and (10) are assembled into the 6 X 6 
matrix equation relating the coordinates I and L 
McCarthy 45 
( E WA °1(e) 
\PXE/ [DA AjVpXe/ 
(12) 
where 0 denotes the 3 X 3 zero matrix. Equation (12) 
is the transformation equation that relates line  
coordinates measured in the reference frames M and F. 
orthogonal matrix; it is a 3 X 3 matrix with dual  
number elements representing a general line coordinate 
transformation. 
The dual orthogonal matrix associated with the 
screw displacement of 9 about the z-axis and d along 
it—the second matrix term in Eq. (3) — is easily  
obtained as 
4. Dual Orthogonal Matrices 
The 6X6 transformation matrix in Eq. (12) has a 
special form that leads to the introduction of a special 
set of complex numbers (see Yaglom 1968). It is  
possible to show that the set of matrices of the form 
[::]¦ 
(13) 
have the same algebraic properties as the set of  
complex numbers a + eb, where a and b are real numbers 
and the symbol e is manipulated by the rule e2 = 0 
(Rooney 1978). Numbers of the form a + eb, are 
termed dual numbers, and are denoted with a caret 
(-), a = a + eb. Vectors and matrices with dual  
number elements are termed dual vectors and dual  
matrices, respectively (see also Veldkamp 1976; Bottema 
and Roth 1979). 
Equation (12) can now be written in the compact 
form 
where 
and 
E = Ae, 
E = E + eP X E, e = e + ep X e, 
A = A + eDA. 
(16) 
We show that A is orthogonal by direct computation 
ofAAT: 
(A + eDA)(AT + €ATDT) = I + €(D + DT) + €2DDT 
= 1, (17) 
I denotes the 3 X 3 identity matrix. A is termed a dual 
A = 
cos 6 — €d sin 6 — sin 9 — ed cos 6 0 
sin 0 + ed cos 6 cos 0 — ed sin 6 0 
0 0 1 
(18) 
We now introduce the dual angle between two lines as 
the dual number 0 = 0 + ed, where d is the distance 
between the two lines along their common normal 
and 6 is the angle between them about the common 
normal (see Fig. 4). Furthermore we define the sine 
and cosine functions of a dual angle by the expressions 
and 
sin 6 = sin (6 + ed) = sin 6 + ed cos 0, (19A) 
cos 0 = cos (6 + ed) = cos6- ed sin 6. (19B) 
These definitions arise from considering the Taylor 
series expansion of the function/(# + ed) about the 
value 6, which yields 
(14) /(ft =/(0 + «/) =AW + «//'(0) + ^d)2f"{d) + • • • 
= f(6) + edf'(6). (20) 
Using Eq. (19), the dual orthogonal matrix of the screw 
(15) displacement Eq. (18) becomes 
A = 
cos 6 — sin 6 0 
sin 6 cos 6 0 
0 0 1 
(21) 
In the same way the dual orthogonal matrix associated 
with a screw displacement along the x-axis is given by 
1 0 0 
0 cos a — sin d 
0 sin a cos a 
(22) 
46 Dual Orthogonal Matrices 
where the dual angle a = a + el. Thus we obtain the 
dual orthogonal transformation relating the coordinate 
frames in the consecutive links B( and Bi+,, given by 
cos t) — sin u cos a sin tt sin a 
sin 6 cos 6 cos a — cos 6 cos a 
0 sin a cos a 
(23) 
where E = (£,, £2> £3) and e = (£,, e2, e3) are the 
coordinates of a generic line measured in the reference 
frames of Bt and Bi+,, respectively. The 3X3 dual 
matrix in Eq. (23) is the dual form of the Denavit- 
Hartenberg matrix; we denote it by f,-,+1. 
5. The Dual Closure Equations 
Given the required position and orientation of the 
hand of a manipulator,^ can determine the dual 
transformation matrix TFM. Given the structure of the 
manipulator, we can determine the sequence of dual 
matrices TF>1, T, 2, 
T«-1,», T„ M. Thus we have 
the pair of transformation equations relating line  
coordinates measured in M to those measured in F: 
E = TFAye 
(24A) 
and 
E = TF(1T1,2---Tn+1>nf„,A/e. (24B) 
From these relations we obtain the matrix identity 
^f,m = TViT, 2 • • "Tn+lnTnjW. (25) 
Equating the real and dual parts of each of the  
elements of these matrices yields a set of nonlinear  
relations denning the joint parameters 0, and dt required 
to position the hand as desired. Equation (25) is the 
dual closure equation of the manipulator. 
6. The Dual Angular Velocity Vector 
Equation (25) relates the position and orientation of 
the end effector of a manipulator to its joint  
parameters. By considering the dual angular velocity vector 
associated with the dual Denavit-Hartenberg matrix 
(Eq. 23), we obtain a transformation relating the  
velocity of the motion of these joints to the velocity of 
the end effector. This transformation is called the 
Jacobian of the manipulator (see Whitney 1972; Wal- 
dron, Wang, and Bolin 1985). 
In general a skew-symmetric matrix Q is associated 
with any orthogonal matrix function A(/). It is denned 
by the relation 
dX/dt AT = fl 
(26) 
This matrix has the property that QT = — Q (skew 
symmetry), which implies that its diagonal elements 
are zero and the elements above the diagonal are the 
negative of those below the diagonal. In three  
dimensions the matrix Q has three independent components 
that may be assembled into a vector a> called the  
angular velocity vector associated with A(/). The  
components of CI are related to those of a> such that if a> = 
(wx, coy, coz) then 
n = 
0 -a)z 
coz 
-cov 
COy 
0 ~cox 
cor 0 
(27) 
Following this prescription, we obtain the dual matrix 
Cl associated with the dual Denavit-Hartenberg matrix, 
Cl 
0 -dO/dt 0 
dB/dt 0 0 
0 0 0 
(28) 
and the dual angular velocity vector 
(S = dB/dt < 
= dd/dt k, 
(29) 
where dd/dt = 6 + ed (the dot denotes differentiation 
with respect to /) and k is the dual vector representing 
the z-axis (its dual part is 0). The standard reference 
frames used to define the Denavit-Hartenberg matrix 
are such that the dual angular velocity of a link Bi+, 
of the manipulator relative to another Bt consists of an 
McCarthy 47 
angular rotation 6 about and translation d along the 
z-axis (k,) of Bt. 
The dual angular velocity vector cbu+x of £,+,  
relative to Bt is transformed to the base reference frame by 
the equation 
*'/,/+1 — ^VlT, 2 # ' ¦ T,_!j(Oii+l 
(30) 
Using the notation k, for the dual vector representing 
the z-axis of link Bt and K, for its image in the base 
reference frame F, we have 
= d6i/dtKi. (31) 
7. The Dual Jacobian Matrix 
The angular velocity of the end effector ClFM of a 
manipulator is given in terms of the angular velocities 
of each of its links Bt, i' = 1, . . . , n by the relation 
CiFM = CiFl + Ql2+ • -nn_Un + CinM. (32) 
Because^of the special form of the angular velocity 
vectors ft,,+,, we may write this equation as 
&fm = ddx/dt K, + ddi/dt K2 
+ ¦ • - + ddn/dtkn, (33) 
which in turn may be written as the matrix equation 
hFM = [k, k2 • • • Kn)[ddx/dt, S2/dt dejdty. (34) 
For a typical manipulator, n = 6 and [K, K2 • • • K6] 
is a 3 X 6 matrix with dual number elements called 
the dual Jacobian matrix of the manipulator (Gupta 
1985). It is easy to see that the columns of this matrix 
are simply the dual vectors of the lines corresponding 
to the manipulator's joint axes measured in the base 
reference frame. 
Equating the real and dual parts of Eq. (34) and 
introducing the notation ft* and Kf for the dual parts 
of Cl and K/? we form the matrix equation 
W)FM UK* 
K6] 
[000000]" 
[K, . . . K6]. 
(35) 
Twelve unknowns, the real and dual parts of the six 
dual angular velocities, appear in Eq. (35) because the 
single-degree-of-freedom revolute and prismatic joints 
are being modeled in this general case by two-degrees- 
of-freedom cylindric joints. Actually only six of these 
unknowns are non-zero for a six-degrees-of-freedom 
manipulator. The extra parameters introduced in this 
way are constants of the manipulator, so their time 
derivatives are zero. Thus the matrix in Eq. (35)  
becomes 6 X 6 as we eliminate the columns associated 
with nonexistent joint velocities. This matrix is called 
the Jacobian of the manipulator. It relates the  
velocities of the manipulator's joints to the velocity of its 
end effector for any given configuration. 
8. Conclusion 
Using a special dual number algebra, we obtain the 
transformation equations relating line coordinates 
measured in the two reference frames in a form  
identical to a sequence of simple rotations. These  
transformations are used to define the closure equations of a 
manipulator. The special structure of a manipulator as 
a series of linked bodies allows the specialization of 
the general line coordinate transformation matrix to a 
special form termed the dual Denavit-Hartenberg 
matrix. Using this transformation matrix, the angular 
velocity vector of the end effector takes a particularly 
simple form leading to a simple geometric  
interpretation of the Jacobian of the manipulator. This work 
presents the interesting interplay of special geometrical 
considerations and special algebraic structures in an 
important area of application of linear algebra. 
References 
Bottema, O., and Roth, B. 1979. Theoretical kinematics. 
Amsterdam: North Holland Publishing Co. 
48 Dual Orthogonal Matrices 
Denavit, J., and Hartenberg, R. S. 1955. A kinematic  
notation for lower pair mechanisms based on matrices. ASME 
Trans., J. Applied Mechanics 22:215-221. 
Denavit, J., et al. 1965. Velocity, acceleration, and static- 
force analyses of spatial linkages. ASME Trans., J. Applied 
Mechanics 32E(87):903-910. 
Gupta, K. C. 1985 (June). Discussion, ASME Trans., J. 
Mechanisms, Transmissions, and Automation in Design 
107:237-238. 
Hartenberg, R. S., and Denavit, J. 1964. Kinematic synthesis 
of linkages. New York: McGraw-Hill. 
Paul, R. P. 1981. Robot manipulators: mathematics,  
programming, and control. Cambridge: MIT Press. 
Pennock, G. R., and Yang, A. T. 1985 (June). Application 
of dual-number matrices to the inverse kinematics  
problem of robot manipulators. ASME Trans., J. Mechanisms, 
Transmissions, and Automation in Design 107:201-208. 
Rooney, J. 1978. On the three types of complex numbers 
and planar transformations. Environment and Planning, 
Series B 5:89-99. 
Uicker, J. J. Jr. 1967. Dynamic force analysis of spatial 
linkages. ASME Trans., J. Applied Mechanics 34(89):418- 
424. 
Veldkamp, G. R. 1976. On the use of dual numbers, vectors, 
and matrices in instantaneous spatial kinematics.  
Mechanism and Machine Theory 11. Elmsford, N.Y.: Pergamon 
Press, pp. 141-156. 
Waldron K. J., Wang, S. L., and Bolin, S. J. 1985 (June). A 
study of the Jacobian matrix of serial manipulators. 
ASME Trans., J. Mechanisms, Transmissions, and  
Automation in Design 107:230-237. 
Whitney, D. E. 1972. The mathematics of coordinate control 
of prosthetic arms and manipulators. ASME Trans., J. 
Dynamic Systems, Measurement and Control, pp. 303- 
309. 
Woods, F. S. 1961. Higher geometry, an introduction to 
advanced methods in analytic geometry. New York: Dover. 
Yaglom, I. M. 1968. Complex numbers in geometry,  
translated by Eric J. F. Primrose. New York: Academic Press. 
Yang, A. T. 1969. Displacement analysis of spatial five link 
mechanisms using 3X3 matrices with dual number  
elements. ASME Trans., J. Engineering for Industry 9 \: 
152-157. 
McCarthy 49 
F. L. Litvin 
Zhang Yi 
V. Parenti Castelli 
C. Innocenti 
Abstract 
A manipulator is considered as a system of rigid bodies 
interconnected by joints that permit relative motions with 
certain degrees of freedom. Nonlinear equations that relate 
the parameters of relative motions generally do not provide 
unique solutions, and consequently the bodies (links) of the 
mechanical system may form various configurations. 
The authors propose a method for determination of the 
configurations of this mechanical system and associated 
displacement functions that are based on the determination 
of singularities in motion of the mechanical system.  
Application to the execution of prescribed trajectories by the  
Unimation Puma Manipulator is also presented. 
1. Introduction 
Many authors have made contributions to the study of 
the kinematics of manipulators (see References).  
Determination of special link positions was the topic of 
research performed by Sugimoto, Duffy, and Hunt 
(1982) and Litvin and Parenti Castelli (1984; 1985). A 
significant paper on the velocity Jacobian of  
manipulators was presented by Waldron, Wang, and Bolin 
This work received financial support from the Dynamic Systems 
and Control and Computer Integrated Engineering Program (NSF 
Grant MSM-8412983). The participation in this work by V. Parenti 
Castelli and C. Innocenti has been financially supported by a grant 
from the Italian Government. 
50 Singularities, Configurations, and Displacement Functions 
Singularities, 
Configurations, and 
Displacement 
Functions for 
Manipulators 
(1985). The ideas of this paper were successfully  
extended by Gupta (1985). 
The basic problem in the kinematics of  
manipulators is the determination of equations that relate the 
parameters of motion in joints and the parameters of 
the trajectory and the orientation of the end effector. 
The solution of those equations for the joint  
parameters is not unique since the manipulator's links can 
form various configurations when the manipulator  
executes the given trajectory. In developing the software 
for the trajectory execution, we have to be able to 
determine all the potential configurations of the  
manipulator and identify them with special codes. The 
key to the proposed solution for this problem is the  
information on singularities in motion. Singularities in 
motion occur at special link positions where two  
potential configurations coincide with each other. The 
number N of configurations and the number n of 
equations that determine the singularities are related 
as follows: 
N =2". 
The structure of the basic equations to be derived for 
the determination of joint parameters depends on the 
type of singularities in motion. In many cases, those 
equations may be represented in echelon form (i.e., 
one equation for one unknown). 
The idea of singularities in motion has been used in 
previous works by Litvin and Parenti Castelli (1984, 
1985), and Litvin et al. (1985). We now propose an 
improved technique for the determination of special 
link positions. Application for the investigation of the 
Unimation Puma Manipulator is given in Section 6 of 
this paper. 
Fig. 1. Link geometry. 
The proposed approach has the following advantages: 
1. The opportunity to derive directly the system 
matrix, whose rank must be investigated for 
the determination of singularities. 
2. Simplification of the computer program for 
the execution of the prescribed trajectory. This 
program can be presented in two parts: (a) the 
invariable part, which depends on the structure 
of the manipulator only; and (b) the variable 
part, which depends on the parameters of the 
yet-to-be executed trajectory. 
3. The presentation of computational equations 
in an echelon form (one equation in one  
unknown) to simplify the computational  
procedure and avoid false iterations. 
4. The information on the singularities provides 
the knowledge of how to change one  
configuration for another while controlling the angles 
of rotation in the joints. 
2. Coordinate Transformation 
The coordinate transformation is based on the  
application of homogeneous coordinates proposed by Den- 
avit and Hartenberg (1955) and Litvin (1955) and the 
application of standard matrices proposed by Litvin 
(1977). We use the 4 X 4 standard matrices of two 
types: G and M (Litvin 1977), which describe the link 
geometry (Fig. 1) and the relative motion between the 
interconnected links, respectively. We consider that 
two coordinate systems Sjp and S(kj) are rigidly  
connected to a link of number k. The coordinate  
transformation in transition from Ski] to Sj^ is represented by 
Fig. 1. 
z(i) 
(i) 
G</> = 
1 
0 
0 
0 
0 
coscx* 
— sina*. 
0 
0 
sin ak 
cos a*. 
0 
~ak 
0 
0 
1 
(1) 
Here ak and ak are the shortest distance, and the twist 
angle between the axes of two revolute or cylindrical 
pairs with which link k is provided. 
Now consider that two links, k and /, are  
interconnected by a revolute or a cylindrical pair (see Fig. 2). 
Matrix Mjjp represents the coordinate transformation 
in the transition from Sj^ to S}° and is represented by 
M<j» = 
cos 4>lk 
- sin <f>lk 
0 
0 
sin (f)lk 
cos 4>lk 
0 
0 
0 
0 
1 
0 
0 
0 
~sik 
1 
(2) 
Here 4>ik is the angle of rotation of link / with respect 
to link k (angle 4>lk is formed between the x{p—and 
Litvin. Yi. Parenti Castelli, Innoccnti 51 
Fig. 2. Coordinate systems 
used for two interconnected 
links. 
Fig. 3. Schematic of a  
manipulator. 
s<i» s« s«> $o» 
x(kj)—axes and is measured counterclockwise from xkj) 
coordinate systems are rigidly connected to each link 
of the manipulator, but only one coordinate system is 
rigidly connected to end effector 6 and base link 0, the 
coordinate systems S^7) and S^, respectively. The  
origin 0(6j) of coordinate system S(67) is located on the axis 
of the revolute pair that connects links 6 and 5. 
Henceforth, we will consider the trajectory of point 
0(^ instead of the trajectory of point M. We may 
imagine that point 0(67) moves along a spatial curve 
represented in the fixed coordinate system S^. Three 
unit vectors of coordinate axes S^ form a trihedron at 
to x\l) for an observer located on the positive axis z^); ~/A . .. . .. c., ?, , ... 
. I ¦• c a- * 0(J\ and the orientation of the trihedron with respect 
slk is the distance between the origins of coordinate 
systems Sj^ and Sj0 (O^ and Of); and % is measured 
from OW to Of. 
When transforming the projections of a free vector, 
we will use matrices Tkji) and Ljjp instead of Gkji) and 
MJp, respectively. Here 
run = 
1 k 
Ipi) = 
"l 
0 
1.0 
0 0 
cos ak sin ak 
— sin ak cos ak_ 
cos 4>lk sin (f)lk 0 
- 
sin <f)lk cos (f>ik 0 
0 0 1_ 
(3) 
to coordinate system Sf represents the orientation of 
the end effector. We designate by 6 the parameter that 
determines the location of 0^> on the spatial curve to 
be traced out. Three functions—/?,4(0), fi1A{0), and 
/?34(0)—represent in coordinate system Sf the  
instantaneous location of 0(67), the trajectory of point 0^\ 
The orientation of the end effector in Sf may be 
represented as the orientation of the trihedron that is 
formed by the unit vectors of the coordinate axes of 
S^7), i£7), )[J\ and k(6j). The direction cosines of those 
unit vectors may also be given as functions of  
parameter 6. Thus, the trajectory to be executed and the end- 
effector orientation may be represented by the matrix 
Figure 3 shows a manipulator with six degrees of 
freedom, containing six movable links interconnected 
with six revolute pairs. Point M of the end effector 
(link 6) must trace out the prescribed trajectory; the 
orientation of the end effector is also prescribed. Two 
B = 
Pn(0) fiM PM fiiM 
fin(0) MP) MB) PM 
Ai(0) M&) MB) fiM 
0 0 0 1 
(4) 
The sub-matrix 
52 
Singularities. Configurations, and Displacement Functions 
L = 
Pn(0) Pn(6) PM 
Pii(O) &2(0) MS) 
1^(0) 0*10) fiM 
(5) 
represents the direction cosines of the end effector in 
the coordinate system Sj,0. Only three elements of L 
are independent since we consider that the unit vectors 
of the end effector are mutually perpendicular. 
We may derive equations that relate the elements of 
B and the angles of rotation in joints, x,, x2, . . . , 
x6, using the following matrix equation: 
M«('>G</''>MW>GW'>MW> 
G</>Mg> = B. (6) 
For the purposes of symmetry, we represent equation 
(6) as follows: 
G</'>M£{>GU'>M<#G{/'> • • • 
G</)M^) = H01H12H23H34H45H56 (7) 
= B. 
Here 
H/;t = G<^M<f,G</<> = I, 
where I is the unitary matrix. 
Similarly, we represent 
where 
h01hl2h23h34h45h56 = L, 
hlk = iy >Ljp. 
(8) 
Using matrix Eq. (7), we derive twelve equations of 
the following structure: 
Pl4,(0)=fl(Xl>X2>X3> • ¦ • > X6) 
P24(0)= fl(X l > X2 >X3 > • • • > *6) 
PsM = fl(XI , X2, X3> • • • >Xb) 
Pkm(0)=fAXl> X2, X3> . . . , X6) 
(9) 
(10) 
Here k = 1, 2, 3; m = 1, 2, 3; d = 4, 5, 6, . . . ,12. 
Equation system (10) contains nine equations, and 
it may also be derived using matrix Eq. (8). 
3. Motion of the End Effector as a Rigid Body 
A motion of the end effector may be considered as the 
general case of rigid body motion and is represented in 
two components: translational motion with point 0(67), 
and rotational motion about an instantaneous axis of 
rotation that passes through 0%\ The parameters of 
translational motion are dfiu, dfi2A, and dfiM. The 
rotation about the instantaneous axis may be  
represented by vector b, which is directed along the  
instantaneous axis where |b| is the infinitesimally small angle 
of rotation. Vector b may be represented in coordinate 
system S^} by the following skew-symmetric matrix 
(Suh and Radcliffe, 1978): 
b* = 
0 
b, 
l-b2 
~b, 
0 
bx 
b2 
~bx 
0 
(11) 
Here bx,b2, and £3 are the projections of vector b on 
the axes x%\ y^\ and z%\ where 
bx = -(fin dfi„ + fi22 dfa + fix dfi„ 
= fil3dfil2+fi23dfi32+fi3idfi32, 
b2=findfil,+fi2ldfi23 + fi3ldfi33 
= -(pi3dfin+fi23dfi2l+fi33dp3l), 
b, = -(fin dfix2 + fi2l dfi22 + fi3l dfi32) 
=fix2 dfin +fi22 dp2l+p32dfi3l. 
(12) 
It is easy to verify that the skew matrix (Eq. 11) may 
also be represented by the matrix equation 
b' = LTdL, (13) 
where LT is the transpose matrix for matrix Eq. (8). 
Equations (13) and (8) yield 
b5 = {ho,h12 • • • h56)T dihoxhii • ¦ • h^} 
6 
= h56rh457'- • 'hoiry hoi * * \k-iv^k(k+\) ' • h56<&* 
6 
= yhkiT\\_l)kT\\k_l)khkidxk. (14) 
When deriving Eq. (14), we consider that elements 
of matrix h^-!)* are functions of the parameter of  
motion xk, and h^-!^ is the derivative matrix. When 
*-6,h„ = I. 
Litvin. Yi. Parenti Castelli. Innocenti 53 
We may simplify the expressions for the vector of 
infinitesimal angle of rotation, b(x,,x2, . . . ,x6, 
dxx, dx2, ¦ . . , dx6) using the following two  
properties of skew symmetric matrices. 
h(*-i)* *V*-i)* — S — 
0 1 0 
-10 0 
0 0 0 
(19) 
2. The skew matrix S represents vector m given by 
3.1. Statement 1 
LrSL = S*. 
(15) 
Here L is a 3 X 3 orthogonal matrix that describes a 
motion; Lr is the transpose matrix, det L = det 
U = 1, and S is the skew symmetric matrix whose 
elements are expressed in terms of components 
m 
m 
m2 
m3 
(16) 
Equation (15) is based on the consideration that a 
product of matrices LrSL represents a new skew  
matrix S*. 
m = 
0 
0 
-1 
(20) 
3. Equations (14), (15), and (19) yield 
b-2A- 
*6 
k-\ 
0 
0 
-1 
dxL 
(21) 
4. Using Eq. (21), we may derive the following 
system of three equations: 
an dxx + aa dx2 +•••+«« dx6 — bt 
(/= 1, 2, 3). 
(22) 
Here 
3.2. Statement 2 
Consider that matrix S* is expressed in terms of the 
components of vector n given by 
n2 
«3 
(17) 
Then, we can prove that matrix Eq. (15) is equivalent 
to the transformation of the two vectors represented 
by the matrix equation 
n = Lrm. 
(18) 
Statements 1 and 2 may be proven on the basis of the 
general theory of matrices. 
Now, let us simplify Eq. (14) using the following 
expressions: 
1. Using Eq. (3) with / = k— 1 and (f>(k-X)k = xk, 
we get 
a\k 
a2k 
_^3*_ 
= h T 
nk6 
' 0 " 
0 
_-l_ 
(23) 
(*=1,2, . . . ,6). 
4. Singularities in Motion 
Singularities in motion of a manipulator occur at  
certain link positions where the manipulator cannot  
execute the prescribed trajectory and orient the end  
effector with six independent degrees of freedom. At 
these positions, some manipulator links become 
moveable, although the end effector is at rest or  
performs a motion with dependent parameters. 
We propose two alternative solutions for the  
determination of singularities of motion: 
54 Singularities, Configurations, and Displacement Functions 
4.1. Solution 1 
Considering the motion of the end effector as a motion 
of a rigid body, we may represent the six infinitesi- 
mally small parameters of motion by bx, b2, . . . , b6. 
Here: bx, b2, and £3 are the components of vector b of 
rotation about the instantaneous axis of rotation, and 
b4 = dpX4, b5 = dp24, and b6 = dfiM are the infinitesi- 
mally small parameters of translational motion. We 
can derive a system of six linear equations that relate 
the parameters of end-effector motion, bx,b2, . . . , 
b6, with the infinitesimally small angles of rotation 
(translations) in the joints as follows: 
fl/i J>i +aay2 + 
+ a*y6 = bt 
(/=1,2, 
,6). 
(24) 
Here y7 = dxj 0=1,2, . . . ,6). 
The first three equations have already been  
represented by Eq. (22). The other three equations of Eq. 
(24) can be obtained by differentiating Eq. (9). 
Equation (24) is a system of dependent linear  
equations if singularities in motion occur. Thus we  
consider that the parameters of motion bx, 
related as follows: 
b(. are 
b,Z, + b-yZ-y + 
2^2 
+ ha* = 0. 
'6^6 
Here zx, z2, 
z6 are not equal to zero  
simultaneously. It is known from linear algebra that if  
equations of Eq. (24) are dependent, the rank of the matrix 
an al2 
16 
«61 «62 
'66 
(25) 
is r < 6. Thus the key to the solution of the problem 
of singularities is the determination of the rank of the 
system matrix Eq. (25). 
Limiting the discussion to the case where the  
expected rank r is equal to 5, we have to determine the 
conditions under which the determinant of matrix Eq. 
(25) becomes equal to zero. If the determinant may be 
represented as a product of factors, i.e. 
then the singularities in motion occur if Ax = 0 or 
A2 = 0 or ^3 = 0. 
4.2. Solution 2 
Using Eq. (12) and taking into account the  
orthogonality of unit vectors of the coordinate axes of systems 
S^ and S^, we can derive the following system of 
nine equations: 
-px2 dpx3 - p22 dp23 - p32 dfin = bx 
pxxdpx, + p2xdp2, + p,xdp33 = b2 
px>dpn + p2,dp2, + p„dp„ = 0 
Pi,dpx2 + p2,dp22 + p„dp,2 = bx 
Pndpx2-p2xdp22-p,xdp32 = b3 
Pndpx2 + P22dp22 + p,2dp32 = 0 
Pudpu-p2,dp2x-pvdp,x = b2 
Pndpxl+p22dp2x+p32dp3l = b3 
fin dfin+fin dfin+fi* dhi = 0 
(26) 
(27) 
(28) 
We can prove that the three components bx,b2, and 
b3 become equal to zero if three appropriately chosen 
components dpu (k= 1, 2, 3; / = 1, 2, 3) are taken to 
be zero and in addition some inequalities are observed. 
We illustrate this statement with the following example. 
4.2.1. Stepl 
Consider that two elements dfiu that belong to the 
same column are taken to be zero. Assume, for  
instance, that dfix2 = dfi32 — 0. The inequality p22 # 0 is 
also observed. Then, Eq. (27) yields dp22 = 0 and bx — 
63 = 0. 
4.2.2. Step 2 
Now, a third element, dfiu, that lies in another column 
is taken to be zero. For instance, assume that dfi^ = 0. 
Consider Eq. (26), taking into account that bx = 0 and 
dfi^ = 0. The first and third equations of this system 
yield 
A$ — Ax • A2' A-. 
fin dPn + fin dfi23 = 0, fix3 dfiXi + fi23 dfi23 = 0. (29) 
Litvin. Yi. Parenti Castelli, Innocenti 55 
The system of homogeneous Eq. (29) will provide 
non-zero solutions for dpl3 and dp23 if 
A 2 P22 
fill &3 
# 0. (30) 
The second equation of Eq. (26) yields b2 = 0. 
4.2.3. Step 3 
It is easy to verify that Eq. (28) is satisfied with b2 = 
b3 = 0 and provides zero solutions for dftn, dfi2l, and 
dfi3l. This statement is based on the following  
considerations: 
1. Equation (28) with b2 = b3 = 0 represents a 
system of three homogeneous equations in 
three unknowns: dfil{, dp2l, and dfi3l. 
2. The determinant for the system matrix differs 
from zero due to the inequality Eq. (30), and 
Eq. (28) can provide only zero solutions for 
dfiu, dp2i, and dp3l. 
Thus we have proven that Eqs. (26)-(28) provide 
bx — b2 = b3 = 0 with 
dj3l2 = dp32 = dp33 = 0 
(3D 
and inequalities ft22 # 0 and Eq. (30). Equation (31) 
can be used instead of the three linear equations of 
Eq. (22). We may use three other equations that are 
similar to Eq. (31), choosing three other elements dfiu 
from two columns and using the appropriate  
inequalities instead of those derived above. 
5. Computational Procedure 
We need six independent equations for a manipulator 
with six degrees of freedom in order to execute the 
prescribed trajectory and orientation of the gripper. 
These equations must provide functions x({6)€C' 
(i = l, 2 6), where 6 is the trajectory parameter 
and x, is the motion parameter in the joint. Functions 
x,(0) must be determined for all manipulator  
configurations. 
The structure of the desired equations represented by 
^1,^2, • • • ,*6,0) = O (i=l,2 6) (32) 
depends on the structure of the equations of the  
singularities in motion. We have found that the equations 
of singularities may be represented for many types of 
industrial robots as 
«,(*,) = 0 (i*l,2, . . .), 
(33) 
where / is the number of singularities. The derivation 
of Eq. (33) is based on the requirement that the rank of 
the system matrix Eq. (25) is r < 6. 
Knowing that the singularities in motion are  
determined with Eq. (33), we can represent the desired 
computational equations in echelon form as follows: 
</,(*,, 0) = o 
/i2(A",, x2, 6) = y/2{x2) + F2(6, x,) = 0 
H6(x,,x2, . . . ,x6,8) = t//6{x6) 
+ F6(x,,x2, 
= 0 
x5,0) 
(34) 
Equation (34) can be derived by using Eq. (9) and part 
of Eq. (10). The Jacobian for Eq. (34) may be  
represented as a product of sub-Jacobians as follows: 
0(Vl./*2» 
Me) _ ty\ ,„ , dy/2 
D(xx,x2, 
, x6) ax,{Xx) dx2 (A'2) 
dx6 ™' 
(35) 
Consider that there are three singularities in motion 
represented by the equations 
«,(x,) = 0, u2(x2) = 0, w3(a-3) = 0. 
(36) 
Then if Eq. (34) is derived correctly, we must obtain that 
"i(*i) s ^T ^ "2(^2) s ~ (x2), m3(x3) - ^ (x3). 
dx. 
dVi dVi __j ^3 
The sub-Jacobians -—, -—, and -^ must be able to 
dxx dx2 dx3 
change their signs and become equal to zero at link 
positions where singularities occur. The remaining 
three sub-Jacobians cannot change their signs in the 
process of computations. 
56 Singularities, Configurations, and Displacement Functions 
Fig. 4. Scheme of  
computations. 
Matrix B 
6-x, 
V-x 
U~x: 
V-x, 
Equation (34) must cover the solutions for all  
configurations that can be formed by the manipulator 
links. The number of such configurations is N = 2", 
where n is the number of sub-Jacobians that are able 
to change their signs. In the case under discussion, 
N = 8 since n = 3. We may identify the configurations 
of the manipulator if we associate the configuration 
codes with the signs of sub-Jacobians of varied signs. 
, • . <* &W\ dtp? dw% 
Let us designate the signs of -2-1, -r-^, -J-J-, as 
follows: 
oc. 
P2 
dx2 
>0,a2 
< 0, 7l 
dx, dx7 dxz 
*¦<<>, A^3&>o, 
dxx 
dx, 
>0,y3 
dx2 
<¥3 
dx, 
<0. 
We then identify the configurations of links by the 
product otifijyk (i= 1, 2;y = 1,2;/:= 1,2). Figure 4 
also shows the composition of the configurations. 
6. Application to the Unimation Puma 
Manipulator 
6.1. Basic Equations 
The schematic of the manipulator is shown in Fig. 5. 
We use the following standard matrices for the  
coordinate transformation: 
Litvin, Yi, Parenti Castelli. Innocenti 57 
Fig. 5. Schematic of the 
Unimation Puma  
manipulator. 
(}) (0) 
L\,L\ 
M<# 
cos056 sin056 0 0 
— sin 056 cos 056 0 0 
0 0 10 
0 0 0 0. 
Mb»w5» 5' 4> 4 
M<4«> 
«»f»45 sin 045 0 0 
:in 045 cos 045 0 0 
n 0 10 
0 0 1. 
COS 045 
sin 
0 
0 
G«» = 
1 
0 
0 
_0 
0 
0 
-1 
0 
0 
1 
0 
0 
0 
0 
0 
1_ 
G</> 
10 0 0 
0 0 10 
0-100 
0 0 0 1 
58 Singularities. Configurations, and Displacement Functions 
6S IJUOOOUU] '!||3JSR3 IJU3JRJ 'jX 'UIAJH 
9f0 SOD *£0 UIS ("0 + 2I0) UIS 
(9^) 950 UIS s*0 UIS ("0 + 2I0) SOD 
950 UIS g*0 SOD *£0 SOD (£30 + 3,0) U 
v'<pj SOD — 
+ 3,0) UIS = 2££/ 
950 UIS K0 UIS ("0 + 2,0) UIS - 
950 SOD 5*0 UIS (£20 + 2l0) SOD — 
950 SOD s*0 SOD *£0 SOD ("0 + 210) UIS = 1£g/ 
,o0 SOD zlS — 
3I0 SOD 1O0 UIS ZV + 
(«0 + Z'0) UIS 1O0 UIS nS- = *zff 
s*0 UIS K0 UIS 1O0 SOD + 
s*0 SOD (£20 + 2,0) UIS 1O0 UIS + 
5*0 UIS K0 SOD ("0 + 2I0) SOD 1O0 UIS— = £Zff 
950 SOD *£0 SOD lo0 
950 SOD K0 UIS (£20 + Zl<f>) SOD ,o0 
(£fr) 950 UIS 5*0 SOD K0 UIS 1O0 
9S0 UIS 5>0 UIS ("0 + 3I0) UIS 1O0 
'50 UIS s*0 SOD K0 SOD (£20 + 2,0) SOD IO0 
(frfr) 
(£P) 
SOD + 
D0 UIS + 
95', 
950 UIS K0 SOD IO0 SOD — 
9S0 UIS K0 UIS ("0 + 2,0) SOD 1O0 UIS — 
(J p) 950 SOD 5*0 SOD K0 UIS ,o0 SOD + 
950 SOD 5*0 UIS (£20 + 2I0) UIS 1O0 UIS — 
950 SOD 5*0 SOD K0 SOD (£20 + 2I0) SOD ,o0 UIS — 
'£0 SOD (iz<p + 2I0) SOD ,o0 UIS— = xz$ 
(OP) 
,o0 uis 2,y — 
z,0 SOD ,o0 SOD ZV 
(«0 + 2'0) UIS 1O0 SOD " 
f) SOD ,o0 SOD ZV — 
•0) UIS 1O0 SOD *£S = ntf 
(60 
: + 
5*0 UIS *£0 UIS 1O0 UIS 
y*0 SOD ("0 + 2I0) UIS 1O0 SOD — 
'0 UIS *£0 SOD ("0 + 2,0) SOD IO0 SOD = £,j/ 
950 SOD K0 SOD 1O0 UIS + 
950 SOD *£0 UIS ("0 + u(p) SOD 1O0 SOD — 
(8£) 950 UIS s*0 SOD *£0 UIS IO0 UIS + 
950 UIS 5*0 UIS ("0 + u(p) UIS IO0 SOD + 
950 UIS s*0 SOD K0 SOD (£20 + 3,0) SOD IO0 SOD = z\ 
950 UIS K0 SOD 1O0 UIS — 
950 UIS *£0 UIS (£20 + 2I0) SOD ,o0 SOD + 
(l£) 950 SOD 5*0 SOD K0 UIS 1O0 UIS + 
950 SOD 5*0 UIS ("0 + 2I0) UIS 1O0 SOD + 
950 SOD 5*0 SOD K0 SOD (£20 + 2I0) SOD IO0 SOD = uff 
V 
.SMOnOJSB(Ol) 
pun (6) sbg juasDJdaj dm '(9) bg xujbui aqi Suisn 
I 0 0 
0 I 0 
0 0 lo0S0D 
0 0 lo0 u!s 
z\ 
0 
0 
1O0 UIS — 
,o0 SOD 
,0IAT 
10 0 0 
0 0 1- 0 
0100 
0 0 0 1 
10 0 0 
^— I 0 0 
0 0 2I0sod 2,0uis — 
0 0 2,0 u!s U(PS0D 
- ooO 
wM 
~\ 
0 
0 
0 
" I 
0 
0 
0 
I 
0 
0 
0 
I 
0 
0 
I 
0 
0 
ZV- 
0 
0 
"0 SOD 
"0 UIS 
~\ 
0 
0 
0 
0 
0 
*£0 SOD 
*<p 
> UIS 
0 0 
I 0 
0 I 
- 0 0 
0 
0 
£20 UIS 
0" 
0 
0 
I 
"0 SOD 
0 0 
0 I- 
1 0 
0 0 
0 
0 
*£0 UIS 
0" 
0 
0 
I 
-1 
*£0 SOD 
= (;.oO 
= <}fm 
= mO 
= ufm 
Fig. 6. Simulation of  
singularity 1. 
Fig. 7. Simulation of  
singularity 2. 
#,3 = sin (012 + 023) cos 034 sin 045 
+ COS (0,2 + 023) COS 045 
#w = -*34 cos (0i2 + 02s) _ a2 sin 0,2 
6.2. Singularities in Motion 
(47) 
(48) 
Thus singularities occur if any of the three factors in 
A6 becomes equal to zero. 
The three determined singularities in motion may 
be interpreted kinematically as follows: 
1. The first singularity with E = 0 is shown in 
Fig. 6. Point O(60 is located on axis d-d, which 
is parallel to the zj,0 axis. Point Ou) may trace 
out a line on the surface of the cylinder of 
radius sl2, and the parameters of motion dfil4 
and dfi24 become dependent. 
2. The second singularity in motion occurs with 
cos 023 = 0, when axes a-a, b-b, and c-c lie in 
parallel planes (Fig. 7) and the lines of the 
shortest distances between axes a-a and b-b, c-c 
and b-b coincide with each other. Links 3 and 
4 are rigidly connected. Link 2 and the  
assembly of links 3 and 4 are movable at the  
indicated position, while links 1 and 5 and all other 
links of the manipulator are at rest. 
3. The third singularity occurs with sin 045 = 0 
(Fig. 8). At this position, axes a-a and b-b are 
aligned, and links 4 and 5 can be rotated as 
one rigid body while other links are at rest. 
Using the procedure discussed above, we show that 
the determinant of the system matrix Eq. (25), A6, 
equals zero if 
Ag = E cos 023 sin 045 = 0, 
(49) 
6.3. Procedure of Computation 
Using equations of singularities Eq. (49) and basic 
kinematic Eqs. (37)-(48), we represent the  
computational equations as follows: 
where 
E = a2 cos 0,2 + ^34 sin (0,2 + 023) 
= y?,4 cos 0O1 - /?24 sin 0O1. 
6.3.1. Step 1 
^i(0oi, 0) = Pn(0) sin 0o, + fiu(0) cos 0O1 + sl2 
= 0 
(50) 
60 Singularities, Configurations, and Displacement Functions 
Fig. 8. Simulation of  
singularity 3. 
Of-ST) 
Equation (50) is derived from Eqs. (40) and (44) and 
results in two solutions for $01. 
The sub-Jacobian is 
= PM cos <f>0i-p24(6) = E (51) 
The first special link position is determined with 
dy/x 
or with 
= PUG) cos 0O1 - p2M sin 0O1 = E = 0 (52) 
#4 + $4 + s?2 = 0. 
6.3.2. Step 2 
Vl(<t>23) + ^2(001 , 0) = Sin 023 
s\A + al-A2-B2 
2 s*A a 
(53) 
34 "2 
0 
Here 
A = 0M cos 0oi " fiuiW sin 0O1, B = fi»{6). (54) 
Equation (53) is derived from Eqs. (40), (44), and (48) 
and provides two solutions for $23. 
The sub-Jacobian is 
The second special link position is determined with 
(023) = C0S 023 = 0. 
d\fj2 
<kf> 
23 
6.3.3. Step 3 
^3(0.2) + ^(001, 023,0) = tan ^p 
A(A -D) + B(B + C) 
BD + AC 
= 0, -7T<012<7r, (56) 
where 
A = pl4(G) cos 0O1 - fiu(8) sin 0O1, B = &4(0), 
C = sM cos 023, D = .S34 sin $23 — a2. (57) 
Equation (56) is derived from Eqs. (40), (44), and (48) 
and provides one solution for 012. 
The sub-Jacobian is 
(012) = 
1 
d0 
12 
2cos^ 
>0, -n<(f)l2<7t. (58) 
6.3.4. Step 4 
^(045) + ^5(001, 012, 023, &) = "COS </>45 
+ (F cos ix — M sin //) 
= 0, (59) 
where 
M = PM cos 0O1 - p2i(6) sin 0o,, (60) 
^ = 012 + 023- 
Equation (59) is derived from Eqs. (39), (43), and (47) 
and provides two solutions for $45 with given values of 
0oi, 0i2, 023, PM, and /?33(0). 
The sub-Jacobian is 
<¥2 
(902: 
(023) = COS 0: 
23 
(55) 
<¥4 
(9045 
(045) = sin 0, 
'45' 
(6i; 
Litvin. Yi, Parenti Castclli. Innoccnti 61 
The third special link position is determined with 
The sub-Jacobian is 
50 
(045) = sin 045 = 0. 
45 
(62) 
5^6 
5056 
(056) = 
2cos^ 
>0, -7r<056<7r. (68) 
6.3.5. Step 5 
V^u) + F$(<t)0l,(t>l2, 023, 045, 6) = tan -y 
G sin 04j cos n 
sin 045 (M + sin fi cos 045) 
= 0, 
where 
G = £13(0) sin 0O1 + &3(0) cos 0O1 
IJ- = 012 + 023 
A/ = £,3(0) cos 0o, - p2s(0) sin 0OI 
(64) 
Equation (63) is derived from Eqs. (39) and (43) and 
provides one solution for 034 with given values of 0Oi 
0,2,023,A3(0Xand&3(0). 
The sub-Jacobian is 
5^5 
5034 
(034) 
1 
2 cos 
2 034 
>0, -7T<034<7r. (65) 
Equations (50), (53), (56), (59), (63), and (66) represent 
a system of six equations in echelon form in six  
unknowns (0o,, 023, 0i2? 045, 034, 056)- we derived 
these equations using eight equations from the twelve 
basic equations (39)-(48). The Jacobian of Eqs. (50), 
(63) (53), (56), (59), (63), and (66) is 
_ dyrx di//2 5y/3 dy/4 5y/5 dy/6 
6 50OI 5023 50,2 5045 5034 5056 
(69) 
Only three of the sub-Jacobians 
5^6 
5^3 5y/5 
, and 
50 
50i2' 5034: 
have a constant sign; the remaining sub-Jaco- 
56 
bians can be positive as well as negative. Equations 
(50), (53), (56), (59), (63), and (66) may provide eight 
solutions that determine eight configurations of the 
manipulator's links. These configurations may be 
identified with a combination of signs of the  
sub-Jacobians. 
6.3.6. Step 6 
y/6(056) + F5{<t>l2, 023, 0,4, 045, 6) = tan ^£ 
where 
L(L + R) + N(N - S) 
N ¦ R + L ¦ S 
= 0, - n < 056 < n, (66) 
L = sin (012 + 023) sin 034, 
tf = /?32(0),S = &,(#) 
N = sin (0,2 + 023) cos 0M cos 045 
-cos(0,2 + 023)sin045. 
(67) 
Equation (66) is derived from Eqs. (45) and (46) and 
provides one solution for 056 with given values for 
012, 023, </>34, 045, PlM *nd A,(0). 
7. Conclusion 
We have proposed a new technique for the  
determination of singularities in motion of manipulators and 
discussed how this technique can be used for the  
determination of the link displacement functions. The 
proposed approach (1) provides the direct derivation of 
the system matrix for six homogeneous equations that 
determine the singularities, (2) identifies all potential 
configurations of the manipulator, and (3) simplifies 
the computational procedure that covers the solutions 
for all configurations. 
The proposed technique has been applied for the 
Unimation Puma Manipulator. It was proven that this 
manipulator can have eight configurations. The  
computational equations have been presented in the  
echelon form to simplify the procedure of computations. 
62 
Singularities, Configurations, and Displacement Functions 
References 
Denavit, J., and Hartenberg, R. S. 1955. A kinematic  
notation for lower pair mechanisms based on matrices. J. 
Applied Mechanics. Trans. ASME11 (June):215-221. 
Duffy, J. 1980. Analysis of mechanisms and robot  
manipulators. New York: Wiley. 
Engelberger, J. F. 1980. Robotics in practice: management 
and applications of industrial robots. London, Amsterdam: 
Kogan Page in association with Averbury Publishing 
Company. 
Gupta, K. C. 1981. A note on position analysis of  
manipulators. Mechanism and Machine Theory 19(l):5-8. 
Gupta, K. C. 1985. Discussion for ASME paper 84-DET- 
109. J. Mechanisms, Transmissions and Automation in 
Design. Trans. ASME 107(2): 142-143. 
Litvin, F. L., 1955 (Leningrad). Application of matrices and 
dual number calculations for analysis of spatial gearings. 
Trudy LPI. Proc. Leningrad Polytechnical Institute 
182:12-27. 
Litvin, F. L. 1976. (Sophia, Bulgaria). Determination and 
analysis of link positions of a spatial linkage. J. Theoretical 
and Applied Mechanics 7( 1): 18 - 24. 
Litvin, F. L. 1977. Determination and analysis of link  
position functions of a spatial linkage. J. Theoretical and 
Applied Mechanics, 8(3). 
Litvin, F. L. 1980. Application of theorem of implicit  
function system existence for analysis and synthesis of  
linkages. Mechanism and Machine Theory, 15(2): 115-125. 
Litvin, F. L., and Parenti Castelli, V. 1984 (Atlanta). Robot's 
manipulators: simulation and identification of  
configurations, execution of prescribed trajectories. Proc. IEEE Int. 
Conf. on Robotics: 34-44. 
Litvin, F. L., and Parenti Castelli, V. 1985 (June).  
Configurations of robot's manipulators and their identification, 
and the execution of prescribed trajectories. Part 1: basic 
concepts./ Mechanisms, Transmissions and Automation 
in Design. Trans. ASME 107(2): 170- 178. 
Litvin, F. L., et al. 1985. Configurations of robot's  
manipulators and their identification, and the execution of  
prescribed trajectories. Part 2: investigations of manipulators 
having five, seven and eight degrees of freedom. J.  
Mechanisms, Transmissions and Automation in Design. Trans. 
ASMEl01(2):ll9-m. 
Mohamed, M. G., and Duffy, J. 1985. A direct  
determination on the instantaneous kinematics of fully parallel 
robot manipulators. J. Mechanisms, Transmissions and 
Automation in Design. Trans. ASME 107(2):226-229. 
Paul, R. P. 1981. Robot manipulators—mathematics,  
programming and control. Cambridge: MIT Press. 
Pieper, D. L., and Roth, B. 1969. The kinematics of  
manipulators under computer control. Proc. 2nd Int. Congress 
on the Theory of Machines and Mechanisms 2:159-168. 
Sheth, P. N., and Uicker, J. J. 1971. A generalized symbolic 
notation for mechanisms. J. of Engineering for Industry. 
Trans. ASME 93:102- 112. 
Sugimoto, K., Duffy, J., and Hunt, K. H. 1982. Special 
configurations of spatial mechanisms and robot arms. 
Mechanism and Machine Theory 17(2): 119-132. 
Suh, C, and Radcliffe, C. W. 1978. Kinematics and  
mechanism design. New York: Wiley. 
Tsai, Y. C, and Soni, A. H. 1981. Accessible region and 
synthesis of robot arms. J. Mechanical Design. Trans. 
/4W£103(4):803-811. 
Waldron, K. J., 1982. Geometrically based manipulator rate 
control algorithms. Mechanism and Machine Theory 
117(6):379-385. 
Waldron, K. J., Wang, S. L., and Bolin, S. J. 1985. A study 
of the Jacobian matrix of serial manipulators. J.  
Mechanisms, Transmissions and Automation in Design. Trans. 
ASME 107(2):230-237. 
Litvin, Yi, Parenti Castelli, Innoeenti 63 
Z. C. Lai 
D. C. H. Yang 
Abstract 
This paper presents a new method for identifying conditions 
governing all singular configurations of simple six-link  
manipulators whose inverse kinematic position problems have 
closed-form solutions. The method is developed based on the 
concepts of service sphere, free service region, and dextrous 
wrist. For a simple six-link manipulator, we identify its 
singular state with finite internal degrees of freedom by using 
the conditions that cause the manipulator's inverse solutions 
to be indeterminate. Meanwhile its singular state with  
infinitesimal internal degrees of freedom can be identified by 
examining the determinant of the Jacobian of the first three 
links. This simple and straightforward method is illustrated 
by three examples. 
1. Introduction 
When a manipulator is singular (degenerate), it loses 
one or more degrees of freedom and becomes difficult 
to control. This is because the manipulator's Jacobian 
becomes singular, and a finite Cartesian motion rate 
may correspond to an infinite joint motion rate.  
Consequently the manipulator may be immovable in  
certain directions even after very large joint torques are 
applied. Moreover, when a robot is singular with  
respect to a given hand position and orientation, it may 
have an infinite number of solutions for its inverse 
kinematic position problem. This situation will impair 
a robot's trajectory execution. It is important, there- 
The authors are grateful for research support from both the National 
Science Foundation through grant MEA-83-07045 and the Alcoa 
Foundation through an unrestricted grant to UCLA. 
64 A New Method for the Singularity Analysis 
A New Method for the 
Singularity Analysis of 
Simple Six-link 
Manipulators 
fore, to understand the singularity problem of robotic 
manipulators. 
Three fundamental questions need to be answered 
concerning the singularity of a robotic manipulator: 
1. Is the manipulator configuration in fact 
singular? 
2. What are all the possible singular  
configurations of the robot's structure? 
3. What are all the orientations of a given hand 
position causing the robot's singularity? 
Paul (1979) examined the determinant of the  
Jacobian (velocity matrix) to determine whether a  
configuration of a closed kinematic chain is singular. Sugi- 
moto and Duffy (1981) proved that a robot is in a 
singular state when its hand is at the boundary of its 
workspace. Based on this concept, they could then 
identify the extreme distances reached by a robot hand 
(Sugimoto and Duffy 1980). Later Sugimoto, Duffy, 
and Hunt (1982) successfully applied screw theory in 
checking whether a given manipulator's configuration 
is singular. 
To answer the singularity problem posed in the 
second question, the only approach used to date is to 
find conditions that satisfy the equation det(J) = 0, 
where det(J) represents the determinant of a  
manipulator's Jacobian. Gorla (1981) adopted this approach 
to robots with simple geometries and derived  
manipulator Jacobians directly from the relationship between 
the manipulator's Cartesian coordinates and joint 
coordinates. This method was also used by Litvin and 
Parenti Castelli (1985) in a later study. In general, this 
method is cumbersome due to the difficulties in  
formulating det( J) analytically. Paul and Stevenson 
(1983) and Waldron, Wang, and Bolin (1985)  
developed two rather similar approaches that formulate a 
manipulator's Jacobian with an appropriate  
transformation of the base frame. This method can be applied 
Fig. 1. Service sphere of 
point P. 
Fig. 2. An illustration of 
constant Oj curves. 
to manipulators with parallel and/or concurrent joint 
axes. For robots with a simple geometry, this approach 
will significantly simplify the formulation of det(J). 
Based on the concepts developed previously (Lai 
and Yang 1984), this paper uses an alternative  
approach to identify all the singular states of simple six- 
link manipulators. Here the term simple robot refers 
to a robot whose inverse kinematic problem has 
closed-form solutions. It is obvious that to find all the 
possible singular configurations for a given  
manipulator structure, no motion restrictions should be  
imposed on any of the manipulator's joints. Therefore, 
in this investigation, we assume that all joints have 
unlimited motion. 
2. Background 
A sphere called the service sphere (SS(P)) can be  
constructed around a point P in a manipulator's  
workspace by using point P as the center and the hand size 
of the manipulator as radius. As shown in Fig. 1, 
whenever the manipulator's hand reaches point P, the 
position of its sixth joint (76) must be on this sphere. 
On the SS(P), a point that corresponds to a solution for 
the manipulator to access point P is called a service 
point. A region on a service sphere containing only 
service points is called a service region; if the location 
of the manipulator's J6 can move freely within an 
entire service region while keeping its hand in contact 
with the accessed point, this region is called a free 
service region (FSR). All the robot's configurations 
corresponding to a given FSR are said to have the 
same polarity (Yang and Lai 1985). 
When the last link (link 6) of a six-link manipulator 
has both common normal and twist angle equal to 
zero, i.e., the axis of the sixth joint is colinear with the 
hand orientation, the locus of J6 on a service region 
has two degrees of freedom (d.o.f.). This result can be 
calculated by using the Kutzbach criterion and is 
given in Lai and Yang (1984). The d.o.f. of the locus 
of J6 on a service sphere will be reduced to one, if one 
joint, say joint /, is kept fixed. In other words, if the 
angle of joint / is kept constant, the locus of J6 on a 
service sphere will become a curve, as shown in Fig. 2. 
This curve is called a constant t), curve. 
If a manipulator is singular and if the location of J6 
is at point A on the service sphere, then point A is 
called a singular point. It is known that when a  
manipulator is singular, it loses independent constraints. 
Physically, this means that at least one of its d.o.f. is 
so changed that it will not affect the manipulator's 
hand position and orientation anymore. This type of 
Lai and Yang 65 
d.o.f., called the internal d.o.f., contrasts with the  
original functional d.o.f. that affects the manipulator's 
hand position and orientation (Lai and Yang 1984). 
Furthermore, a robot's singular states can be classified 
into two types: (1) a singular state with finite internal 
d.o.f. and (2) a singular state with infinitesimal internal 
d.o.f. When a robot is in a singular state with finite 
internal d.o.f, there exist some joints, say joints i and 
j, that are able to move in coordination with the  
singularity held and the hand position and orientation 
fixed. In this case, the corresponding singular point on 
the service sphere is called a singular point ofdjj. 
When a robot is in a singular state with infinitesimal 
internal d.o.f, the determinant of the Jacobian is also 
zero. However, no joint can move freely with the hand 
position and orientation fixed (Lai and Yang 1984). 
Based on these concepts, some useful results  
regarding a six-link manipulator's dexterity and singularity 
have been obtained (Lai and Yang 1984; Yang and 
Lai 1985) and are summarized in the following  
statements: 
Statement /. In a free service region, a constant t), 
curve will terminate either at the boundary of this 
FSR or at the singular point of t)0. 
Statement 2: In a free service region, if two constant 
i), curves intersect, this intersection is a singular 
point of i)ik. 
Statement 3: In an FSR, a singular point of dt]  
contains all constant t), values (i.e., the intersection of 
all constant t), curves) that exist in this FSR. 
Statement 4: If a boundary point of an FSR is 
caused by the dimensional constraint (not by the 
rotational limits of joints), then this boundary 
point is a singular point with infinitesimal d.o.f. 
These four statements are needed in the formulas 
that follow for identifying all singular states of simple 
six-link manipulators. 
3. Identifying Singularity on a Service Sphere 
As mentioned previously, when a six-link manipulator 
is singular, it loses at least one of its functional d.o.f. It 
is also known that a constant t), curve on a service 
sphere has only one d.o.f. During singularity, a  
constant 0, curve will terminate, i.e., the curve no longer 
has a functional d.o.f. and will not be able to extend 
further. From Statement 1, it is known that this  
position of termination has to be either a singular point of 
i)ij or a boundary point of an FSR. This shows that for 
a manipulator to be singular, a boundary point of an 
FSR and singular points of t)/7 on a service sphere are 
necessary locations of J6. From the definition of a 
singular point of dtj and Statement 4, it is known that 
the boundary point and singular point of i)u are also 
sufficient conditions for a manipulator to be singular. 
Therefore, we can conclude that a six-link  
manipulator with all joints unlimited is in a singular state if and 
only if its J6 is at either the boundary of an FSR or the 
singular point of t)/y. 
4. Conditions for a Singular State with Finite 
Internal D.o.F. 
From Statement 3, it is known that a singular point of 
i)ij contains all t), values (and t)7 values too) existing in 
the corresponding FSR. This means that at this point 
the value of t), is not unique. For manipulators whose 
inverse kinematic solutions can be formulated in 
closed form, this type of singularity can easily be  
identified by checking these closed-form solutions. 
For example, the inverse kinematic solution of angle 
/ of a simple six-link manipulator may be stated as: 
i),- = tan-1 [P(xH,yH,zH,4),Q,ii/)/{Q{xH,yH,zH,<j),d,iij)l 
(1) 
where (xH, yH, zH) and ((f), 6, y/) represent a robot's 
hand position and orientation respectively. It is clear 
that the following criterion can be given: 
Criterion 1: The condition that simultaneously 
makes both P and Q vanish in Eq. (1) will not 
allow t), to be unique and will consequently put 
the robot in a singular state with finite internal 
d.o.f. 
5. Definitions of Dextrous Wrist and Limited 
Wrist 
Statement 4 says that a singular state with infinitesimal 
internal d.o.f. associates with a boundary point of an 
66 A New Method for the Singularity Analysis 
FSR. In order to identify the boundary of the FSR, we 
need to define the dextrous wrist. First we introduce 
two symbols, Wx(4) and 04(H), where Wx{4)  
represents the workspace of J4 when joints 1 -3 are free to 
rotate and 04(H) denotes a set of hand orientations 
(or the orientation vectors of the hand axis) when 
joints 4-6 are free to rotate. 
For a simple robot, the closed-form solution of the 
inverse kinematic problem is possible. The solution of 
the last three joint angles can be eventually expressed 
in terms of the first three joint angles and the hand 
orientations. Let t)7 represent the 3-tuple of (t),, t)2, i>3) 
and i)n represent (t)4, t)5, t)6). Then their interrelations 
with respect to the inverse kinematic solutions can be 
expressed as 
i>/7 = F(i>7,<M,^). (2) 
If for any given set of 0, (i.e., for any fixed X4Y4Z4 
frame) i)„ exists for all hand orientations (i.e., d„ exists 
for any combination of 0, 9, y/ values), then the  
structure of link 4 to link 6 is a dextrous wrist. Otherwise, 
it is a limited wrist. 
6. Conditions for a Singular State with 
Infinitesimal Internal D.o.F. 
6.1. Simple Manipulators with Dextrous Wrists 
When J6 of a robot is in an FSR, there is a  
corresponding solution set, t)7 and i)77, for the robot's  
inverse kinematic problem. Yet when J6 is outside the 
FSR, there is no inverse kinematic solution with the 
same polarity, that is, at least one of the solutions of i)7 
or i)77 does not exist. If a robot has a dextrous wrist, 
that is, 04(H) contains all orientation vectors, its i)77 
should exist for all hand orientations. Therefore, the 
nonexistence of the inverse kinematic solution of t)j 
must be the reason that J6 is on the boundary of an 
FSR. This very condition also describes the boundary 
of Wx{4), including the boundaries of voids and holes 
within Wx{4). Therefore we can establish a second 
criterion: 
Criterion 2: For a simple robot with a dextrous wrist, 
the conditions that cause this manipulator to be 
in a singular state with infinitesimal internal d.o.f. 
(i.e., its J6 is at the boundary of an FSR) are  
described by the boundary of its Wx(4). 
6.2. Simple Manipulators with Limited Wrists 
If there is no inverse kinematic solution for a simple 
manipulator with a limited wrist, it is possible that i)7 
and/or i)77 have no solution. If this is the case, the 
boundary of the FSR should be described by  
conditions that give either the boundary of Wx{4) or the 
boundary of 04(H). Paul and Stevenson (1983) found 
that for a reasonable design, e.g., a4 =£ 0 and a5 =£ 0, 
where at denotes the twist angle of joint / + 1 with 
respect to joint /, the only condition that describes the 
boundary of04(H) is sin i)5 = 0: Therefore the third 
criterion can be made as follows: 
Criterion 3: For a simple manipulator with a limited 
wrist, either the boundary of W\(4) or sin i)5 = 0 
describes the condition for this manipulator being 
in a singular state with infinitesimal internal d.o.f. 
6.3. Governing Equations of the Boundary of 
Wx{4) 
Let (x4, y4, z4) represent the position of 7,(4) with 
respect to the base frame. This position can be  
expressed as 
*4=/l0>l. l>2»l>3>. 
.V4=/2«>1,*>2,*U (3) 
Z4=Ml)x,l)2,l)i). 
Taking the differential change of Eq. (3) gives 
dx4 
dy4 
_ dz4 _ 
= G 
' di)x~ 
di)2 
_^3_ 
where G is a 3 X 3 matrix and G^ = dfjddj. The 
boundary of ^(4) is described by det(G) = 0, where 
det(G) represents the determinant of the matrix G in 
Eq. (4). 
Lai and Yanti 67 
Fig. 3. A simple robot with 
an Euler-angle wrist. 
7. Algorithm and Examples 
7.1. An Algorithm 
Based on the preceding discussion, we can now present 
a simple algorithm for identifying the governing  
equations of all singular states of simple six-link  
manipulators: 
1. Find the conditions that make the closed-form 
inverse kinematic solution indeterminate  
(singularity with finite internal d.o.f.). 
2. Solve equation det(G) = 0, where G is the 
3X3 matrix given in Eq. (4) (singularity with 
infinitesimal internal d.o.f.). 
3. Add the condition sin i)5 = 0 for manipulators 
having limited wrist (singularity with  
infinitesimal internal d.o.f.). 
7.2. Examples 
We give three examples (one in detail) to illustrate the 
concept and the algorithm presented in this paper. 
The first example is on a PUMA-type structure.  
Because results from previous studies are available for the 
PUMA-type manipulator (Paul and Stevenson, 1983; 
Litvin and Parenti Castelli, 1985; Waldron, Wang, 
and Bolin, 1985), this example can be used to check 
the method described here. The second example is on 
a T3 structure with no concurrent last three joint axes, 
and the third example is on the so-called "Stanford 
Arm" with a prismatic joint. 
7.2.1. Example I: PVMA-Type Robot —A Robot with 
an Euler-Angle Wrist 
The design parameters of this manipulator (as shown 
in Fig. 3) are ax = 0, a2 # 0, a3 = 0, a4 — 0, a5 =£ 0, 
a6 *(),/>,# 0, b2 = 0, b3 * 0, bA = b5 = b6 = 0, 
dx=d2 = 0, a, = 90°, a2 = 0' 
a, 
a4 = -90°, 
a5 = 90°, a6 = 0°, where at and bt are the common 
normal and axial offset of joint / + 1 with respect to 
joint /, respectively. 
M X3 
0—Y3 
x2 
a 
r-& 
Assume that the transformation matrix of the 
robot's hand, T6, with respect to the base frame is 
68 A New Method for the Singularity Analysis 
T.= 
% m% ng yH 
1% mg n% zH 
0 0 0 1 
(5) 
e12 = m^sx - m2Hcx, 
£>23 = ngsx - r$cx, 
The closed-form solution of the inverse kinematic 
problem of this manipulator type is given as: 
t), =tan-1 xjy4, (6) 
i>3 = ± cos"1 ((r* + d}- a\ - b\)l{2a2bj\ (7) 
02 = tan"1 ((-r4^3 + (a2 + b^)d4)l 
{dAb& + (a2 + b,c,)r4)\ (8) 
t)4 = tan"1 (e2s/en), 
t)5 = tan"1 ((c4eX3 + s4e23)/e33), and 
t)6 = tan"1 ((-J4e„ + C4<?22)/(-*4*I2 + ^22)), 
where 
*4 = xH - (b5 + b6)n? 
= cos 0j(a2 cos i)2 + b3 sin (i)2 + t)3)), 
y* = yH- (b5 + b6)n% 
— sin i)x(a2 c°s d2 + ^3 sm (^2 + ^3))* 
z4 = zH-(b5 + b6)n% 
= a2 sm ^2 — by cos (i)2 + t)3) + £, 
rl = x24 + y\, 
d4 = z4-bx, 
exx = /"(c,c2c3 - c,j2j3) + l%(sxc2cy - sxs2s3) 
~ 1"(S2C3 + C2J3), 
ex2 = mftc^Ca - c,^3) + mfCs^Cj - j,^) 
- m${s2c3 + c2<s3), 
^13 = n^(cxc2c3 - cxs2s3) + n^(sxc2c3 - sxs2sj 
- n?(s2Ci + c2s3), 
e2x = l?sx-lH2cx, 
(9) 
(10) 
(11) 
(12) 
(13) 
(14) 
(15) 
(16) 
+ n?(s2s3 + c2c3), 
and ct and j,- are the abbreviations of cos t), and sin t), 
respectively. 
From Eq. (6), we find i)x is indeterminate if x4 = 
y4 = 0. From Eqs. (9) — (11), it is known that when i)x 
is indeterminate, 1)4,1)5, and i)6 are also indeterminate. 
In other words, when the center of joint 4 is at the Z, 
axis (x4 = y4 = 0), joints 1, 4, 5, and 6 can rotate  
coordinate^ with one internal d.o.f. while the hand  
position and orientation are kept fixed. From Eqs. (12) 
and (13), we can find that the condition a2 cos i)2 + 
63 sin (i)2 + 1)3) = 0 will cause x4 = y4 = 0. 
From Eq. (8), it is clear that when dA = r4 = 0, i)2 is 
indeterminate. Consequently, 1)4,1)5, and i)6 become 
indeterminate, as shown in Eqs. (9)-(11). This means 
that when joint 4 folds back to the position of joint 2 
(r4 = d4 = 0), joints 2, 4, 5, and 6 can rotate in  
coordination with one internal d.o.f. From Eqs. (12)-(16), it 
can be found that two conditions—a2 cos i>2 + 
£3 sin (i)2 + 1)3) = 0 and a2 sin i)2 — b3 cos (i)2 + 
t)3) = 0—will cause d4 = r4 = 0. We note that 
a2 cos i)2 + by sin (i)2 + t)3) = 0 also causes joint 1 to 
become indeterminate. Therefore, when d4 = r4 = 0, 
the robot is singular with two finite internal d.o.f. 
In addition, Eq. (9) implies that when e2i = ex3 = 0, 
1)4 is indeterminate. Referring to Eq. (10), when exi = 
e23 = 0, we have sin i)5 = 0. This shows that sin i)5 = 0 
is a necessary condition for i)4 being indeterminate. 
The next step is to prove that this condition 
(sin 1)5 = 0) is also sufficient. We first assume that 
when sin i)5 = 0, i)4 is not indeterminate. In Eq. (10), 
sin t)5 = 0 implies c4^13 + 54^23 = 0, i.e., tan i)4 = — en/ 
e23 (i)4 is assumed to be determinate). Multiplying 
tan i)4 = —eXi/e23 by Eq. (9), we obtain tan21)4 = — 1. 
This is an unreasonable result. Therefore sin i)5 = 0 is 
also a sufficient condition for i)4 being indeterminate. 
From Eq. (11), we can conclude that when sin i)5 = 0, 
joints 4 and 6 can rotate in coordination with one 
finite internal d.o.f. 
As mentioned earlier in this paper, singularity with 
infinitesimal internal d.o.f. is described by the bound- 
Lai and Yang 69 
Fig. 4. A simple robot with a 
roll-pitch-yaw wrist. 
h 
x2 
r® ^z 
W 
•x, 
—7-rrr 
ary of W,(4). From Eqs. (12)-(14), the corresponding 
3X3 Jacobian matrix of the first three links can be 
derived as: 
gularity with finite internal d.o.f. for a PUMA-type 
robot.) 
In summary, for PUMA-type manipulators, the 
governing equations for singularity are: (1) sin i>5 = 0, 
(2) a2 cos i)2 + 63 sin (i)2 + t>3) = 0, and (3) cos i>3 = 0. 
These results are the same as those obtained  
previously by Paul and Stevenson (1983), Litvin and 
Parenti Castelli (1985) and Waldron, Wang, and Bolin 
(1985). 
7.2.2. Example 2: T* type Robot—A Manipulator 
with a Roll-Pitch-Yaw Wrist 
The design parameters of this manipulator (as shown 
in Fig. 4) are given as follows: ax — 0, a2 # 0, a3 =£ 0, 
a4 * 0, a5 = a6 = bx = b2 = 63 = bA = 0, b5 *0,b6 = 0, 
a, = 90°, a2 = 0°, a3 = 90°, a4 = -90°, a5 = 90°, 
«6 = 0°. 
The closed-form solutions of this robot's inverse 
kinematic problems are given as: 
O^tan-'x,/^, (17) 
1)234 = tan"1 K/(c,< + *,/#)), (18) 
G = 
sin i)i(a2 cos i)2 4- by sin (i>2 + *)3)) 
cos i)i(a2 cos d2 + 63 sin (i)2 4- t)3)) 
0 
— cos i),(fl2 sin i)2 — by cos (i>2 4- t)3)) b3 cos i)x cos (i>2 4-1>3) 
— sin i)i(a2 sin t)2 — £3 cos (i)2 4- t)3)) 63 sin 0, cos (i)2 4- i>3) 
a2 cos i>2 4- by sin (t)2 + t)3) b2 sin (t)2 4- i>3) 
The necessary conditions (not yet sufficient) describing 
the boundary of W,(4) can be found by solving 
det(G) = 0. The solution of det(G) = 0 are: a2 cos i)2 + 
by sin (i)2 4- 1)3) = 0 and cos i>3 = 0. It is easy to see 
that only cos i>3 = 0, which represents a full extension 
of link 3, corresponds to the boundary of W{(4). Also, 
Eqs. (9)-(l 1) show that the solution of t)4, i)5, and i)6 
(i)n) always exists for any orientation and position in 
T6. This implies that the structure of link 4 to link 6 
represents a dextrous wrist. Therefore, the additional 
condition for singularity with infinitesimal internal 
d.o.f., sin i>5 = 0, is not needed here. (Please note that 
this condition, as identified previously, will cause sin- 
i)y = ±cos-l((rl + dl 
2 _ 
a\ - al)l{2a2ay)), 
i)2 = tan * ((- r4a3Sy + (a2 4- ayC2)d4)/(dAa3s3 
4- (a2 4- b3a3)r4)), 
^4 = ^234-^3-^2, 
i)5 = tan"1 ((c234(cl«f 4- sxn%) 
+ SiW&Ksxrf - cxr^)\ and 
i)6 = tan"1 
where 
(u/w), 
(19) 
(20) 
(21) 
(22) 
(23) 
70 A New Method for the Singularity Analysis 
Fig. 5. A simple robot with a 
prismatic joint. 
Xs = Xh~ ibs + b6)n? 
= cos i)i(a2 cos i)2 + fl3 cos (i)2 + t)3) 
+ a4 cos (t)2 + tf3 + tf4)), 
tt = yH ~ (b5 + b6)n% 
= sin i)x(a2 cos i)2 + a3 cos (i)2 + t)3) 
+ a4 cos (t)2 + ^3 + ^4)), 
r| = ^ + y^-c234a4, 
"4 = Z5 ~ S2Ua4' 
u = -c5c2yAl{cxm^ + sxrn^) 
+ s2Mm% + j5(j,mf — c^^, and 
w = ~ W^wf + ^i^f) + c2Mm?. 
(24) 
(25) 
(26) 
(27) 
(28) 
(29) 
Eq. (17) shows that when x5 = y5 = 0, i), becomes 
indeterminate, consequently 06 becomes indeterminate 
too. This implies that joints 1 and 6 can rotate in  
coordination with one finite internal d.o.f. From Eqs. 
(24) and (25), we know that this condition is satisfied 
when a2 cos i)2 + fl3 cos (i)2 + i)3) + a4 cos (i)2 + t)3 + 
t)4) = 0. We can also conclude from Eqs. (18) and (22) 
that when sin i>5 = 0, the combined angle of (i)2 + 03 + 
i)4 + 06) becomes indeterminate. 
Similarly, the conditions that describe the boundary 
of ^,(4) for this type of structure can be obtained by 
using det(G) = 0 given in Eq. (4). And the results are 
a2 cos t)2 + a3 cos (t)2 + t)3) = 0 and sin t)3 = 0. Here 
only the condition sin t)3 = 0 corresponds to the 
boundary of WX(A). From Eqs. (19)-(21), we realize 
that links 4-6 also construct a dextrous wrist. In  
summary, this type of manipulator becomes singular when 
the following conditions are met: (1) sin i>5 = 0, (2) 
a2 cos i)2 + £3 cos (i)2 + 1)3) + a4 cos (i)2 + 03 + 
i)4) = 0, and (3) sin i)3 = 0. 
7.2.3. Example 3: Stanford Arm—A Robot with a 
Prismatic Joint 
The design parameters of this robot (as shown in Fig. 
5) are: 
ax = a2 = a3 = a4 = as = a6 = 0, bx = 0, b2 =£ 0, 
b4 = b5 = 0, b6 # 0, a, = 90°, a2 = -90°, a3 = 0°, 
a4 = -90o,a5 = 90°,a6 = 0°. 
Z 
iy 
b,.,Z. 
§ 
li 
-X 
>/// 
The governing equations of this manipulator's  
singularity are obtained by the same procedures and are 
given as follows: 63 = 0, sin i>2 = 0, and sin i)5 = 0. 
8. Conclusion 
We have presented a new method to obtain the  
governing equations for all the singular configurations of 
simple six-link manipulators. Based on the concepts of 
the service sphere, free service region (FSR) and con- 
Lai and Yang 71 
stant angle curves developed previously (Lai and Yang 
1984; Yang and Lai 1985), we found that when a 
six-link robot is singular, the location of its sixth joint 
(J6) should be either at the intersection of constant t), 
curves or at the boundary of an FSR. Thus for simple 
robots, we draw the following conclusions: 
1. Conditions that make the robot's inverse  
kinematic solutions indeterminate govern the 
robot's singular states with finite internal d.o.f. 
2. For a robot with a dextrous wrist, conditions 
that describe the boundary of Wx{4) govern the 
robot's singular states with infinitesimal  
internal d.o.f. 
3. For a robot with a limited wrist, in addition to 
the boundary of Wx(4), the condition of 
sin i>5 = 0 also governs the robot's singular 
states with infinitesimal d.o.f 
Based on these results, we developed an algorithm 
that we applied easily and simply to three popular 
commercial robot structures. 
References 
Gorla, B. 1981 (Sept., Zaborow, Poland). Influence of the 
control on the structure of a manipulator from a kinematic 
point of view. Proc. 4th Symp. on the Theory and Practice 
of Robots and Manipulators, pp. 30-46. 
Lai, Z. C, and Yang, D. C. H. 1984. A study on the  
singularity and mobility of 6R robots. ASME Paper 84-DET-220. 
Litvin, F. L., and Parenti Castelli, V. 1985. Configurations 
of robotic manipulators and their identification, and the 
execution of prescribed trajectories, part 1: basic concepts. 
ASME J. Mechanisms, Transmissions and Automation in 
Design 107(2): 170-178. 
Paul, B. 1979. Kinematics and dynamics of planar  
machinery. Englewood Cliffs, N.J.: Prentice-Hall, pp. 286- 
289. 
Paul, R. P., Renaud, M., and Stevenson, C. N. 1983. A 
systematic approach for obtaining the kinematics of  
recursive manipulators based on homogeneous  
transformations. Robotics Research. Cambridge: MIT Press, pp. 707- 
726. 
Paul, R. P., and Stevenson, C. N. 1983. Kinematics of  
robotics wrists. Int. J. Robotics Res. 2( 1 ):31 - 38. 
Sugimoto, K., and Duffy, J. 1980. Determination of extreme 
distance of a robot hand, part 2, robot arms with special 
geometry. ASME Paper no. 80-DET-58. 
Sugimoto, K., and Duffy, J. 1981. Determination of extreme 
distance of a robot hand, part 1, a general theory. ASME 
J. Mechanical Design 103(3):631-636. 
Sugimoto, K., Duffy, J., and Hunt, K. M. 1982. Special 
configurations of spatial mechanisms and robot arms. 
Mechanism and Machine Theory 17(2): 119- 132. 
Waldron, K. J., Wang, S. L., and Bolin, S. J. 1985. A study 
of the Jacobian matrix of serial manipulators. ASME J. 
Mechanisms, Transmissions and Automation in Design 
107(2):230-238. 
Yang, D. C. H., and Lai, Z. C. 1985. On the dexterity of 
robotic manipulators-service angle. ASME J. Mechanisms, 
Transmissions and Automation in Design 107(2):262-270. 
72 A New Method tor the Singularity Analysis 
F. L. Litvin 
Zhang Yi 
Abstract 
A robotic bevel-gear train with three input parameters is 
considered. The contents of this paper cover: (7) derivation of 
basic kinematic equations that relate the train input  
parameters and the end-effector direction cosines, (2) determination 
of singularities in motion of the gear train, and (3) the  
computational procedure for the invert kinematics. 
1. Introduction 
Freudenstein, Longman, and Chen (1985) have made 
a signiiicant contribution to the kinematics of robotic 
bevel-gear differential trains. Interesting suggestions 
for the solution to this problem have been given by 
Gupta (1985£). The authors of this paper propose an 
alternative technique based on the superposition 
method for the kinematic analysis of trains. The  
proposed solution covers: (1) derivation of the basic 
equations that relate the input parameters and the 
end-effector direction cosines, (2) determination of 
singularities in motion of the gear train, and (3) the 
computational procedure for the execution of the  
prescribed end-effector orientation. Equations that relate 
the angular velocities of the train links have also been 
derived. 
Determination of special link positions was the 
research subject performed by Sugimoto, Duffy, and 
Hunt (1982) and Litvin and Parenti Castelli (1984, 
1985). A significant paper on the velocity Jacobian of 
manipulators was presented by Waldron, Wang, and 
Bolin (1985). The ideas of this paper were successfully 
This work received financial support from the Dynamic Systems 
and Control and Computer Integrated Engineering Program (NSF 
Grant MSM-8412983). 
Robotic Bevel-gear 
Differential Train 
extended by Gupta (1985a). Determination of gear 
train singularities in motion is based on the approach 
represented by Litvin et al. (1986). 
2. Basic Kinematic Equations 
In the gear train shown in Fig. 1, the planetary carriers 
are links 3 and 8 and the frame is link 4. The train is 
designated to orient the end effector, which is rigidly 
connected to gear 7. 
Henceforth, we will use four coordinate systems: the 
fixed coordinate system S0, with unit vectors i, j, and 
k, which is rigidly connected to frame 4; and the  
movable coordinate systems S3, Ss, and S7, which are 
connected to links 3, 8, and 7, respectively. We will 
consider three stages of transformation of rotation: (1) 
with carrier 3, (2) with carrier 8 while carrier 3 is at 
rest, and (3) rotation of gear 1 or gear 2 while both 
carriers 3 and 8 are at rest. 
2.1. Stage 1 
Consider that carriers 3, 8, and all the gears are rigidly 
connected to each other and form a rigid body. This 
rigid body with carrier 3 is then rotated through the 
angle 034 about the y0-axis. The coordinate system Sz 
(with carrier 8) will take the position shown in Fig. 2A. 
2.2. Stage 2 
Now consider that carrier 3 is fixed and carrier 8 is 
rotated about the z8-axis through the angle 083. Carrier 
8 and gears 7, 6, and 5 form a rigid body in this  
motion. Coordinate system Sg will take the position 
shown in Fig. 2B. Gear 5 rotating through the angle 
083 will rotate gear 2 through the angle 023 about the 
y3-axis, which coincides with the y0-axis. 
Litvin and Zhang Yi 73 
Fig. 1. Schematic of the gear Fig. 2. Gear train coordinate 
train. systems. 
023 = (+1)0.3 
where N2 and A3 are the tooth numbers of gears 2 and 5. 
Similarly, we may show that gear 1 will be rotated 
by gear 6 through the angle 013 about the y3-axis, where 
0i3 = (-1)0.3 
AV 
(2) 
Here: Ar, and N6 are the tooth numbers of gears 1 and 6. 
2.3. Stage 3 
Now consider that both carriers are at rest and gear 7 
is rotated through the angle 078 about thejg-axis (Fig. 
2C). This rotation of gear 7 can be performed just by 
the rotation of gear 2 or gear 1. 
At this stage we can consider that the gear train 
transforms rotation as a simple train with fixed  
planetary carriers. While gear 7 rotates counterclockwise, 
gears 1 and 2 rotate clockwise. It is evident that 
*18 ~ 028 ~~ 078- 
(3) 
2.4. Absolute Motion of Gears 1 and 2 
The absolute motion of gears 1 and 2 (with respect to 
the frame 4) is considered as a motion of the following 
components: (1) in rotation with carrier 3, and (2) in 
rotation with respect to carrier 3. The rotation relative 
to carrier 3 is performed: (a) by rotation of carrier 8 
with gears 7, 5, and 6; and (b) by rotation of gear 7 
while carriers 8 and 3 are at rest. The resulting angles 
of rotation of gears 2 and 1 are given as follows: 
— 9*A + 0-n + 0?« — 0™ + 
'23 
28 
'34 
014 — 034 + 013 + 028 — 034 + 
N2_NX 
'83 
'83 
-0. 
78' 
'78' 
(4) 
(5) 
It is evident that — = — > since the bevel gears 5 and 
6 are in mesh with gear 7 and the axes of gears 5 and 7 
and 6 and 7 make an angle of 90 degrees. 
Equations (4) and (5) yield 
inh^±±m, 
(6) 
74 Robotic Bevel-gear Differential Train 
where 
3. End-Effector Angular Velocity 
m 
Nx N2' 
a _ a ^24 + #14 
Una — Via Z . 
(7) 
'78 
'34 
2.5. Coordinate Transformation 
The coordinate transformation in transition from S7 
to S0 via Sg and S3 is given by the following matrix 
equation: 
M>3LjgL87 — Lot 
cos 0j4 0 sin 0M 
0 1 0 
. —sin 0j4 0 cos 0M _ 
COS 0,3 
sin 0,3 
0 
— sin 0,3 0 
cos 0,3 0 
0 1 _ 
cos 07g 0 sin 07, 
0 1 0 
— sin 07g 0 cos07g. 
cos 0j4 cos 0g3 cos 07g -cos 0j4 sin 0,3 cos 0M cos 0,3 sin 07g 
- sin 0j4 sin 07, + sin 6M cos 07, 
sin 0,3 cos 07, cos 0,3 sin 0,3 sin 07, 
— sin 0j4 cos 0,j cos 07, sin 0M sin 0,3 —sin 6M cos 0,3 sin 07 
L - cos 0M sin 07g + cos 0M cos 07, 
(8) 
The prescribed orientation of the end effector may 
be represented by matrix L£7 as follows: 
T * = 
M)7 
fiu(G) fiM fiM 
fiim fiiiW fiiitf) 
(9) 
Here the column of matrix Eq. (9) with elements fiu, 
fi2i, and fi3i (/ = 1, 2, 3) represents the direction cosines 
of the angles that are formed by the end-effector axis 
of number / with the axes of the fixed coordinate  
system SQ. Elements of matrix Eq. (9) are functions of a 
parameter 6. We may imagine that the tracing point 
of the end effector moves along a "strip" of a surface 
and parameter 0 represents the location of a point on 
the strip and also the orientation of the end effector. 
Using the matrix equality L07 = L£7, we may  
determine nine equations that relate the matrix elements fikl 
(k= 1, 2, 3; / = 1, 2, 3) with the angles of rotation in 
joints. 
The purpose of this section is to represent the angular 
velocity and angular acceleration in terms of motion 
parameters and their derivatives. We may represent 
the motion of the end effector at every instant as  
rotation about an instantaneous axis. The vector of  
angular rotation, db, may be represented in the coordinate 
system S7 rigidly connected to the end effector as  
follows (Suh and Radcliffe 1978): 
db, = -(fin dfil3 + fin dfi23 + fin dfi33) 
= fix3 dfix2 + fi23dfi22 + fi» dfi32 
db2 = fixxdfiX3 + fi2xdfi23 + fi3xdfi33 
= -(fil3dfiu+fi23dfi2i+fi33dfi3l) 
db3 = -(fixx dfix2 + fi2l dfi22 + fi3l dfi32) 
= findfili+fi22dfi2l+fi32dfi3l 
(10) 
We may represent Eq. (10) in terms of 083, 078, and 
034 using the approach represented by Litvin et al. 
(1986). 
The vector of angular rotation may be represented 
by the skew symmetric matrix 
dbs = 
0 -db3 db2 
db3 0 -dbx 
_-db2 dbx 0 
(11) 
where dbx, db2, and db3 are represented by Eq. (10). It 
is evident that 
db'=U&,TdL&. (12) 
Using the matrix equality Lq7 = L£7, we obtain 
db' = LmTdL„ 
= { W034)L38(083)L87(078)}r </{Lo3(034) 
L38(083)L()7(#78)}- 
(13) 
Here parameters 034, 083, and 078 represent the 
angles of rotation of the train links; the superscript T 
indicates a transpose matrix. Equation (13) yields 
do = L87 L38 Lqj Lo3L38L87 da3A 
' ^87 V"38 L38L87 «l/83 
-r L87 L87 du7g, 
(14) 
Litvin and Zhang Yi 75 
Fig. 3. Coordinate systems 
in rotational motion. 
where L indicates the derivative — [L(f9)]. The  
simplification of Eq. (14) is based on the following skew- 
symmetric operations (Goldstein 1980, Paul 1981, and 
Litvinetal. 1986): 
1. The product of a transpose rotational matrix 
L(.v)r and the derivative — [L(x)] = L(x) rep- 
ax 
z,,z, 
resents a skew-symmetric matrix S 
Ux)TUx) = S, 
whose element stj (/ = 1, 2, 3;y = 1, 2, 3) is 
represented by the equation 
(15) 
(16) 
Here k is a fixed index that indicates the  
number of rotation axis; €ijk is the Levi-Chivita 
symbol. It is assumed that the rotation about 
the axis of number k is measured  
counterclockwise. 
The matrix product LrSL results in a skew- 
symmetric matrix S* and the matrix operation 
LrSL = S* 
is equivalent to the vector operation given by 
(17A) 
The application of Eq. (16) is illustrated with the  
following example. Consider that the rotation is  
performed about the z-axis, thus k = 3. Eq. (16) yields 
S\ 
¦h 
_-S3_ 
= 
sf 
-'2 
_-93 _ 
s = 
0-10 
1 0 0 
0 0 0 
(17B) 
The direct derivation of Eq. (17B) may be obtained 
as follows: consider that coordinate system £, is rigidly 
connected to a movable body and SQ is the fixed  
coordinate system (Fig. 3). The position of the moving 
body that rotates about the r0-axis is represented by 
the matrix 
<M)l 
COS (f) 
sin <f) 
0 
— sin <f) 
COS (f) 
0 
0 
0 
1 
(18) 
It is evident that the product of matrices Lo,7!^, gives 
skew-symmetric matrix represented by Eq. (17B). 
Using the above-mentioned operations and Eq. (10), 
we obtain 
19) 
Here bt = —r1 (/' = 1, 2, 3) is the projection of the  
angular velocity b on the coordinate axis of system S7; b 
represents the angular velocity of the end effector in 
its rotation about the instantaneous axis. 
fill 
a2x 
«3. 
a12 
a22 
«32 
fi.3 
a2i 
«33_ 
o» 
#83 
L^J 
= 
bt 
b2 
lb,] 
«ii 
a2] 
_fi3. _ 
lj87 ^38 
= 
sin 0S3 c 
~o~ 
1 
0_ 
os 6 
78 
COS #83 
sin #83 s 
in 0-j 
8 
(20) 
76 
Robotic Ik-volucur Differential Train 
a i2 
a 22 
.^23 J 
= I T 
«13 
«23 
033J 
0 
0 
1 
— sin 6n 
0 
cos 6n 
0 
1 
0 
(21) 
(22) 
fid dfl 
The derivatives 034 = —^, 083 = —^, and 078 = 
of the derivatives of 
^78 
—j-2 may be expressed in terms 
elements of matrix Eq. (9) (see Section 5). 
4. Singularities in Motion 
The gear train cannot execute the orientation of the 
end effector with three independent degrees of freedom 
if the angular velocity b becomes equal to zero. This 
means that gear 7 will be at rest, although the driving 
train links will be rotated. Determination of  
singularities in motion may be based on one of the two  
approaches represented in Litvin et al. (1986). 
larity in motion of the gear train occurs if sin 083 = 0. 
Taking into account Eq. (6), we find that singularity 
in motion occurs with 
^iZil4m = 0 or ^-?!!m=i80°. (23) 
The system of homogeneous equations 
sin 083 cos 078034 — sin 078083 = 0 
cos 083034 + 078 = 0 ? 
sin 083 sin 078034 + cos 078083 = 0 
with sin 083 = 0 provides the following solutions 
the unknowns: 
(24) 
for 
% 
= O,034 = +078 = +- 
k±^4 (25) 
078, 014, and 624 are related to Eq. (7). The upper 
in P/ti f?M r-r^rrpcrw-inHc tr\ fl =H 
Since a78, C714, anu C724 are rciaieu it 
sign in Eq. (25) corresponds to 083 = 0. 
4.2. Approach 2 
This approach is based on the consideration that  
singularities in motion occur if three appropriately chosen 
derivatives pu become equal to zero and two  
corresponding inequalities are observed (Litvin et al. 1986). 
In this case we choose that 
4.1. Approach 1 
Singularities in motion occur at gear positions where 
the angular velocity of the end effector becomes equal 
to zero. Equation (19) with b = 0 represents a system 
of three homogeneous equations in unknowns 034, 
083, and 078. Nontrivial solutions for these unknowns 
exist if the rank of the system matrix 
A = 
L"31 
[22 
•32 
(23 
(33 
is less than 3. 
Considering that det |A| = 0, we find that the singu- 
012 = 032=033 = 0 
and that 
&2*0, 
fin fin 
fin fin 
#0. 
(26) 
(27) 
Equations (26), (8), and (9) provide that 
sin 083 cos 083 <28) 
(sin 034 cos 083 cos 078 + cos 034 sin 078) = 0. 
Taking into account inequalities in expressions (27), 
we show that Eq. (26) is satisfied with sin 083 = 0. This 
result coincides with the result obtained by the use of 
Approach 1. 
Litvin and Zhane Yi 
77 
We may interpret these results kinematically. It is 
evident that the axis of gear 7 is collinear to the axis of 
carrier 3 and gears 1 and 2, if sin #83 = 0 (Figs. 1 and 
2). At this position, gear 7 and the end effector will be 
at rest if carrier 8 does not perform relative motion 
with respect to carrier 3 (#83 = 0) and the angular  
velocities of the input links 3, 1, and 2 (Fig. 1) are related 
to Eq. (25). The simplest case where Eq. (25) can be 
satisfied is when the following conditions are satisfied: 
1. #83 = 0, which means that carrier 8 does not 
have relative motion with respect to carrier 3. 
2. #14 = 024 = — $34, which means that carrier 3 
and gears 1 and 2 are rotated with the same 
angular velocity. Gears 1 and 2 are rotated in 
the same direction but opposite to the direction 
of carrier 3 rotation. 
5. Computational Procedure 
We may derive the computational equations using the 
basic system of kinematic equations and the  
information on the singularities in motion. Equations (8) and 
(9) and the matrix equality Lq7 = Lo7 provide the  
following system of equations: 
/?,, = cos 034 cos 083 cos #78 — sin #34 sin #78, (29) 
j]i2 = -cos #34 sin 083, (30) 
/?13 = cos #34 cos 083 sin 078 + sin #34 sin #78, (31) 
(32) 
02i = sin #83cos#78, 
&2 = cos083. 
&3 = sin #83sin #78, 
#34 cos #83 cos #78 — cos #34 sin #78, 
(33) 
(34) 
/?3, = —sin #34 cos #83 cos #78 — cos #34 sin #78, (35) 
^32 = sin #34 sin #83, (36) 
/?33 = — sin #34 cos #83 sin #78 + cos #34 cos #78. (37) 
We consider that parameters fikl (k = 1, 2, 3; / = 1, 
2, 3) are given since the orientation of the end effector 
is prescribed and we have to determine the gear-train 
input parameters 034, #14, and #24. The solution for 
the input parameters is not unique since the singularity 
in motion of the end effector exists. The number of 
solutions is equal to two since there is only one  
equation of singularities. The computational procedure 
may be represented as follows. 
5.1. Step 1 
^.(083) + ^l(0) = COS #83 - PlliO) = 0. (38) 
Equation (38) provides two solutions for #83. 
5.2. Step 2 
^(#78) - F2(0, #83) = tan °-f - hl±™^*l 
1 P23 
= 0. 
(39) 
We derived Eq. (39) using Eqs. (32) and (34). Equation 
(39) provides one solution for #78 considering /?21, /?23, 
and #83 as known. 
5.3. Step 3 
Z P32 
= 0. 
(40) 
We derived Eq. (40) using Eqs. (30) and (36). Equation 
(40) provides one solution for #34 considering J3l2, /?32, 
and #83 as known. The advantage of Eqs. (38)-(40) is 
that they are represented in echelon form (i.e., each 
equation in one unknown). These equations provide 
two solutions for the input parameters with the given 
orientation of the end effector (with the given matrix 
(Eq. 9)). The Jacobian for Eqs. (38)-(40) is  
represented as follows: 
78 Robotic Bevel-gear Differential Train 
A,= 
D(V\,Vi,Vs) tyi fyi dy/3 
D(6&3, On, #34) 
1_ 
83 
1 
d083 d67% ddM 
1 
procedure for the determination of input parameters 
that covers two solutions, and investigated the singu- 
(4 *) larity in the gear-train motion. 
= —— sin 
4 
cos 
26 
78 
cos 
20 
34 
The Jacobian Eq. (41) is represented as a product of 
three sub-Jacobians: 
dif/x dy/2 
them, the sub-Jacobian 
d#83 ' d#78 
dy/x _ 
, and ——. Only one of 
d6 
34 
aa 
sin 083 may change its 
83 
sign and become equal to zero. The singularity in 
motion of the end effector occurs at the train link  
position where sin 083 = 0. The two solutions for the 
input parameters are identified with the codes 
sin $83 -^ 0 and sin 083 <0. 
Equations (38)-(40) provide solutions for 083, 6n, 
and 034, where 6M is one of the input parameters. 
Solutions for two other train input parameters 014 and 
024 may be received using Eqs. (6) and (7), which give 
83 
'24 
= 078+—, 
— (778 
m 
83 
'78 
m 
(42) 
(43) 
Differentiating Eqs. (38)-(40), we may express the 
derivatives #83, ^78 > and $34 in terms of derivatives^. 
Conclusion 
The authors determined basic kinematic relations for 
a robotic bevel-gear train, derived equations that relate 
the train input parameters with the parameters of 
end-effector orientation, proposed a computational 
References 
Freudenstein, F., Longman, R. W., and Chen, C. K. 1985. 
Kinematic analysis of robotic bevel-gear trains. J.  
Mechanisms, Transmissions and Automation in Design. Trans. 
ASME 106 (3):371-375. 
Goldstein, H., 1980. Classical mechanics. 2nd ed. Boston: 
Addison-Wesley. 
Gupta, K. C, 1985a. Discussion for ASME paper 84-DET- 
109. J. Mechanisms, Transmissions and Automation in 
Design. Trans. ASME 707(2):237-238. 
Gupta, K. C, 1985£. Kinematic analysis of robotic bevel 
gear trains. Discussion. J. Mechanisms, Transmissions, 
and Automation in Design. Trans. ASME 76>7( 1): 142-143. 
Litvin, F. L., and Parenti Castelli, V. 1984 (Atlanta). Robot's 
manipulators: simulation and identification of  
configurations, execution of prescribed trajectories. Proc. IEEE Int. 
Conf. on Robotics: 34-44. 
Litvin, F. L., and Parenti Castelli, V. 1985. Configurations 
of robot's manipulators and their identification, and the 
execution of prescribed trajectories. Part 1: basic concepts. 
J. Mechanisms, Transmissions and Automation in Design. 
Trans. ASME 107(2): 170- 178. 
Litvin, F. L., et. al. 1986. Singularities, configurations and 
displacement functions for manipulators. Int. J. Robotics 
Res. 5(2):52-65. 
Paul, R. P. 1981. Robot manipulators—mathematics,  
programming and control. Cambridge: MIT Press. 
Sugimoto, K., Duffy, J., and Hunt, K. H. 1982. Special 
configurations of spatial mechanisms and robot arms. 
Mechanism and Machine Theory 17(2): 119- 132. 
Suh, C, and Radcliffe, C. W. 1978. Kinematics and  
mechanism design. New York: Wiley. 
Waldron, K. J., Wang, S.-L., and Bolin, S. J. 1985. A study 
of the Jacobian matrix of serial manipulators. J.  
Mechanisms, Transmissions and Automation in Design. Trans. 
ASME 107(2):230-237. 
Litvin and Zhang Yi 79 
M. M. Stanisic 
G. R. Pennock 
The Canonical Inverse 
Velocity and 
Acceleration Solutions 
of a Planar Two-Link 
Open Chain 
Abstract 
This paper describes the instantaneous kinematics of the 
terminal link of a planar two-link open chain using the  
canonical coordinate system of planar two-parameter motion. 
The first- and second-order instantaneous invariants of the 
motion of the terminal link are presented. Using a systematic 
procedure, the results are applied to the inverse velocity and 
acceleration problems of a two-link open chain. The solutions 
to the inverse kinematic problems are important, for  
example, in a robot positioning mechanism. Two examples are 
presented, a revolute-revolute robot positioner and a pris- 
matic-revolute robot positioner. 
Using the canonical system the first- and second-order 
instantaneous properties of the motion, commonly 
referred to as the first- and second-order instantaneous 
invariants, are obtained. These instantaneous  
invariants relate the velocity and acceleration distribution of 
the terminal link to the first- and second-order time 
derivatives of the two motion parameters. The results 
are applied to the inverse velocity and acceleration 
problems of planar robot positioners, that is, the  
control of the joint motions such that a point on the  
terminal link moves with the prescribed velocity and 
acceleration. 
1. Introduction 
A rigid body, constrained to move in a plane with N 
independent degrees of freedom, where 1 =£ N < 3, is 
referred to as a planar N-parameter motion and  
denoted by MN. This paper describes the instantaneous 
kinematics of the terminal link of a planar two-link 
open chain, a planar M2 motion.* Fixed and moving 
canonical frames of reference, in general referred to as 
the canonical system, are used in this paper to study 
the instantaneous kinematics of a planar two-link 
open chain. The canonical system (see Roth and Yang 
1977) provides the simplest mathematical description 
of the motion of the terminal link of the open chain. 
* For a detailed theoretical development of planar M2 motion the 
reader is referred to Darboux (1916), Koenigs (1917), Blaschke and 
Muller (1956), and Bottema and Roth (1979). 
2. The Canonical System 
The general planar displacement of an arbitrary point 
P, specified on a moving rigid body (see Fig. 1), may 
be written as 
P = Ap + a, 
(1) 
where P = [X, Y]T and p = [x, y]T are the position 
vectors of P relative to the frames of reference X and 
E, which are attached to the fixed rigid body and the 
moving rigid body, respectively, and 
A = 
cos 0 
sin 6 
-sin 6 
cos 6 
(2) 
is an orthogonal matrix that describes the orientation 
of the moving frame E relative to the fixed frame 2, and 
-[:] 
(3) 
80 The Canonical Inverse Velocity 
Fig. 1. General planar  
displacement of a rigid body. 
is the displacement vector (expressed as a column 
matrix) of the origin of the moving frame, point o, 
relative to the origin of the fixed frame, point O.  
Substituting Eqs. (2) and (3) into Eq. (1), the coordinates 
of P in the fixed frame X are 
X = x cos 6 — y sin 6 + a, 
Y = x sin 0 + y cos 0 + b. 
(4) 
(5) 
Since this is the study of two-parameter motion, the 
variables 6, a, and b are specified as functions of two 
arbitrary and dimensionless motion parameters, 
X and jn: 
6 = 6(X, fj), a = a(X, n), and b = b{X, jn). 
In this paper, X and jn are chosen to be the physical 
motion parameters of the planar two-link open chain; 
they are not the same as the motion parameters  
chosen by Bottema and Roth (1979, Chap. 10, pp. 380- 
385) in their study of planar two-parameter motion. 
Even so, the theory developed here is essentially the 
same as Bottema and Roth and is presented for the 
benefit of readers who are unfamiliar with their work. 
The instant under consideration is referred to as the 
zero-position, and without any loss in generality it is 
assumed that in the zero-position the motion  
parameters X = 0 and // = 0. Partial derivatives of a variable, 
say X, with respect to X and jn evaluated in the zero- 
position are denoted by: 
— ^Gu» 
ax 
ax 
&X 
= Xi 
,-o "dA* 
A-0 
fi-0 n-0 
flX 
dfi 
„ &x 
= X 
,-o "df*2 
X-0 
fi-0 n-0 
&X 
dXd/n 
X-0 
li-0 
= x.. 
Total time derivatives of a variable, say X, evaluated 
in the zero-position are denoted by: 
dX_ 
dt 
= *i, 
d2X 
X-0 
M-0 
d0 
= X, 
X-0 
M-0 
To obtain the canonical system, the following three 
conditions are imposed in the zero-position: 
1. The reference frames X and E are to be  
coincident. _ 
2. The (Y, y) axes are to be directed along the 
polar line. 
3. The location of the common origin on the 
polar line is such that b^ is zero. 
The first condition implies that 
0(0, 0) = 0, a(0, 0) = 0, and b(0, 0) = 0. 
Taking the first partial derivatives of Eqs. (4) and 
(5) with respect to X and fj. and evaluating in the zero- 
position gives 
Xx = -y0x + ax, 
XM = -y6M + aM, 
Yx = x6x + bx, 
(6) 
(7) 
(8) 
Stanisic and Pen nock 81 
YM = xdM + bM, (9) 
where Ox, 6^, ax, aM, bx, and bM are first-order  
geometric quantities. 
Taking the second partial derivatives of Eqs. (4) and 
(5) with respect to X and n and evaluating in the zero- 
position gives 
x^ = 
Xm = 
Xxfx = 
Yu = 
Y = 
Y» = 
-xdf-yOu + au, 
-x6M2- y6m + am, 
-xBfip-yO^ + a^ 
-yef + xeu + bu, 
-yeM2 + xem + bm, 
-yexeti + xeXM + 
(10) 
(ii) 
(12) 
(13) 
(14) 
(15) 
where 0^, 0m, 6^, au, am, a^, bu, bm, and b^ are 
second-order geometric quantities. 
The coordinates of point P in the fixed frame X— 
see Eqs. (4) and (5) — may be represented by a Taylor 
series expansion in X and fj. (Bottema and Roth 1979; 
Nayak 1979). The Taylor series expansion up to the 
second-order terms is 
X = x + XXX + XM/i + \ (X^X2 + 2XXMXfi + Xmn\ 
2 (16) 
Y = y + YXX + }> + i {YJ? + 2YXi^i + Ymn2\ 
1 (17) 
where the constant coefficients — see Eqs. (6)—(15) — 
are the first- and second-order instantaneous properties 
ofthepathofP. 
If A and fi are defined as functions of time, i.e. X(t) 
and fj,(t), then a planar one-parameter motion that 
"belongs to" the planar two-parameter motion is  
defined. The components of the velocity and the  
acceleration of P in the zero-position from Eqs. (16) and (17) 
are, respectively 
1, = ^,+!^, (18) 
Y^Y^+Y^, (19) 
X2 = X^X2 -f IX^Hi + X^2 + XXX2 + A>2, (20) 
Y2 = Y»X2 + 2yyU + Ym»2 + YXX2 + YMUi. (21) 
Substituting Eqs. (6) and (7) into Eq. (18), and Eqs. 
(8) and (9) into Eq. (19), and equating to zero, gives 
the following coordinates of the pole for the planar A/, 
motion in the zero-position 
pA + y,] (22) 
_ a,Xx + a^x 
Eliminating the ratio — in Eqs. (22) and (23), the 
Mi 
locus of all the poles of the planar M2 motion in the 
zero-position is 
xp(0xau - 0Max) + yp(0xbM - dj)x) = (b^ax - b^), 
which is the equation of a straight line, referred to as 
the polar line for the zero-position of the planar M2 
motion. _ 
According to condition 2, the coincident (Y, y) axes 
in the zero-position are to be directed along the polar 
line: therefore xp = 0, and from Eq. (22) 
bxXx + V> = 0. (24) 
Since X and jn are independent motion parameters, Eq. 
(24) implies that, in general, bx and bM are equal to 
zero. Therefore, from Eqs. (6)-(9), there are four first- 
order instantaneous invariants of planar  
two-parameter motion, namely 6x,6fi,ax, and aM. 
Conditions 1 and 2 are not sufficient to specify the 
exact location of the origin of the canonical system on 
the polar line: that is, there is one infinity of fixed and 
moving frames that satisfies these two conditions. To 
study the first-order instantaneous properties of the 
motion, any fixed and moving frame of this one  
infinity of frames may be used as the fixed and moving 
canonical frames. To completely define the canonical 
system for the study of the instantaneous properties of 
82 The Canonical Inverse Velocity 
Fig. 2. Two-revolute robot 
positioner. 
the planar two-parameter motion, the third condition 
is placed on the fixed and moving frames: that is, bu is 
set equal to zero, and we choose to orient the (Y, y) 
axes such that bm > 0. When this condition is  
imposed, the geometric quantities in Eqs. (10)—(15) are 
referred to as the second-order instantaneous  
invariants of the motion. These equations show that there 
are eight second-order instantaneous invariants of 
planar two-parameter motion, namely 0^, 0m, 6^, 
aXXi amii akff> 
bmt and b^. 
Applying Cramer's rule to Eqs. (18) and (19), the 
first-order time derivatives of the motion parameters 
in the zero-position are 
A,= 
Vi 
y,xx 
XxY„- 
XxYx- 
*xY, 
"Vi 
-XJx 
~YXXX 
-X,Y- 
(25) 
(26) 
Similarly, from Eqs. (20) and (21), the second-order 
time derivatives of the two motion parameters in the 
zero-position are 
_ YU(X2-D-XU(Y2-A) 
XJ.-X^Y, 
XA(Y2-A)-YX(X2-V) 
f*2 = 
XxY/i XMYX 
where 
r — X^A-i + 2XAfi/.lfil + Xm\ix , 
A=Y^ + 2YXflX^ + Ymnx\ 
(27) 
(28) 
(29) 
(30) 
Equations (25) and (26) are the solutions to the inverse 
velocity problem, and Eqs. (27) and (28) are the  
solutions to the inverse acceleration problem, of a planar 
two-link open chain. 
3. Application to Planar Robot Positioners 
We now apply the equations derived in this paper for 
planar two-parameter motion, using the canonical 
system and the first- and second-order instantaneous 
Polar 
o,0// 
d//vv 
Line / 
/ 
/ 
/ 
/ 
f 
s^X,X 
<^C 
invariants to the following two examples of planar 
two-link open chains, referred to here as planar robot 
positioners: (1) a two-revolute robot positioner, and 
(2) a prismatic-revolute robot positioner. We assume 
that the instantaneous configuration and the link  
dimensions of the robot positioners are specified. 
3.1. Example 1: A Two-Revolute Robot 
Positioner 
Figure 2 is a schematic diagram of a two-revolute 
robot positioner showing the polar line and the  
reference frames that satisfy conditions 1 and 2. To  
determine the location of the origin of the canonical system 
that will satisfy condition 3, consider the robot  
positioner displaced from the zero-position as shown in 
Stanisic and Pcnnock 83 
Fig. 3. Tuo-revolute robot 
positioner displaced from the 
zero position. 
Fig. 3. When the location of points O and o relative to 
point B are spec \ied by the distance d, then the  
rotation matrix A and the displacement vector a may be 
written in terms of the joint displacements as follows: 
rcos(A + /z) -sin (A + //)] 
|_sin(A + /i) cos(A + /i) J' K ' 
a = OB + BA + AB7 + BV 
[— /, sinX — d sin (A + //) "I 
— d — /, + /, cos A + i/ cos (A + //) J' 
(32) 
Comparing Eqs. (31) and (32) with Eqs. (2) and (3), 
respectively, the rotation and the displacement of the 
moving frame E relative to the fixed frame 2 are 
0 = A + //, (33) 
a = — /, sin A — d sin (A + //), (34) 
6 = -</-/, + /, cos A+ tf cos (A+//). (35) 
Fig. 4. Fixed and moving 
canonical frames for the 
two-revolute robot positioner. 
Taking the second partial derivative of Eq. (35) with 
respect to A and evaluating in the zero-position gives 
bu = -h-d. (36) 
To satisfy the condition b^ — 0, requires 
</=-/,, (37) 
which implies that the origin of the canonical system 
is coincident with point A (see Fig. 4). 
The displacement of the moving canonical frame 
relative to the fixed canonical frame is obtained by 
substituting Eq. (37) into Eqs. (34) and (35),  
respectively: 
fl = -/,[sinA-sin(A + //)], (38) 
6 = /,[cosA-cos(A + /z)]. (39) 
Taking the first partial derivatives of Eqs. (33) and 
(38) and evaluating in the zero-position we have 
84 The Canonical Inverse Velocity 
Fig. 5. Prismatic-revolute 
robot positioner. 
ex= 1,^=1,^ = 0,^ = /,. 
These are the four first-order instantaneous invariants 
of the planar M2 motion. Substituting these invariants 
into Eqs. (6)-(9) and substituting the results into Eqs. 
(25) and (26), the first-order time derivatives of the 
joint displacements of the robot positioner in the zero- 
position are 
A,= 
-xXx + {lx-y)Yx 
Lx 
Mi 
xXx + yYx 
Lx 
(40) 
(41) 
Taking the second partial derivatives of Eqs. (33), 
(38), and (39), and evaluating in the zero-position gives 
6^ = 0,6^ = 0,6^ = 0, 
&xx = 0, a^ = 0, am = 0, 
"xtk ~ ' i ' bm ~ 'i • 
These are the eight second-order instantaneous  
invariants of the planar M2 motion. Substituting the first- 
and second-order instantaneous invariants into Eqs. 
(6) —(15), and substituting the results into Eqs. (27) 
and (28), the second-order time derivatives of the joint 
displacements of the robot positioner in the  
zero-position are 
i _-^i-n + (h-y)(Y2-A) 
Ai~ i „ ' (42) 
Lx 
Mi 
.x(X2-r) + y(Y2-A) 
lxx 
(43) 
and from Eqs. (29) and (30) 
r = -x(A, +/z,)2, 
A = -yV + 2(/, - y)X4ix + (/, - yW. 
Since we used the canonical system, the first- and 
second-order time derivatives of the joint  
displacements, Eqs. (40)-(43), are in their simplest form. 
These four equations are used to control the angular 
Polar Line 
7777777777777^7777777777777 
r 
.Y,y 
0,0 
X,x 
velocities and angular accelerations of the two revolute 
joints in order to achieve a prescribed velocity and 
acceleration of an arbitrary point on the terminal link 
of the robot positioner. 
3.2. Example 2: A Prismatic-Revolute Robot 
Positioner 
Figure 5 is a schematic diagram of a prismatic-revolute 
robot positioner showing the polar line and the  
reference frames that satisfy conditions 1 and 2. To  
determine the location of the origin of the canonical system 
that will satisfy condition 3, we follow the same  
procedure as in the previous example. The rotation and the 
displacement of the moving frame relative to the fixed 
Stanisic and Pcnnock 85 
Fig. 6. Fixed and moving 
canonical frames for the 
prismatic-revolute robot 
positioner. 
///////////////////////////// 
frame are 
0 = /i, 
a = XL + dsin /u, 
b = d — d cos //, 
(44) 
(45) 
(46) 
where the constant length L is introduced as the unit 
of length since the motion parameter A is dimension- 
less. For this example, the location of the origin of the 
canonical system is arbitrary because the second  
partial derivative of b with respect to A is zero, that is 
bxx = 0- We choose to let d= 0, since this also  
eliminates b^ and bm. Therefore the origin of the canonical 
system is coincident with point B as shown in Fig. 6. 
Substituting this condition into Eqs. (45) and (46), the 
displacement of the moving canonical frame relative 
to the fixed canonical frame is 
a = AL, (47) 
b = 0. (48) 
Taking the first partial derivatives of Eqs. (44) and 
(47) and evaluating in the zero-position we have 
0A = O, 0„=1,^ = L,^ = O, 
which are the four first-order instantaneous invariants 
of the planar M2 motion. Substituting these invariants 
into Eqs. (6)-(9) and substituting the results into Eqs. 
(25) and (26), the first-order time derivatives of the 
joint displacements of the robot positioner in the zero- 
position are 
A,= 
fi\ 
xXx + yYx 
Lx 
x 
(49) 
(50) 
Taking the second partial derivatives of Eqs. (44), 
(49), and (50) and evaluating in the zero-position, the 
eight second-order instantaneous invariants are all 
zero. Substituting the first- and second-order  
instantaneous invariants into Eqs. (6)-(15), and substituting 
the results into Eqs. (27) and (28), the second-order 
time derivatives of the joint displacements of the robol 
positioner in the zero-position are 
A2 = 
y"2 
x(X2-r) + y(Y2-A) 
Lx 
n-A 
(51) 
(52) 
and from Eqs. (29) and (30) 
In order to achieve a prescribed velocity and  
acceleration of an arbitrary point on the terminal link of 
the robot positioner, Eqs. (49) and (51) are used to 
control the linear velocity and acceleration,  
respectively, of the prismatic joint, and Eqs. (50) and (52) are 
used to control the angular velocity and acceleration, 
respectively, of the revolute joint. 
86 The Canonical Inverse Velocity 
Fig. 7. A two-revolute robot 
positioner. 
The problem is to determine the first- and second- 
order time derivatives of the motion parameters 
A and // (i.e., the first- and second-order time  
derivatives of the relative joint displacements) so as to 
achieve the prescribed velocity and acceleration of 
point P. _ _ 
The canonical system X — Y and x — y is shown in 
the zero-position in Fig. 7. The velocity and  
acceleration of P expressed in the fixed canonical frame are, 
respectively, 
[X 1 |~ — 9 0191 
y\\=hsirjems/see'and (53) 
The coordinates of P expressed in the moving  
canonical frame are 
P = 
[Yj = [7.5001 
[y\ L32.99J 
cms. 
(55) 
Substituting Eqs. (53) and (55) and the link  
dimensions /, and /2 into Eqs. (40) and (41) gives 
4. Numerical Example of a Two-Revolute 
Robot Positioner 
Consider the planar two-revolute robot positioner in 
the position shown in Fig. 7. The link dimensions are 
given as /, = 20.0 cms and /2 = 15.0 cms. The  
coordinates of ari arbitrary point P on the terminal link in 
the fixed Xl-Yl frame are given as 
= [22.99] 
L24.82J 
cms. 
A, = -6.098rads/sec, 
/Hi = 16.18 rads/sec. 
(56) 
(57) 
Substituting Eqs. (53)-(57) into Eqs. (42) and (43) gives 
A2 =-223.4 rads/sec2, 
/z2 = 508.2 rads/sec2 
(58) 
(59) 
The instantaneous velocity and acceleration of point P 
(in the same frame) are specified, respectively, as 
V 
= ["30.00] 
|_70.00j 
cms/sec, and A/ = 
= [40.00] 
L6O.O0J 
cms/sec2. 
Therefore, given the velocity and acceleration of a 
point on the terminal link of the two-revolute robot 
positioner, the theory of planar two-parameter motion 
has been used to calculate the first- and second-order 
time derivatives of the relative joint displacements. 
Stanisic and Pennock 87 
5. Conclusion 
References 
We have described the instantaneous kinematics of a 
planar two-link open chain using the canonical system 
of planar two-parameter motion. The first- and  
second-order instantaneous invariants of the motion are 
derived and the results applied to solve the inverse 
velocity and acceleration problems of a planar robot 
positioner By using the canonical system, the  
expressions for the time derivatives of the joint  
displacements are in their simplest form. 
A future paper will show how the concepts  
developed here may be extended to solve the inverse  
velocity and acceleration problems of a spatial three-link 
open chain, e.g., a spatial robot positioner. The  
solutions to the inverse kinematics problems are important 
in the control of kinematically simple robot  
manipulators. 
Blaschke, W., and Muller, H. R. 1956. Ebene kinematik. R. 
Oldenbourg Verlag. Munich. 
Bottema, O., and Roth, B. 1979. Theoretical kinematics. 
Amsterdam: North-Holland Publishing Co. 
Darboux, G. 1916. Remarque sur la note de M. Farid Bou- 
lad. Bulletin des Sc. Math. 40:292-295. 
Koenigs, G. 1917. Recherches sur les mouvements plans a 
deux parameters. Bulletin des Sc. Math. 40:120- 127, 
153-164, 181-196. 
Nayak, J. H. 1979. Instantaneous kinematics of multiple- 
degree-of-freedom motions. Ph.D. thesis, Stanford  
University, Stanford, Calif. 
Roth, B., and Yang, A. T. 1977. Application of  
instantaneous invariants to the analysis and synthesis of  
mechanisms. J. of Eng. for Industry, Trans. ASME Series B, 
99:97-103. 
88 The Canonical Inverse Velocity 
G. Naganathan 
A. H. Soni 
Abstract 
This paper presents a finite, element-based, nonlinear model 
of flexibility effects in manipulators. The model allows for 
the coupling effects due to elastic deformations of the  
manipulator links and the kinematics at the manipulator joints. 
The governing equations of motion are derived including the 
effects of rotatory inertia, shear deformation, and the effects 
of gross nonlinear motion of each of the links. Using Timo- 
shenko beam theory, a simple and efficient finite element is 
proposed for the manipulator links. The complete dynamic 
model is further integrated with a simplistic representation of 
actuator-servo effects. The model is described in detail for the 
case of a planar manipulator with revolute joints. The same 
model can also be extended to spatial manipulators with 
prismatic pairs. 
1. Introduction 
The past decade has seen significant advances in the 
dynamic analysis of robotic manipulators. With the 
increased implementation of these manipulators and 
the requirements for higher speeds, the need to  
monitor the dynamic effects due to structural resonances 
and flexibility effects has been strongly recognized. 
Most of the research efforts in the past have treated 
the manipulator links as slender beams. However, this 
assumption may not be entirely valid when we  
consider commercially available industrial manipulators. 
It is desirable that the model be capable of handling a 
The authors gratefully acknowledge the financial support of the 
National Science Foundation under grant MEA 8308395, which 
made this study possible. 
Coupling Effects of 
Kinematics and 
Flexibility in 
Manipulators 
wider range of aspect ratios, particularly higher values 
of aspect ratios, which are more common among  
industrial manipulators. Furthermore, the model is  
expected to simulate effectively the nonlinear interaction 
of the flexibility effects with the gross nonlinear  
motion of the manipulator links. Predicting the end- 
effector behavior under the influence of such dynamic 
effects has always been paralleled by a concern for the 
computational burden of such an analysis. This paper 
is oriented toward such an objective in developing a 
simple and efficient method to predict the dynamic  
effects in manipulators due to link flexibilities. 
2. Earlier Studies 
Dynamic analysis of robotic manipulators has been 
treated extensively in the literature for both forward 
and inverse dynamic situations (Kahn and Roth 1971; 
Hollerbach 1980; Huston and Passerello 1980; Luh, 
Walker, and Paul 1980; Bejczy and Paul 1981; Cvet- 
kovic and Vukobratovic 1982; Silver 1982; Walker 
and Orin 1982; Hollerbach 1983; Kane and Levinson 
1983; Huston, Passerello, and Harlow 1984). The 
dynamic deflections in mechanisms due to link  
flexibilities have also been analyzed (Dubowsky and 
Gardner 1975; Hossne, Soni, and Harvey 1980;  
Naganathan and Willmert 1980; Sunada and Dubowsky 
1981). The advances in the area of flexible spacecraft 
modeling (Likins 1974; Ho 1977) have been  
successfully applied to flexible manipulators by Huston 
(1982); Huston and Kelly (1982); and Singh and 
Likins (1983). The limitations of the rigid link  
assumption in the dynamic analysis of manipulators was 
first investigated by Book (1974). Significant  
contributions have since been made by Book (1974; 1977; 1984) 
and by Book, Maizza-Neto and Whitney (1975) in 
designing control schemes to overcome the limitations 
Naganathan and Soni 89 
Fig. 1. Planar manipulator. 
Fig. 2. Typical manipulator 
link with reference frames. 
due to flexible links. Recently, an elegant, nonlinear, 
modal simulation model has been proposed by Book 
(1984) for revolute jointed, spatial manipulators. Maa- 
tuk (1976) used a Lagrangian formulation together 
with a normal mode synthesis procedure to model the 
elastic behavior of tree-type chains and single closed- 
loop spatial mechanisms. Further improvements were 
made in manipulator analysis by Beazley (1978), who 
modeled slow-moving teleoperators using transfer 
matrices. An impressive procedure has been developed 
by Sunada and Dubowsky (1983) to determine the 
kineto-elastic deformations in industrial manipulators 
with links of any complex shape. The procedure uses 
NASTRAN to model the element structural matrices 
for the links. The matrices are then integrated with the 
system kinematic results obtained through the popular 
4X4 matrix schemes. The contribution of system 
deformations to the kinematics of the succeeding links 
is ignored in the formulation. The effect of the control 
system interactions is included, however, in predicting 
the end-effector displacement errors for a rigid as well 
as an elastic model of the manipulator structure. 
3. Problem Statement 
The work described in this paper addresses the issue of 
the interaction of elastic deformations with the gross 
motions at the manipulator joints, using a Newton- 
Euler formulation and Timoshenko beam theory. The 
latter theory is particularly important, since the links 
of most industrial manipulators are more  
appropriately modeled with no assumption of slendemess. The 
governing equations are derived considering the  
kinematics and kinetics of a differential segment on a  
typical manipulator link. While the method is easily 
I «\ 
adapted to three-dimensional manipulators with  
revolute and prismatic joints, the equations here are  
specifically derived for a planar manipulator with any  
number of revolute joints (see Fig. 1). 
4. Methodology 
The methodology can be organized into the following 
four steps: 
1. derivation of the kinematic and kinetic  
relations for a differential segment on a typical 
manipulator link, 
2. use of Galerkin's technique to render the  
governing equations in an integral form suitable 
for a finite element scheme, 
3. development of a simple and efficient finite 
element and derivation of system equations, 
4. derivation and solution of the system equations. 
4.1. Kinematic and Kinetic Relations 
Let (XbYfrZ^j be a base reference frame attached to 
the Ith link of a manipulator at its proximal end, as 
shown in Fig. 2. Let xyz be another frame of reference 
attached to the center of mass G of a differential  
segment on the Ith link. The Newton-Euler equations can 
be written for the differential segment as 
_f = dmaG, 
MG = HG, 
90 Coupling Effects of Kinematics 
Fig. 3. Free-body diagram 
for the differential segment. 
where F is the resultant force acting on the differential 
segment, aG is the absolute acceleration of G, and HG 
is the angular momentum of the differential segment 
about its center of mass. For the planar case, the latter 
reduces to 
HG = pIyasds€yb, 
(2) 
where p is the density of the material, as is the angular 
acceleration of the differential segment, and eXb, eyb, 
€Zb are the unit vectors along the Xbi, Ybi, and Zbi axes. 
For small perturbational motions of the differential 
segment (deformational displacements ux and uz and 
the rotation 6y), the following approximations are valid: 
€Zb = €z, 
(3) 
Let cobi and otbi be the angular velocity and angular 
acceleration of the base frame {XbYbZb)t. The angular 
velocity and angular acceleration of the differential 
segment are given by 
If aG is given by 
aG = axeXb + azeZb, 
(6) 
then 
(4) 
(Ds = (CObi + 0y)€yb, 
where 6y and 6y are the time derivatives of the  
rotational deformation of the differential segment. 
The absolute acceleration of the center of mass G 
will be obtained considering the origin of the base 
frame Obi. and the relative motion of G with respect to 
the (XbYbZb)i frame (see Fig. 2). 
aG = abi + cobiX(cobiXf)+_abt 
Xr+2'cobX vrei + arel, (5) 
where 
r=ux€Xb + (s+uz)eZb, 
vrei= uxeXb + uzeZb, 
arel=iix€Xb + uz€Zb, 
abl = abieXb + abzeZb, 
and where abi is the absolute linear acceleration of Obr 
fcl-fcH 
— ,.a. - 
CO 
b, 
abi - co 
0 -2co 
(Oh. 0 
JUxJ UxJ 
(7) 
The free-body diagram for the differential segment 
on the Xbi Zb. plane is shown in Fig. 3. From Timo- 
shenko beam theory, the transverse shear can be  
included in the model as 
G*-Mr(§-4 
(8) 
where kt is the Timoshenko shear coefficient, A is the 
area of cross section, and y is the shear modulus. 
Also, the moment-curvature relations yield 
rift 
My = EIyJf, 
(9) 
where E is the Young's modulus. 
From Fig. 3, we can write the governing equations 
Naganathan and Soni 91 
Fig. 4. Typical element on 
the manipulator link. 
for the differential segment as 
ds 
+fx = pAax, 
dM 
ds 
Z + Qx = plyas, 
(10) 
AE 
d2uz 
dz2 
+ fz = PAaz> 
where,/,, and^ are distributed external forces per unit 
length. These may simply be the gravity effects in the 
absence of any other external forces. 
The above partial differential equations will be 
solved using finite elements in the spatial domain and 
finite differences in the time domain. In order to be 
able to use the finite element method, we have to 
render the equations in an integral form, and we will 
accomplish this by using Galerkin's method. 
4.2. Galerkin's Method 
In Galerkin's method, we treat the displacements uz, 
ux, and the rotation 0y as the primary unknowns. 
Letting Suz, Sux, and S0y be arbitrary variations of 
these unknowns, we have the following integral: 
f( 
pAax — 
30, 
ds 
¦fx\ Su* + U>4az - AE-^ -fz\ 6uz 
+ [^-^-a]<^)<fc=o, (ii) 
where, sx and s2 locate the finite element on the Ith 
link (see Fig. 4). Substituting for Qx and My in Eq. (11) 
and partially integrating some of the terms, we have 
I pAaxSux + pAazSu, —fxSux —fzSuz 
= Uux Qx + S6y My + AE^ SuT. 
*X 1— J „. «4 
4.3. Development of a Finite Element for 
Manipulator Links 
For the development of the finite element, we will 
assume that the manipulator links are beams of  
uniform cross section. However, such an assumption is 
easily relaxed. For general cross sections, the cross- 
sectional area A(s) and the area moment of inertia Iy(s) 
may be used in the derivation as a function of the 
parameter s. Referring to Fig. 4, we can express the 
displacements uz, ux, and 6y as a function of nodal 
displacements using shape functions N^s) and N2(s) as 
'Nx(s) 0 0 N2(s) 0 0 1 
0 Nt(s) 0 0 N2(s) 0 
0 0 Nt(s) 0 0 N2(s) 
(£/*)i 
(£/*)¦ 
(0y)x 
(Vz)2 
(0yhJ 
where 
N1(s) = (s2-s)/{s2-sl), 
^2(s) = (s-sl)/(s2-sl). 
(13) 
(14) 
(12) 
The above linear functions are found to be adequate 
by observing the integrand of Eq. (12). Equation (13) 
can be written as 
{u)e=[N]e{q)e, (15) 
where {q}e is the vector of elemental nodal  
displacements. 
(q}/= [(^)i (t/Ji (0y)i (Uz)2 (Ux)2 (0y)2J. (16) 
92 Coupling Effects of Kinematics 
Taking the variation on both sides of Eq. (15), we have 
where 
S{u)e=[N]eS{q)e. (17) 
Substituting the above into Eq. (12) and performing 
the required differentiations and integrations, we have 
the governing equations of motion for an element on 
the z'th link: 
[JLMJe + [CL(q}* + [KUq), = (F)e. (18) 
[J]e is the elemental inertia matrix. 
[C]e is the Coriolis matrix due to the motion of 
the reference frame (XbYbZb)i of the zth 
link. 
[K]e is the elemental stiffness matrix = [Kc]e + 
[Kc]e is the conventional stiffness matrix. 
[Kb]e is the stiffness matrix due to the motion of 
the base reference frame (XbYbZb), of 
the Ith link. 
{F}e is the element force vector due to external 
forces, accelerations, gravity, etc. 
In order to avoid parasitic shear effects (shear lock) 
at lower aspect ratios, reduced order integration is 
adopted for the conventional stiffness matrix [Kc]e 
(Zienkiewicz 1977). These matrices have been  
included in the Appendix. 
4.4. Solution of Equations 
The elemental equations are to be properly assembled 
along with the appropriate boundary conditions to 
obtain the final system equations, corresponding to a 
set of user-defined system coordinates. 
Let [0,(0] be a time-varying compatibility matrix 
between the elemental and global coordinates at the 
nodes of a finite element on the i* link. If {q}^ is the 
vector of element global displacements for an element 
on the Ith link, the equations of motion can be written 
in global coordinates as 
[J],{fl}, + [C],{q}, + [K],{q}, = (F}„ (19) 
[J],= [*/(0]r[JU<M01, 
[C],= [0,(O]r[2[JU*i(Ol 
+ [CU*,(/)]L (20) 
[K],= [0,(Olr[[JU*,(O] 
+ [CU0,(O] + [K]e[0,(')]]. 
[0/(0] and [0(t)] are the first and second time  
derivatives of the compatibility matrices. In the absence 
of prismatic pairs, the system coordinates can be  
described along and about axes parallel to a stationary 
frame of reference at the base of the manipulator. In 
such cases, the procedure is easily automated and does 
not require the user to provide the compatibility  
matrices. These global, elemental matrices should then be 
assembled using a suitable assembly procedure to yield 
the set of system equations below: 
[J(Q,)],{4},+ [C(q,,q,)],{q}, 
+ [K(q„ q„ 4,)L{q}, (21) 
= {F(q„Q„q,)}.- 
If the actuator-servo effects can be simplistically 
represented in terms of a constant position gain (kp) 
and constant rate-gain (kv), then the system forcing 
function (Ft) may be modified using the perturbing 
torques as 
F'l = Ft-kpAql-kvAqt. (22) 
An iterative procedure was then used to solve the 
above set of coupled, nonlinear, ordinary differential 
equations (Bathe 1984). 
5. Case Study 
In order to demonstrate the capabilities of the  
methodology developed in this paper, an example of a  
flexible, planar 2-R manipulator will be presented here. 
The performance of the algorithm was investigated for 
a wide range of aspect ratios and the stability and  
convergence were monitored. 
Naganathan and Soni 93 
Fig. 5. Joint motion program 
for the case study. 
Fig. 6. Horizontal tip error. 
24.00- 
1B.00- 
£ 12.00" 
6.00- 
.oo-f 
.00 
1.00 1.50 
TIME (sees.) 
2.00 
2.50 
The results were obtained in three modes by  
providing a soft-switch in the computer code: a) complete 
nonlinear model, b) linearized analysis, and c) quasi- 
static analysis. In mode (b), the kinematic coupling 
between the links is ignored while evaluating the  
reference frame kinematics for each of the links. In this 
case, the final set of equations reduce to a system of 
linear, time-variant equations. The vibrational  
response may then be computed using a noniterative, 
integration scheme. In mode (c), a quasi-static solution 
is obtained by ignoring the inertial and damping terms. 
The value of the quasi-static solution is that it provides 
a quick and reasonable approximation of the  
deformation time-histories (Likins 1974; Hopkins 1976). An 
approximate bound on the amplitude of the dynamic 
deformations can also be observed. One would expect 
the vibrational response to display an oscillatory  
behavior about the quasi-static solution. This provides an 
additional source to check the reliability of the results 
obtained using the methodology presented here. 
The results will be presented in this section for a 
flexible 2-R planar revolute manipulator with the  
following design parameters: 
length of the links = 1000 mm, 
area of cross section = 315 mm2, 
area moment of inertia = 10000 mm4. 
Gravity effects were ignored in this case study in 
order to isolate the dynamic flexibility effects. Both 
joints were driven using the motion profile shown in 
Fig. 5. To start with, structural constraints were  
imposed at the joints of the manipulator (i.e., actuator- 
Nonlinear vibrational 
Linear Vibrational 
Quasi-St at ic 
4.00-1 
-12.00 
•16.00 
.00 
.50 
1.00 1.50 
TIME (secs.l 
2.00 2.50 
servo effects were ignored) in order to study the  
relative merits of the nonlinear and linear models for a 
flexible manipulator structure. Under such a  
constraint, Fig. 6 compares the horizontal tip error at the 
end-effector for nonlinear and linear analyses. The 
nonlinear model can predict significantly higher peak 
deformations as compared to the linear analysis, thus 
demonstrating the significance of the nonlinear  
coupling effects of flexibilities in this case. A similar  
behavior is shown in Fig. 7 for the vertical tip error at the 
end-effector. Also, the nonlinear vibrational response 
curve can be seen to display an oscillatory behavior 
about the quasi-static solution, indicating the stability 
of the numerical procedure used to obtain the results. 
The peak deformations are grossly underpredicted, 
however, by the quasi-static analysis in this example. 
Hence, for the case of a flexible manipulator, such a 
quasi-static analysis may not be adequate if one were 
to be interested in calculating the maximum bound on 
the tip errors. 
94 Coupling Effects of Kinematics 
Fig. 7. Vertical tip error. 
Fig. 8. Base joint torques. 
Nonlinear Vibrational 
Quas1-Stat1c 
Nonlinear Vibrational 
• Rigid Body Dynamics 
15.00" 
7.80- 
.60" 
-B.B0 
¦13.80- 
¦21.00 
.00 
.50 
1.00 1.50 
TIME (secs.l 
2.00 
2.50 
In addition to predicting the deformations in the 
system, useful results are obtained for the reaction 
moments at the joints of the manipulator. These  
reaction moments would then be the anticipated driving 
torques at the actuators of the manipulator for the 
given command profiles. For the base joint of the  
manipulator, Fig. 8 compares the predicted torque with 
the torque curve computed from rigid-body  
assumptions. The difference in the time-history of the torques 
may possibly be interpreted as the required  
feedforward compensation (given the command motion  
profiles for the joints) for the base joint actuator torque 
due to the distributed nature of the inertial loads and 
the nonlinear kinematic coupling effects. 
Studies on manipulators have often stressed the 
significant contribution of actuator-servo effects to 
end-effector trajectory errors. It will be interesting to 
study the relative contribution of these servo-effects for 
the case of the flexible manipulator analyzed earlier. 
Constant position and rate gains were calculated based 
on the reflected inertia at the actuator joints, as pro- 
12.54-1 
7.41 
2.29 
-2.84- 
-7.96 
-13.09 
.00 
.50 
1.00 
1.50 
2.00 
2.50 
TIME (sees.) 
posed by Paul (1981). The system matrices were then 
suitably augmented with these gains. Figure 9  
compares the tip errors with the results presented for  
structural joint constraints. The complete nonlinear model 
incorporating servo-effects may be seen to identify 
significantly higher tip errors as compared to a simple, 
linear case based on structural methodologies. 
6. Summary and Conclusions 
In this paper, a finite-element model has been  
developed to determine the nonlinear effects of link  
flexibilities when a manipulator undergoes gross motions at 
the joints. The elements were developed from first 
principles using Newton-Euler laws of motion and 
Timoshenko beam theory. The latter theory, in  
particular, will then allow one to model most manipulator 
configurations that include both slender as well as 
short beam members. The procedure was derived in 
detail for the case of a planar manipulator. For an 
Naganathan and Soni 95 
Fig. 9. Tip error with joint 
servo-effects. 
Compliant Nonlinear 
Structural Linear 
Element Coriolis Matrix: [C]t 
20.00n 
7.00- 
-6.00- 
£ -19.00- 
-32.00" 
-45 00' 
"Vs.. 
\ 
r 
j 
w 
.//^V— 
0 
2pAcobl/3 
0 
0 
pA(obl/3 
0 
— 2pA(obl/3 
0 
0 
-pA(oblp 
0 
0 
0 
0 
0 
0 
0 
0 
0 
0 
0 
0 
2pA(ot 
0 
//3 
-pAcobl/3 
pA(obl/3 
0 
— 2pAoibl/3 
0 
0 
0 
0 
0 
0 
0 
0 
Element Conventional Stiffness Matrix: [Kc]t 
- 
- 
.00 
I 
.50 
I ! 
1,00 150 
TIME (sees ) 
I 
2.00 
—I 
2 50 
AE/l 
0 
0 
-AE/l 
0 
0 
0 
My// 
My/2 
0 
-k,Ay/l 
k,Ay/2 
0 
My/2 
Eiyii 
+ 
0 
-My/2 
-Eiyii 
+ 
k,Ayl/6 
-AE/l 
0 
0 
AE/l 
0 
0 
0 
-k,Ay/l 
-My/2 
0 
k,Ayll 
-My/2 
0 
My/2 
'Ely/I 
k^yl/6 
0 
-My/2 
Eiyii 
+ 
k,Ayl!3 
arbitrarily commanded gross motion, the analysis 
demonstrated that the nonlinear interactions  
contribute significantly to the displacement errors and hence 
they should not be ignored in the analysis.  
Furthermore, the complete nonlinear model has been  
enhanced to take into account significant actuator-servo 
effects. The advantage of the procedure developed 
here is that it can also be easily extended to spatial 
manipulators with prismatic pairs. 
Appendix: Element Matrices 
Element Inertia Matrix: [J]e 
pAl/3 0 0 pAl/6 0 0 
0 p Al/3 0 0 pAl/6 0 
0 0 plyll3 0 0 pIyl/6 
pAl/6 0 0 pAl/3 0 0 
0 pAl/6 0 0 pAl/3 0 
. 0 0 pIyl/6 0 0 pIyl/3 
Element Conventional Stiffness Matrix after 
Reduced Order Integration 
AE/l 
0 
0 
-AE/l 
0 
0 
0 
k,Ay/l 
My/2 
0 
-k,Ay/l 
My/2 
0 
My/2 
Elyll 
+ 
k,Ayll4 
0 
-My/2 
-Eiyii 
+ 
k,Ayl/4 
-AE/l 
0 
0 
AE/l 
0 
0 
0 
-k,Ay/l 
-My/2 
0 
k,Ay/l 
-k.Ay/2 
0 
My/2 
-Eiyii 
+ 
k,Ayl/4 
0 
-My/2 
Eiyii 
+ 
k,Ayl/4 
Element Base Motion Stiffness Matrix: [KJ, 
-pAwll/3 
pAabl/3 
0 
-pAco2bl/6 
pAabl/6 
0 
-pAabt/3 
-pA(o2bl/3 
0 
-pAabt/6 
-pA(oil/6 
0 
0 
0 
0 
0 
0 
0 
-pA(olf/6 
pAabl/6 
0 
-pAwim 
pAabl/3 
0 
-pAabl/6 
-pAcoil/6 
0 
-pAabl/3 
-pAw\lll 
0 
0 
0 
0 
0 
0 
0 
96 Coupling Effects of Kinematics 
Element Force Vector: {F)e 
pAl(co2b(2sx + s2)/6 - abJ2) +/J/2 
-pAl(ab(2sx + s2)/6 + abJ2) +/J/2 
-pIyabl/2 
pAl((ol(sx + 2*2)/6 - abJ2) +fzl/2 
-pAl(ab(sx + 2s2)/6 + abx/2) +fxl/2 
I -pIyabl/2 
References 
Bathe, K. J. 1984. Numerical methods infinite element 
analysis. Englewood Cliffs, N.J.: Prentice-Hall. 
Beazley, W. G. 1978. The small motion dynamics of  
bilaterally coupled kinematic chains with flexible links. Ph.D. 
thesis, University of Texas, Austin. 
Bejczy, A. K., and Paul, R. P. 1981. Simplified robot arm 
dynamics for control. Proc. Joint Automatic Contr. Conf., 
Paper WP 1-4:00, pp. 261 -262. 
Book, W. J. 1974 (April). Modelling, design, and control of 
flexible manipulator arms. Ph.D. thesis, Department of 
Mechanical Engineering, Massachusetts Institute of  
Technology, Cambridge, Mass. 
Book, W. J. 1977. Analysis of massless elastic chains with 
servo-controlled joints. J. Dyn. Sys., Meas., Contr. 
101(3):187- 192. 
Book, W. J. 1984. Recursive Lagrangian dynamics of f'exible 
manipulator arms. Int. J. Robotics Res. 3(3):87- 101. 
Book, W. J., Maizza-Neto, O., and Whitney, D. E. 1975. 
Feedback control of two beam, two joint systems with  
distributed flexibility. ASME J. Dyn. Sys., Meas., Contr. 
97(G.4):424-431. 
Cvetkovic, V., and Vukobratovic, M. 1982 (Nov.-Dec). 
Computer-oriented algorithm for modeling active spatial 
mechanisms for robotics applications. IEEE Trans. Sys., 
Man, Cyber. SMC-12(6):838-847. 
Dubowsky, S., and Gardner, T. N. 1975 (May). Dynamic 
interactions of link elasticity and clearance connections in 
planar mechanical systems. ASME J. Eng. Industry 
97(2):652-661. 
Herrick, S. 1982. Model reference adaptive control of an 
industrial manipulator. M.S. thesis, University of  
California, Los Angeles. 
Ho, J. Y. L. 1977 (Feb.). Direct path method for flexible 
multibody spacecraft dynamics. J. Spacecraft and Rockets 
(AIAA) 14(2): 102-110. 
Hollerbach, J. M. 1980 (Nov.-Dec). A recursive Lagrangian 
formulation of manipulator dynamics and a comparative 
study of dynamics formulation complexity. IEEE Trans. 
Sys., Man, Cyber. SMC-10(11):730-736. 
Hollerbach, J. M. 1983. Wrist-partitioned inverse kinematic 
accelerations and manipulator dynamics. Int. J. Robotics 
Res. 2(4):61-76. 
Hopkins, A. S. 1976. The motion of interconnected flexible 
bodies. Ph.D. thesis, University of California, Los Angeles. 
Hossne, A. J., Soni, A. H., and Harvey, J. W. (1980). Kineto- 
elastodynamic analysis of mechanisms by finite element 
formulations. ASME Paper 80-DET-103. 
Huston, R. L. 1982. Multibody dynamics including the 
effects of flexibility and compliance. Computers and 
Structures 14(5-6):713-720. 
Huston, R. L., and Kelly, F. A. 1982 (May-June).  
Development of equations of motion of single arm robots. IEEE 
Trans. Sys., Man, Cyber. SMC-12(3):259-266. 
Huston, R. L., and Passerello, C. E. 1980. Multi-body  
structural dynamics including translation between the bodies. 
Computers and Structures 12(5):713 - 720. 
Huston, R. L., Passerello, C. E., and Harlow, M. W. 1984 
(Dec). Dynamics of multi-rigid body systems. J. Applied 
Mechanics 45(4):889-894. 
Kahn, M. E., and Roth, B. 1971 (Sept.). The near  
minimum-time control of open-loop articulated kinematic 
chains. J. Dyn. Sys., Meas., Contr. 93, Series G (3): 164- 
172. 
Kane, T. R., and Levinson, D. A. 1983. The use of Kane's 
dynamical equations in robotics. Int. J. Robotics Res. 
2(3):3-21. 
Likins, P. W. 1974 (Feb.). Dynamic analysis of a system of 
hinge-connected rigid bodies with non-rigid appendages. 
Tech. Rept. 32-1576. Pasadena, Calif.: Jet Propulsion 
Laboratory. 
Luh, J. Y. S., Walker, M. W., and Paul, R. P. 1980 (June). 
On-line computational scheme for mechanical  
manipulators. J. Dyn. Sys. Meas., Contr. 102:69-76. 
Maatuk, J. 1976. A study of the dynamics and control of 
flexible spatial manipulators. Ph.D. thesis. Mechanics and 
Structures Department, University of California, Los 
Angeles. 
Naganathan, G., and Willmert, K. D. 1980 (Nov., Chicago). 
Special finite elements for quasi-static deformations and 
stresses in planar mechanisms. ASME Paper 80-WA/DSC- 
35. 
Paul, R. P. 1981. Robot manipulators: mathematics,  
programming, and control—the computer control of robot 
manipulators. Cambridge: MIT Press. 
Silver, W. M. 1982. On the equivalence of Langrangian and 
Newton Euler dynamics for manipulators. Int. J. Robotics 
Res. l(2):60-70. 
Singh, R. P., and Likins, P. W. 1983. Manipulator interac- 
Naganathan and Soni 97 
tive design with interconnected flexible elements. Proc. 
Amer. Contr. Conf. Paper No. Ta6-11:00, pp. 505-512. 
Sunada, W., and Dubowsky, S. 1981 (July). The application 
of finite element methods to the dynamic analysis of 
flexible spatial and co-planar linkage systems. ASME J. 
Mech. Design 103(3):643-651. 
Sunada, W. H., and Dubowsky, S. 1983 (March). On the 
dynamic analysis and behavior of industrial robotic  
manipulators with elastic members. J. Mechanisms.  
Transmissions, and Automation in Design 105:42-51. 
Walker, M. W., and Orin, D. E. 1982 (Sept.). Efficient  
dynamic computer simulation of robotic mechanisms. J. 
Dyn. Sys., Meas., Contr. 104:205-211. 
Zienkiewicz, O. C. 1977. The finite element method. 3rd ed. 
United Kingdom: McGraw-Hill. 
98 Coupling Effects of Kinematics 
R. Vijaykumar 
K. J. Waldron 
M. J. Tsai 
Abstract 
Broadly speaking, the regional structure of a manipulator, 
which consists of the three inboard joints and their associated 
members, determines the workspace shape and volume. 
The orientation structure, which for a six-degrees-of  
freedom manipulator consists of the three outboard joints and 
members, determines the geometric dexterity or orientation 
potential of the manipulator. It is possible to determine the 
optimal dimensions of the regional structure for a given total 
length, using straightforward geometric arguments. By the 
use of the spherical counterpart ofGrashof's theorem  
formulated by Freudenstein (1964-65), it is also possible to show 
that there is an optimum geometry of the orientation structure. 
Two methods of characterizing geometric dexterity are 
utilized in this paper. The first is the concept of a dexterous 
workspace, which is a portion of the workspace within which 
the hand may assume any orientation. Although the  
dexterous workspace is a very useful concept for theoretical 
purposes, it is of limited practical utility because mechanical 
joint motion limits usually preclude its existence in real 
industrial robot structures. The second method of  
characterizing geometric dexterity is to trace the portion of the  
workspace within which the hand can assume a specified  
orientation. 
In this paper, the geometric conditions for the existence of 
a dexterous workspace are formulated for geometrically 
optimum, six-revolute manipulator structures. The optimiza- 
The authors wish to acknowledge the support of the National 
Science Foundation, Mechanical Systems Program, grant number 
MEA 8304735. 
Geometric 
Optimization of Serial 
Chain Manipulator 
Structures for 
Working Volume and 
Dexterity 
tion criteria used include freedom from geometric  
singularities. We show that for an optimal geometry, singular  
positions can be completely excluded with small reductions of the 
joint motion ranges. These reductions have a negligible effect 
on the geometric performance of the system. 
1. Introduction 
Rect ntly, many optimization techniques that  
concentrate chiefly on workspace volume have been applied 
to manipulator workspaces. Roth (1975) was one of 
the first researchers to investigate the relationship 
between kinematic geometry and manipulator  
workspaces. Since then, there have been several attempts to 
delineate and analyze workspaces: Shimano and Roth 
(1976); Kumar and Waldron (1981, 1980); Sugimoto 
and Duffy (1981a, 1981*, "to appear"); Gupta and 
Roth (1982); and Tsai and Soni (1981). Yang and Lee 
(1982, 1983, 1984) and Lee and Yang (1983) have 
established performance criteria for manipulators on 
which optimization techniques have been based. It is 
felt that the same conclusions can be reached more 
easily by studying the geometry of the manipulator 
structure (Vijaykumar 1985). It is extremely difficult 
to develop a theory that exhausts all possibilities, but 
the basis for such a procedure is established in this 
paper. This study is restricted to six-degrees-of-free- 
dom serial chain manipulators, although the basic 
principles can easily be applied to any robot geometry. 
The manipulator structure can be subdivided into a 
regional structure and an orientation structure. The 
regional structure, or transport structure, transports the 
hand to the required position. This involves the first 
Vijaykumar, Waldron. and Tsai 99 
Fig. 1. Geometric modeling 
—parameters of member i. 
three links and joints in a six-degrees-of-freedom  
manipulator. These joints are called the inboard joints. 
The orientation structure consists of the outboard 
joints and performs the function of orienting the hand 
as desired. 
The regional structure (Tsai and Soni 1981) consists 
of the arm and the elbow; the wrist joints comprise the 
orientation structure. Ideally, the inboard joints can 
move the reference point to the desired position, and 
the outboard joints permit the hand to assume the 
desired orientation by rotating the hand about an axis 
through the reference point. In other words, the trans- 
lational and rotational components of motion are 
decoupled. This is not generally the case, however. 
Fortunately, it is possible to make this coupling weak, 
and most practical robot manipulator geometries  
illustrate this fact. 
The operating region or workspace of a manipulator 
is characterized by a reachable workspace and a  
dexterous workspace (Kumar and Waldron 1981). The 
reachable workspace is defined as the volume or space 
within which a reference point on the hand (end  
effector) can be made to coincide with any point in space. 
The dexterous workspace is the volume within which 
the robot hand has complete manipulative capability. 
With a reference point in the dexterous workspace, the 
hand can be completely rotated about any axis 
through that point. Geometric dexterity is an  
important index of performance for a manipulator. For a 
general purpose manipulator, the objective is to  
maximize the volume of the reachable workspace and at 
the same time have the dexterous workspace as large a 
fraction of the reachable workspace as possible. It 
should be noted, however, that real manipulators with 
joint motion limits rarely have dexterous workspaces. 
Nevertheless, the concept is useful for design  
optimization. 
In this discussion, it is assumed that all joint axes 
are either successively parallel or perpendicular to 
each other: i.e., all twist angles (a,) are either 0 degrees 
or 90 degrees. In addition, for each member either the 
joint offset (r,) or the link length (at) is zero. (This 
notation is shown in Fig. 1.) It is assumed that there 
are no limits on joint rotation, although this restriction 
will not be adhered to later in the discussion to arrive 
at more general conclusions. The orientation structure 
first deals with the objective of maximizing the  
dexterity of the wrist. In Section 3, the transport structure is 
optimized with the intention of maximizing the  
reachable workspace. 
2. The Orientation Structure 
The range of orientations achieved by the hand is at a 
maximum when the axes of the last three joints  
intersect at right angles: a4 = a5 = 90 degrees. In this  
configuration, if there are no joint motion limits, the 
hand can be rotated completely about any line through 
R, the point of concurrence of the three axes. This can 
be proved by considering the spherical indicatrix of 
axes 4, 5, and 6 with an arbitrarily oriented  
hypothetical axis / through point R. This axis is fixed in space 
100 Geometric Optimization 
Fig. 2. The spatial 4-R  
linkage with axes 4, 5, 6, and i. 
Fig. 3. Spherical indicatrix 
formed by axes 4, 5, 6, and i. 
with respect to the world coordinates (see Fig. 2). If 
point R is stationary, links 1, 2, and 3 are stationary, 
and the only nonzero joint rates are those  
corresponding to axes 4, 5, and 6. The spherical Grashof criterion 
(Freudenstein 1964-65) is analogous to the planar 
Grashof criterion except that the link lengths between 
adjacent joints in the planar four-bar linkage are  
replaced by the angles between adjacent joint axes in the 
spherical four-bar linkage. 
In Fig. 3, a = aA = 90 degrees, and b = a5 = 90 
degrees. The angles of the links in a spherical  
mechanism can always be replaced by their supplements. 
Hence c and d are less than or equal to 90 degrees. 
Clearly, either c or d is the smallest link angle and the 
largest link angle is 90 degrees. Therefore, the sum of 
the largest and the smallest link angles is always less 
than the sum of the other two link angles, so the 
spherical Grashof criterion is satisfied. The two joints 
adjacent to the smallest link angle (c or d) can rotate 
completely. Since one of these two joints is always 
joint /', complete rotation about an arbitrarily oriented 
axis (through the point of concurrence) is possible. 
Conversely, if either of these angles (q:4 or as) is less 
than 90 degrees, there will always be rotation axis 
directions for which the smallest angle is not adjacent 
to the rotation axis—specifically the rotation axis 
direction that is normal to both axis 4 and axis 6. 
Thus, the above condition is both necessary and  
sufficient. 
If the reference point P were located (defined) at the 
point of concurrence of axes 4, 5, and 6, each  
reachable point in space would be one at which the hand 
could rotate completely through 360 degrees about any 
axis through that point. In other words, every  
reachable point would belong to the dexterous workspace 
(Kumar and Waldron 1980). However, the point of 
interest on the hand (the reference point) is not usually 
at the point of concurrence. Hence P is not coincident 
with R. This means that rotation about an axis 
through P requires rotation about axes 1, 2, and 3. 
Thus the coupling between the regional and the  
orientation structures comes into play, and the rotation 
about an axis through P may now be limited. The  
dexterous workspace no longer coincides with the  
reachable workspace, but it is still optimal for the  
concurrence of joint axes 4, 5, and 6. 
The presence of motion limits does not invalidate 
this argument. In a planar four-bar linkage, the joints 
Vijaykumar, Waldron, and Tsai 101 
Fig. 4. A. Generating curve 
where the first two joint axes 
are orthogonal and do not 
intersect. B. Generating 
curve where the first two joint 
axes are orthogonal and 
intersect. 
opposite to the ones that rotate completely can rock 
through an angle of 180 degrees or less. This is also 
true in the spherical case. If axes 4 and 6 can rotate 
through 360 degrees and axis 5 can execute the range 
0 < 05 < 180 degrees, the range of orientations that 
can be assumed by the hand is not affected. Any  
further restrictions on the joint rotations will reduce the 
dexterity of the manipulator. Nevertheless, the  
optimum configuration for the outboard joints is one in 
which axes 4, 5, and 6 are concurrent and successively 
orthogonal. By application of the spherical sine and 
cosine rules, it is possible to show that for a given 
range of rotation about axis 4, say, the range of  
rotation about an arbitrary axis 4 through the concurrency 
point is maximized when axes 4 and 5 are orthogonal. 
Similar arguments apply to the other axes. 
It should be noted that although some industrial 
robots have rotation capability about axis 5  
approaching 180 degrees, it is usually in the range of — 90  
degrees < 05 < 90 degrees, which does not satisfy the 
above requirement. 
3. The Regional Structure 
It is convenient to define the length of the manipulator 
as L, where 
and either at or r, = 0. The inboard members will be 
optimized on the basis of workspace volume for the 
same manipulator length. Care is also taken to insure 
that there are no voids in the reachable workspace. In 
practice, however, the designer often feels the need for 
small voids to reduce interference with the structure. 
This problem varies with every manipulator and 
therefore is beyond the scope of this study. 
It is easy to see that the workspace is symmetric 
about axis 1. Thus, the workspace can be described by 
considering its intersection with a radial plane through 
the axis of symmetry. In a cylindrical coordinate  
system, this plane is the R — Z plane and R = 0 is the 
axis of symmetry. Lee and Yang (1983) describe this 
intersection as a circular projection on the R — Z 
plane. In addition, if ax = 90 degrees, the workspace is 
» 
H 
(b) 
symmetric about another axis perpendicular to axis 1 
passing through the intersection of the normal  
between axes 1 and 2 with axis 1. 
Consider the situation where axes 1 and 2 are  
orthogonal: ax = 90 degrees. For the first link, there are 
two possible cases: ax # 0 and ax = 0. Fig. 4 shows the 
curves generated by forcing the manipulator into  
extreme positions in each of these two cases. The  
workspace in the first case is a torus: the generating curve is 
a circle of radius L — ax and the center of the circle 
moves about axis 1 in a circle of radius ax. 
When ax = 0, the workspace is a sphere of radius L. 
If ax =£ 0, a family of tori is generated, but each torus 
102 Geometric Optimization 
Fig. 5. Generating curves 
when first two axes are  
parallel. 
Fig. 6. A. Generating curve 
of a workspace whose first 
two joint axes are orthogonal 
with t2 non-zero. B.  
Maximum attainable volume of 
the same. 
(a) 
is within the volume of this sphere of radius L and the 
volume of the torus decreases as ax increases. Thus for 
a given L, the maximum workspace volume is  
obtained when ax = 0 and axes 1 and 2 intersect. 
If ax =0 degrees, the first two axes are parallel. In 
this case, the third axis cannot be parallel to axes 1 
and 2, because (see the optimum orientation structure 
of Section 2) the manipulator would always be  
reciprocal to a zero pitch screw axis through R parallel to 
axes 1, 2, and 3 (i.e., a geometrically singular structure) 
(Waldron, Wang, and Bolin, 1984). This is the reason 
that the numerous four- and five-degrees-of-freedom 
designs available commercially with parallel axes 1, 2, 
and 3 do not lend themselves to expansion to six  
degrees of freedom. On the other hand, if the third axis is 
perpendicular to the second, the right circular torus of 
Fig. 4 is distorted into a toroid (see Fig. 5). For a given 
L, the volume of this toroid is always less than that 
obtained when the first two axes intersect at right 
angles. This is true regardless of the value of ax. 
The preceding argument still remains valid, even if 
the restriction of no mechanical motion limits on the 
joints were removed, although the shape of the  
workspace would change. Thus the optimum workspace 
volume is obtained for a manipulator whose joints are 
» 
m m 
all rotary joints and the first two joint axes intersect at 
right angles. 
Consider now link 2 — r2, a2, and axis 3. If r2 were 
nonzero irrespective of whether a2 is zero or not, the 
resulting generating curve would be a circle with a 
radius L — r2. The maximum achievable workspace 
would be a sphere of radius R and volume V given by 
R = ^1{L 
An 
r2f + r22; V = — (L2 - 2r2L + 2r22)3'2. 
The workspace has a cylindrical void of radius r2 (see 
Fig. 6). Without this offset (r2 = 0), the maximum 
volume is that of a sphere of radius L and is obviously 
larger. 
Vijaykumar, Waldron. and Tsai 103 
Fig. 7. Two optimal  
manipulator geometries. 
Thus, whether axes 2 and 3 are perpendicular or 
parallel, r2 = 0 is required for an optimum  
configuration. If a2 is zero, axis 3 intersects axis 2 at 90 degrees 
(a2 = 0 degrees, as this is a degenerate case in which 
axes 2 and 3 coincide). A problem of geometric  
singularity is caused by axis 3 intersecting with axis 2 at the 
point of intersection of axes 1 and 2 (axes 1, 2, and 3 
are concurrent) (Waldron, Wang, and Bolin, 1984). If 
we consider the optimum configuration for the  
orientation structure (where axes 4, 5, and 6 are  
concurrent), the manipulator is always reciprocal to a zero 
pitch screw axis through the two points of  
concurrence. If a2 =£ 0 and a2 = 90 degrees (axis 3 is at 90 
degrees to axis 2), joint 3 is subjected to large twisting 
moments about an axis perpendicular to axis 3, as in 
most practical applications, the load on the  
manipulator hand is usually in the vertical direction (especially 
in any pick-and-place operation). Although this  
arrangement is geometrically viable, practically, a2 = 
0 degrees is a better choice, especially as the  
workspaces in both cases are identical. 
This elimination process leaves the possibility of 
axis 3 being parallel to axis 2 with r2 = 0 and a2 =£ 0. 
Thus, the optimum arrangement for the regional 
structure is one in which axes 1 and 2 are  
perpendicular and intersecting and axis 3 is parallel to axis 2. 
Case (a) 
Case (b) 
4. The Geometrically Optimum Structure 
In Section 2, we noted that the optimal structure  
required axes 4, 5, and 6 to be concurrent. In Section 3, 
we concluded that axes 1 and 2 should be  
perpendicular and intersecting and axis 3 should be parallel to 
axis 2. The geometry of link 3 still remains undecided. 
Mechanical difficulties preclude the possibility of 
axis 4 intersecting axis 3 normally at a point that is far 
from the plane of the regional structure. This plane is 
normal to axes 2 and 3 and includes the intersection 
of axes 1 and 2. This arrangement results in large  
torsional moments at the elbow, although geometrically 
it is a viable one. Also, an argument based on an  
analysis similar to the one illustrated in Fig. 6 can be made 
against a nonzero r3— the offset on axis 3 should be 
made zero for an optimal structure. 
If the offset on axis 3, r3, is zero, then there are 
three possibilities that can be considered (Fig. 7) for an 
optimal structure. 
1. Axis 4 is parallel to axis 3 (a3 = 0 degrees). 
2. Axis 4 is perpendicular to axis 3 and intersects 
it (a3 = 90 degrees and a3 = 0). 
3. Axis 4 is at right angles to axis 3 (a3 = 90  
degrees) with #3 y= 0. 
The third option is not very appealing because it 
creates undesirable torsional loading on joint 3. Thus, 
we must decide between the first two options. Later, 
when geometrical singularities are considered in 
greater detail in Section 7, it will be shown that Case 
(a) in Fig. 7 is a better structure than Case (b). These 
two optimal structures are shown in figure 7. We can 
conclude that \m — n\ = q is geometrically the best 
possible configuration. As Fig. 8 shows, \m — n\ > q 
results in a spherical void in the workspace, and 
104 Geometric Optimization 
Fig. 8. Relation of workspace 
boundaries to lengths of 
manipulator dimensions. 
Fig. 9. The workspace for 
the optimal structure of 
Fig. 7. 
Case I : (m-n| greater than q 
m+n+q 
Case II : 1m-nj less than q 
m+n+q 
\m — n\ < q causes an overlap of workspace  
boundaries. Also the hand length q should be minimized. As 
we mentioned earlier, a zero value for q would be the 
best possible choice, but this is not usually  
mechanically feasible. The definition of the reference point 
could depend on the operation, and q cannot always 
be controlled. Thus, the ideal geometry is one in which 
q = 0 and m = n. 
5. The Dexterous Workspace 
Let us consider the two optimal structures shown in 
Fig. 7, which have a reachable workspace bounded by 
two concentric spheres of radii rx and r2 (as shown in 
Fig. 9 for m > ri). Figure 9 shows that the shaded 
r, = m + n + q 
r = m + n 
a 
rb = m - n 
r„ = m - n - q 
workspace is a dexterous workspace. Then let us  
consider a hypothetical sphere S centered at any point Q 
in the reachable workspace with a radius q. If the  
reference point P is made to coincide with Q, the point 
of intersection of axes 4, 5, and 6 (point R) lies  
somewhere on this sphere (see Fig. 10). If, with P  
positioned at a point Q in space, R can be located at any 
arbitrary point on the hypothetical sphere S, Q belongs 
to the dexterous workspace. In such a case, axis 6 
(along line PR) can lie along all generators of any cone 
with the vertex at P, and the hand can rotate  
completely about any of the infinity squared lines (axes) 
through Q (or P), as there is no limit on 06. 
Now, if/? is placed at any of the infinity squared 
points on S, suitable rotations about axes 4, 5, and 6 
can force P to coincide with Q, the center of S. Based 
on the discussion in Section 2, we can easily see that 
the hand can assume any orientation and axis 6 can lie 
along any of the infinity of lines through R. A similar 
discussion can be found in Gupta and Roth (1982). 
If R can be positioned at any arbitrary point on S 
(P can always be made to coincide with the center Q), 
Q belongs to the dexterous workspace. Furthermore, 
in an axisymmetric workspace, if/? can be positioned 
on any point on the projection of the sphere S on the 
Vijaykumar, Waldron, and Tsai 105 
Fig. 10. Dexterity of  
manipulators. 
HAND ORIENTATION 
*• JtOT 0*« VIIW 
- nor rvo uitwt 
• fflKCUM |MMX..t 
cmcttuc iwnvioiwT i 
1- ^^,— 
<- ¦ • 0.5 yT 
1- n ¦ 0.5 / 
tL q • 0.0 / 
1- / 
1- 
3- \ 
. Note : The \ 
1- dexterous and \ 
the reachable \^ 
*" workspace boundaries ^^^ 
f' are Identical. «~^. 
1- Pi / 
J- \\ / 
«- \ ^ -*^ 
t- \ 
1- >v 
1- ^v^^^ 
1- —¦ 
r = m + n 
and 
rb = m — n. 
Hence, the dexterous workspace is denned by 
m — n + q < r < m + n — q. 
If the reference point were located at the point of 
concurrence of axes 4, 5, and 6 (as discussed in Section 
2), the dexterous and reachable workspaces would be 
identical, and 
m — n<r< m + n 
HAND ORIENTATION 
DRAW I0UNDARV 
MtPVlAYW MMVTtat 
CrrtCTlw umtm/joiht mux 
ielMTt tiaruciKKT 
1. 
1. 
¦>- 
• - 
1- 
- 
1. 
1- 
- 
3- 
4. 
1. 
1- 
T. 
1. 
1- 
• - 
n ¦ 0.500 yT 
n • 0.425 / j/77 
q - 0.075 / ////// 
'/< 
//fffi/, 
/ The // 
Dexterous / / 
workspace // 
V///// 
X 
/// 
R — Z plane (i.e. on or within the circle of radius q, 
centered at Q), R can be placed anywhere on the 
sphere. Hence, to prove that a point Q on the R — Z 
plane belongs to the dexterous workspace, it is  
sufficient to prove that point R can be placed anywhere on 
or within the circle of radius q centered on Q. 
In Fig. 9, point R can reach any point between the 
dotted lines a and b. Hence, all points belonging to the 
shaded region, which is denned by 
rb + q < r < ra - q, 
belong to the dexterous workspace. Also, 
would determine the workspace. 
6. Joint Limits 
In this section, we explore the effect of mechanical 
joint limits on the reachable and dexterous workspaces 
of a manipulator. The manipulator structures, which 
have thus far been considered optimal, are used as an 
example (see Fig. 6). 
First, limits are imposed on the inboard joints, and 
the effects of limits on dx,62, and 03 are examined. 
Let joint 1 be limited by 
\m' i 
where 6lm is a positive value less than 180 degrees. 
The sweep of the arm is restricted, and the workspace 
is not axisymmetric anymore. 6lm has no effect,  
however, on the cross-section of the workspace (the  
intersection of the workspace with an R — Z plane). The 
volumes of the reachable and dexterous workspaces are 
proportional to 6lm. Since the orientation and regional 
structures are not usually decoupled when 0, is close 
to 6lm or —QXm, the small rotation about axis 1, which 
is necessary to perform a 360 degree rotation of the 
hand about a general axis through the reference point, 
may not be possible. Of course, if q = 0, this effect is 
absent due to complete decoupling. In any case, it is 
106 Geometric Optimization 
Fig. 11. A. Workspace for 
the optimal structure-effect of 
joint limits, with m = n, 
q = 0. B. Workspace for  
optimal structure with 
|m — n| = q = 0. 
.i 
easy to see that the designer should strive to make 
6Xm= 180 degrees. 
To simplify matters, let q = 0 and m = n. Now, 
consider the joint limits for axes 2 and 3 given by 
and 
or 
-180° <0,<9O' 
90° < 03 < 270° for case (a) 
0° < 03 < 180° for case (b). 
These ranges of joint rotation maximize the workspace 
volume and eliminate voids within the workspace. (It 
is possible to find many other combinations of joint 
limits that will satisfy this objective.) Fig. 11A shows 
the reachable workspace with these limits, with q = 0 
and m = n. If 0lw = 180 degrees, this set of joint limits 
produces a spherical workspace of radius m that has 
no voids. Any reduction in the operating ranges of 
joint rotation will decrease the workspace volume 
and/or introduce voids in the workspace. 
For a more general case, let m =£ n and q be nonzero, 
but \m — n\ = q. (This is the necessary condition to 
ensure the absence of voids and the overlapping of the 
workspace.) Here the joint limits for 02 can be further 
reduced from the — 180 to 90 degrees range without 
producing any voids in the workspace. In figure 1 IB, 
the workspace has been obtained for this case,  
assuming that there are no limits on the outboard joints. It is 
very easy to identify the dexterous workspace. In line 
with Section 5, all points within the shaded area belong 
to the dexterous workspace. In figure 11A the  
boundaries of the dexterous and reachable workspaces are 
identical. 
In Section 2, it was proved that if joints 4 and 6 are 
capable of 360 degrees of rotation and joint 5 can 
rotate through at least 180 degrees, the hand can rotate 
completely about any axis through the reference point 
(q = 0). Though - 180 < 06 ^ 180 degrees can be 
found in practical designs in the robot industry, it is 
not always mechanically feasible to achieve 360 degree 
rotation of joint 4. 
If, 
and 
O°<0,< 180' 
O°<05< 180°, 
then complete rotation about i is possible given a  
general axis / through R (see Fig. 2) such that the angle 
formed with axis 6 is less than the angle formed with 
axis 4. (Refer to the spherical indicatrix for the wrist, 
shown earlier in Fig. 2.) If the angle is greater than 90 
degrees, it can be replaced by its supplement in  
accordance with principles of spherical trigonometry. 
This is easily seen by using analogies with the planar 
4 — R and the spherical Grashof criterion (Freuden- 
stein 1964-65). In general, however, it is difficult to 
draw any conclusions about dexterity if outboard joint 
rotation is limited. 
7. Geometric Singularities 
The optimization process resulting in the structures 
shown in Fig. 7 involved consideration of geometric 
singularities. Care was taken not to make the structure 
a singular one. Yet there may be configurations in 
Vijaykumar, Waldron, and Tsai 107 
Fig. 12. Singular  
configurations: case (a). 
which the manipulator becomes singular, although, in 
general, the structure is not singular (Waldron, Wang, 
and Bolin 1984). This is a problem for control  
algorithms operating in world coordinates as the  
determinant of the Jacobian goes to zero. Some robots do 
have safety measures implemented in the software. 
However, it is possible to almost completely eliminate 
singular positions by limiting ranges of joint rotation, 
following the optimization of the structure. 
The two examples from Fig. 7 have been considered 
here. The three conditions for singularity in Case (a) 
are (Waldron, Wang, and Bolin 1984): 
1. C03 = 0. 
2. S05 = 0. 
3. mC02 + nS(02 + 03) = 0. 
Geometrically, these conditions can be interpreted 
very easily as follows (Fig. 12): 
1. The elbow is either fully extended or doubled 
back, and axes 2, 3, and 4 are coplanar. 
2. Axes 4 and 6 are coaxial. 
3. The point of intersection of axes 4, 5, and 6 
lies on axis 1. 
Conditions 1 and 2 can be avoided by reducing 
joint ranges of axes 3 and 5 from 
90° < tf3 < 270° to (90° + S3) < 03 < 270° - S3 
(i) 
and 
o° < e5 < 180° to s5 < e5 < (180° - s5i 
when ^3 and S5 are very small angles (see Section 6). 
This insures that conditions 1 and 2 are never satisfied. 
Condition 3 leads to a configuration where R, the 
point of concurrence of axes 4, 5, and 6, lies on axis 1. 
In practice, however, industrial robots can never 
achieve this configuration by reaching below axis 2 
because the dimension (radius) of the base is  
substantial. However, it is possible for the point of  
concurrence of axes 4, 5, and 6 to lie on axis 1 above axis 2. 
This singular configuration cannot be eliminated by 
limiting joint rotations alone, and software traps are 
essential to prevent the manipulator from  
encountering this special configuration. 
Similarly, in Case (b) the singularity equation can 
(2) 
(3) 
be broken down into three conditions: 
1. S03 = O. 
2. S05 = O. 
3. mC02 + nC(62 + 03) = 0. 
These conditions can be interpreted geometrically in 
the same way as in Case (a) except that condition 1 
requires axes 2, 3, and 4 to be parallel in addition to 
being coplanar. 
108 Geometric Optimization 
Fig. 13. Singular  
configurations: case (b). 
(i) 
(2) 
(3) 
Imposing restrictions on joints 3 and 5, 
c53<03< 180° -S3 
concurrence of axes 4, 5, and 6 lies on axis 1. Once 
more, the singular positions corresponding to  
condition 3 cannot be excluded. 
Thus, it is possible to eliminate almost all  
singularities by modifying the ranges of joint rotation by a 
very small amount from the ranges specified in 
Section 6 without changing the workspace significantly. 
An inspection of condition 2 in both cases reveals: 
In Case (a), the manipulator cannot extend its wrist 
or bend it back along axis 4, as this would  
necessitate 0S = 0 (or 180) degrees. This poses a very 
stringent restriction on the hand orientation  
during operation. 
In Case (b), axis 4 and axis 6 cannot be permitted to 
assume a coaxial configuration, but this prevents 
the hand from assuming orientations that may be 
important (axis 6 cannot be directed  
perpendicular to the R — Z plane). 
Asada and Cro Granito (1985) suggested that  
alignment of the hand between these extremes may be 
optimal, depending on the application. 
If the reference point is on axis 6 (i.e., at = 0), Case 
(a) restricts the reach of the manipulator and prevents 
the wrist from assuming a radially outward  
orientation. For example, an operation involving tightening 
of bolts in an assembly line is one case where it is 
convenient to align axis 6 along the bolt axis and use 
the actuator on axis 6. Here, if the line of approach is 
along the radial direction (radial with respect to the 
R — Z axis coordinates on the manipulator). Case (b) 
is naturally more attractive. Thus, it would seem that 
Case (b) is a better choice and it is not surprising that 
many industrial robots are built with this structure. 
Ultimately, of course, the choice depends on the type 
of operation and work station for which the robot is 
being designed. 
and 
c5<<0<< 180° -(5s 
This precludes the possibility of the manipulator  
assuming a configuration satisfying conditions 1 or 2 
(see Fig. 13). As in Case (a), condition 3 requires R to 
lie on axis 1, which can be encountered only if the 
manipulator reaches above axis 2 and the point of 
8. Sliding Joints 
Sliding joints are useless in the orientation structure as 
they do not allow rotation about any axis. Clearly, the 
use of sliding joints should be limited to the regional 
structure, where they can simplify the control  
algorithms with respect to the inversion of the Jacobian, 
and real time computations are reduced. Furthermore, 
Vijaykumar. Waldon. and Tsai 109 
Fig. 14. A. Cylindrical work- joints 1 and 2 are orthogon- 
space geometry obtained ally intersecting rotary 
when joint 2 is a sliding joints. C. Rectangular work- 
coaxial with rotary joint 1. space geometry obtained 
B. Spherical workspace when joints 1, 2, and 3 are 
geometry obtained when orthogonal sliding workspace 
joint 3 is a sliding joint and joints. 
as the inboard joints do not participate in the  
orientation, we have some decoupling of the rotation and the 
translation equations. (As the outboard joints affect 
positioning in the general case, the decoupling is only 
partial.) However, use of rotating joints can achieve 
workspaces with smaller structural volumes as  
compared to those with sliding joints, and this is one of the 
principal reasons why revolute joints have been  
popular with robot manufacturers, despite relatively  
complex control requirements. Figure 14 shows some  
typical structures with prismatic joints and the associated 
workspaces. 
9. Concluding Remarks 
We have tried to demonstrate that geometric  
optimization of manipulator structures requires only simple 
arguments based on kinematic geometry or, in a few 
instances, statics. Although our discussion was limited 
almost entirely to serial structures with rotary joints, 
the same general principles apply to optimization of 
structures with other types of joints or with parallel 
chain configurations. 
Although optimization of the regional structure has 
been presented before, a rigorous derivation of the 
optimal orientation structure and of the relationship 
of the dexterous workspace to hand length has not 
been previously attempted. 
We have also tried to show that, for these simple 
geometries, geometrically singular positions can be 
largely excluded with minimal performance cost by the 
appropriate choice of joint motion limits. 
References 
Asada, H., and Cro Granito, J. A. 1985 (Mar. 25-28, St. 
Louis). Kinematic and static characterization of wrist 
joints and their optimal design. Proc. 1985 IEEE Int. 
Conf. on Robotics and Automation, pp. 244-250. 
Freudenstein, F. 1964-65. Note on the type determination 
of spherical four bar linkages. Invited Contribution of the 
60th Birthday Anniversary on the Theory of Mechanisms 
for I. I. Artobolevski. 
Gupta, K. C, and Roth, B. 1982. Design considerations for 
manipulator workspace. ASME J. Mechanical Design 
104(4):704-712. 
Hunt, K. H. 1978. Kinematic geometry of mechanisms. 
Oxford: Clarendon Press. 
Kumar, A., and Waldron, K. J. 1980. The dexterous work- 
110 Geometric Optimization 
space. Design Engineering Tech. Conf. ASME paper No. 
80-DET-108. 
Kumar, A., and Waldron, K. J. 1981. The workspaces of a 
mechanical manipulator. ASME J. Mechanical Design 
103(3):665-672. 
Lee, T. W., and Yang, D. C. H. 1983. On the evaluation of 
manipulator workspace. ASME J. Mechanisms,  
Transmissions and Automation in Design 105( 1):70—77. 
Roth, B. 1975. Performance evaluation of manipulators 
from a kinematic viewpoint. NBS Special Publication:^ - 
61. 
Shimano, B. E., and Roth, B. 1976 (Warsaw, Poland). 
Ranges of motion of manipulators. Proc. CISM-IFToMM 
Symp. Theory Pract. Robots Manipulators, pp. 18-27. 
Sugimoto, K., and Duffy, J. 1981a. Determination of  
extreme distances of a robot hand part 1: a general theory. 
ASME J. Mechanical Design 103(3):631-636. 
Sugimoto, K., and Duffy, J. 19816. Determination of  
extreme distances of a robot hand part 2: robot arms special 
geometry. ASME J. Mechanical Design 103(4):776-783. 
Sugimoto, K., and Duffy, J. Special configuration of spatial 
mechanisms and robot arms. To appear in Mechanism 
and Mack. Theory. 
Tsai, Y. C, and Soni, A. H. 1981. Accessible region and 
synthesis of robot arms. ASME J. Mechanical Design 
103(4):803-811. 
Vijaykumar, R., 1985. Robot manipulators—workspace 
and geometric dexterity. Master's Thesis, The Ohio State 
University, Columbus, Ohio. 
Waldron, K. J., Wang, S. L., and Bolin, S. J. 1984. A study 
of the Jacobian matrix of serial manipulators. Design 
Engineering Tech. Conf. ASME paper no. 84-DET-109. 
Yang, D. C. H., and Lee, T. W. 1982. Optimization of  
manipulator workspace, ed. W. J. Bock. Robotic research and 
application. ASME Book no. H00236. 
Yang, D. C. H., and Lee, T. W. 1983. On the workspace of 
mechanical manipulators. ASME J. Mechanisms,  
Transmissions and Automation in Design 105( 1):62 —70. 
Yang, D. C. H., and Lee, T. W. 1984 (July/August).  
Heuristic optimization in the design of manipulator workspace. 
IEEE Trans, on Systems, Man and Cyber. SMC 14(4). 
Vijaykumar, Waldon, and Tsai 111 
Chih-Chung Daniel Lin 
Ferdinand Freudenstein 
Abstract 
The workspace of a three-axis, turning-pair connected robot 
arm has been optimized using algebraic criteria for extreme 
axial and radial reach and the elimination of voids  
(Freudenstein and Primrose 1984). Based on these criteria, an  
efficient, systematic search procedure has been developed for 
maximizing the workspace and the workspace-to-void ratio 
of the R3 robot arm. 
1. Introduction 
The investigation of workspace has been of continuing 
interest in robotic design. As Tsai and Soni (1981, 
1984) have shown, the analysis and synthesis of robotic 
workspace is complicated, even for two-link and three- 
link robots. Fundamental considerations of robotic 
workspace from a kinematic point of view have been 
given by Roth (1976). The elimination of voids has 
been considered by Gupta and Roth (1982), Lee and 
Yang (1983), and Yang and Lee (1983), while  
numerical algorithms for the evaluation of robotic workspace 
can be found in Yang and Lee (1983, Cwiakala and 
Lee (1984), and Tsai and Soni (1984). An algebraic 
approach to workspace and void analysis and synthesis 
has been given by Freudenstein and Primrose (1984) 
for a three-link robot arm. The criteria developed in 
the latter investigation have been used for the  
optimization of workspace, which is the topic of this paper. 
112 Optimization of the Workspace 
Optimization of the 
Workspace of a 
Three-Link Turning- 
Pair Connected Robot 
Arm 
2. The Characteristics of the Workspace of a 
Three-Link, Turning-Pair Connected 
Robot Arm 
2.1. Radial Reach 
A three-link robot-arm configuration is shown  
schematically in Fig. 1, in which at, st(i = 1, 2, 3) and a,, 
a 2 denote the link dimensions and angular offsets 
between joint axes. Parametric equations for the radial 
reach, r, as given in Freudenstein and Primrose (1984) 
are as follows: 
X^) = ai±Ja'-^l°S<i, + ai+S} " (1A) 
V - (y(0) + s2sina,]2-(z-s2cosa1)2 v ' 
Y{((>) = esc a, («3 sin a2 sin <$> — .v3 cos a2 + z cos a, — v2), (1B) 
r2 = X2+Y\ (1C) 
and 
0° ^0^360°. 
2.2. Axial Reach 
The extreme value of the axial reach, z, is determined 
by the vanishing of the maximum value of the square- 
root term in Eq. (1A): that is, 
a32 — 2a2a3 cos (f> + a* + s]~ [Y((f)) + s2 sin a,]2 
— (z — s2cosa:i)2 = 0. (2) 
Substituting for X(<p) and Y{(jf) from Eq. (1) into Eq. 
(2), we have 
a32 — 2a2a3 cos (f> + a\ + s] 
— [esc a, (a3 sin a2 sin (f) — s3 cos a2 + z cos a, — s2) + s2 sin a,]2 
— (z - s2 cos a,)2 = 0. (3) 
Fig. 1. Schematic diagram 
of an R3 robot showing linear 
dimensions (a,, a2, a3, s,, s2, 
s3) and angular offsets (a,, 
a2). 
Fig. 2. Cross-section (skew 
torus) in transverse (x-y) 
plane of trajectory of point F 
of Fig. 1 relative to link 1. 
Distances di(i = 1, 2, 3, 4) 
represent minimum and 
maximum distances from 
point A to the two  
cross-sectional areas. 
'(O.O.Z) 
*• z 
y Workspace 
Workspace 
\ Area 
\ 
^ Typ«" I Void \ 
\ Area 
\ 
Type-2 Void 
Area. 
Table 1. Effect of Step Size for Parameters z and 0 on Numerical Accuracy of Workspace Computations* 
Increment V/l3 W/l3 1 - V/W 
4> (deg.) Increment z (Normalized Void) (Normalized Workspace) (Workspace-to-Void Ratio) CPU Time Ratio 
20 
10 
30 
50 
60 
10 
30 
50 
10 
30 
50 
10 
30 
50 
10 
30 
50 
0.137666 
0.125899 
0.123927 
0.123439 
0.137680 
0.125872 
0.123860 
0.137651 
0.125835 
0.123816 
0.137656 
0.126296 
0.124257 
0.138787 
0.124405 
0.118695 
0.558800 
0.596509 
0.602866 
0.604420 
0.558905 
0.596621 
0.603041 
0.558982 
0.596710 
0.603132 
0.558590 
0.595882 
0.602298 
0.555692 
0.592425 
0.590731 
0.753640 
0.788940 
0.794438 
0.795773 
0.753662 
0.789025 
0.794607 
0.253746 
0.789118 
0.794711 
0.753566 
0.788053 
0.793696 
0.750245 
0.784942 
0.799071 
0.77 
1.59 
2.34 
2.73 
1.07 
2.38 
3.66 
2.61 
6.58 
10.65 
0.47 
0.94 
1.33 
0.41 
0.59 
0.80 
* Table 1 is based on the following robot dimensions: a, = 1, a2 = 2.1, a3 = 1.3, s2 = 3.2, j3 = 2.6, a, = 60°, a2 — 90°. 
Lin and Freudenstein 
113 
Fig. 3. Axial cross-section, Fig. 4. Axial cross-section. Fig. 5. Axial cross-section, Fig. 6. Axial cross-section, 
as defined in Fig. 2, atz = 0 as defined in Fig. 2, atz = 0 as defined in Fig. 2, atz= 0 as defined in Fig. 2, atz = 0 
for robot with dimensions for robot with dimensions for robot with dimensions for robot with dimensions 
a, = 2, a2 = 1, a3 = 4, a, = 2, a2 = 1, a3 = 4, a, = 2, a2 = 1, a3 = 4, a, = 2, a2 = 1, a3 = 4, 
s2 = s3 = 0 and s2 = s3 = 3 and s2 = s3 = 0, a, = 90°, s2 = s3 = 0, ax = 0.01°, 
a, = a2 = 90°. a,=a2 = 90°. a2=0.01°. a2=90°. 
a1=2;aVl,a3 = 4 'Y 
s2 = s3 = o 
a,= 90°, a, = 0.01° 
/ Z = 0 
/ 
/ 
/ 
i 
i 
_ 
.'ft 
\ "4 1' -2 'x 0 
\ 
\ 
\ 
\ 
\ 
\ 
\ 
\ 
\ 
s 
\ 
\ 
v 
-2 
~- _ 
\ *? 
¦>. 
- _ ___ 
N 
Tyfe-2 V«d 
. Area 
V 
^ 
\ 
\ 
\ 
\ 
\ 
\ 
\ 
\J 2 ; 4 
WorksfoteV 
" 
/ 
/ 
Type-1 VoidV 
Area „ ^\ 
^ ' Workspace 
- — Area. 
x 
/ 
/ 
/ 
' 
/ 
s 
\ 
\ 
\ 
\ 
\ 
\ 
\ 
- V, 
r™6 8 
/ 
/ 
/ 
i 
/ 
/ 
/ 
0l = 2 
S2=S 
Z = 0 
-i 
a2= l,Qi 
3=3 
2= 90° 
V / -\ 
(( 
s-* 
A > 
'- / v Oi 
f7 
i 
\ / ~6 
Y 
s 
\v' l 
Type-2\fc\ 
Ateo \ 
Workspace 
Avea 
_3__- 
> * 
X^ 
\ ( 
y 
\ 
\ 
3 \ « 
1 ) 
. 1/ 
\ 
\ 
\ 
\ 
\ 
i 
) rx 
i 
/ 
Oi = 2ja2 = l,a3 = 4 
s2 = s3 = o 
a^O.010, a2= 90° 
Z = 0 
-t 
..* 
V *"-S 
..Dl 
>. • o 
-2 
-4 
Y 
Workspace Area = 
Void Area - 0 
Sj 
<: 
v '• i 
D4.. 
3 • I 
) ' X 
of the axial reach, z, becomes 
Letting 
a((f>) = (t73 sin a2 sin <f> — s3 cos a2 — 52) esc a, 
4- 52 sin a,, 
&((/>) = a] — 2a2a3 cos <f> + a\ + s\, 
c,(</>) = 1 4- cot2 a,, 
c2((/>) = 2[a(cf>) cot a, — s2 cos a,], 
c3((/>) = a*((/>) 4- 5^ cos a, — b((f)), 
(4) 
where 
and 
_ -cM) ± Aci(<t>)]2 ~ 4c1(0)c3(0) 
2c,(0) 
cI(0)-4c,(0)c3(0)^O 
(5) 
and substituting Eq. (4) into Eq. (3), the extreme value 
0° ^0*£ 360' 
114 Optimization of the Workspace 
Fig. 7. Workspace and void 
variation for robot with 
dimensions a, = 1, a2 = 2.1, 
a3 = 1.3, s2 = 3.2, s3 = 2.6, 
a, = 60°, a, = 89.9°. 
Fig. 8. Normalized  
workspace vs. dimensional ratios 
(a,/l0) and(a3/SL2)for robots 
with dimensions s2 = s3 = 0 
and a, = a2 = ±90°. 
Q 
UJ 
M 
< 
o 
V 1.0 
I 0.8 
1.0.6 
^ 0.4 
o 
> 
0.2 
0 
I - a1 + a2+a3 + 
S2= 3.2, S3 = 2.6 
a-, =1.0, a2 = 2.1 
s2+s3 
. cu = 1.3 
a-, = 60°, a2 = 89.9° 
i 
i 
i 
s 
UJ 
a 
< 
a. 
CO 
*: 
tr 
o 
5? 
UJ 
oi.o 
a. 
£0.8 
a: 
| 0.6 
9"0.4 
o 
1*0.2 
H 
-5 -4 -3 -2 *-l 
< 1 
-1.533- 
3 4 *5 
4.737-1 
AXIAL REACH Z 
2.3. Detection and Elimination of Voids 
Fig. 2 represents a cross-section in the x-y plane (as 
denned in Fig. 1) of the volume generated by the R3 
robot. In Fig. 2, the extreme distances from point A 
(on the z-axis) to the nearer curve are denoted by Dx, 
D2, while D3, DA denote the extreme distances from 
the further curve. It follows from Fig. 2 that a Type-1 
void will arise if D2 < D3, while there will be no void 
if D2 > Z)3. As shown in Eq. (2), this condition is 
equivalent to the following algebraic criterion: the 
transition between the absence and presence of a 
Type-1 void is governed in general by the vanishing of 
the transition function, 
lO 
UJ 
o 
< 
0_ 
CO 
OT 
o 
Q 
UJ 
M 
_J 
< 
OT 
o 
V °2 = 
X - a-|+ a2+ a3 + S2+ S3 
s2=s3 = o 
<*! = a2 = +90° or -90' 
0.0 
0.2 
0.4 0.6 0.8 
LINK RATIO Q^/Jt 
Fx(z) = A[XP0a2 - 2axafi(a2 + p2) - XfiY] 
+ XB{XA-B) (6) 
where 
A = a3 sin a2 esc a,, 
\i = esc ax [z cos ax— s2 — s3 cos a2], 
Po = a2~ 
a\~ 
+ z2-s22- 
s2 — 2s2s3 cos a2, 
ot = s2ax la3 sin a2, 
j3 = a2a3ax, 
A = P0+iu2 + a2 + j32, 
B = 2axay. + V + kx2. 
(7) 
Any change in sign of the transition function, Fx, 
signifies a transition from a nonvoid to a void  
condition or vice versa. Special cases in which several of the 
parameters given in Eq. (7) vanish or become infinite 
may require a separate derivation. 
A Type-2 void is associated with the dimension Dx 
(Fig. 2). When the robot arm rotates about the z-axis, 
the curve f(x, y) also rotates about the z-axis and the 
circular region, center A, radius Dx, represents part of 
a Type-2 void. According to Eq. (2), a Type-2 void (or 
axial open hole) occurs when the transition function 
F2, as given by 
F2(z) = d2x-4a22aj + 4a22d22 esc2 a2 (8A) 
Lin and Freudenstein 115 
Fig. 9. Workspace/void ratio 
for robots with dimensions 
s2 = s3 = 0 and 
a, = a2 = ± 90°, as a  
function of the dimensional 
ratios (a,/l) and(a3/a2). 
Fig. 10. Normalized  
workspace vs. length ratios (a,/l) 
and (ai/a2)for robots with 
dimensions s2 = s3 = 1 and 
ctx = ct2 = ±90°. 
is positive, where 
al- 
 
a\ + z1- 
2zs2 cos a{ + si 
5 3 
and 
d2 = — z cos ax + s2 + £3 cos a2 ¦ 
(8B) 
(8C) 
3. Investigation of Robotic Workspace 
to 
O 
< 
0_ 
CO 
rr 
o 
Q 
LJ 
M 
< 
rr 
o 
/t = a-| +a2+a3 + S2+S3 
S2=S3 = 1 
CL) = a2 = +90° or -90* 
0.0 
0.4 0.6 0.8 
LINK RATIO q^/1 
1.0 
3.1. General 
Fig. 1 by an appropriate increment of axial length, Az, 
and integrating numerically over the axial reach. In 
carrying out this computation, the working area in the 
x-y plane is determined by the area swept out by the 
extreme radial reach, D4, of the cross-section,  
excluding the area of any Type-1 and Type-2 voids that may 
be present. 
3.2. The Search Algorithm 
The algorithm represents a systematic, numerically 
efficient search through the defined set of seven  
dimensional parameters that characterize the relevant 
robot dimensions. For each set of dimensions, the 
workspace and voidspace is determined by numerical 
integration, the density of the spacing in the axial (z) 
and radial ((f)) directions being sufficient to obtain the 
desired computational accuracy. 
An investigation of the various step sizes (in the 
parameters z and 0) used in the search is given in 
Table 1.* This shows that the error in workspace or 
The robotic workspace can be found by multiplying 
the cross-sectional workspace area in the x-y plane of 
* A flowchart for the search algorithm is shown in Fig. A in the 
Appendix. 
116 Optimization of the Workspace 
Fig. 11. Workspace/void 
ratio for robots with  
dimensions s2 = s3 = 1 and 
at = a2 = ±90°, as a  
function of the dimensional 
ratios (a,/l) and(aj/a2)- 
Fig. 12. Normalized  
workspace vs. length ratios (a, /l) 
and (a3/a2) for robots with 
dimensions s2 = s3 = 10 and 
ctx = a2 = ±90°. 
voidspace due to finite step size is always less than .4 
percent for the step size used in the calculations 
(A0 = 5° and Az corresponds to 50 increments). 
3.3. Results and Discussion 
The search involved 512 robot configurations based 
on the following parameters: 
a, = 0.01 or 1 
02 = O.O1 or 1 
<z3 = 0.01 or 1 
s2 = 0 or 1 
53 = 0 or 1 
a, = 0.01°, ±90° or 180c 
a2 = 0.01°,±90° or 180c 
lO 
Ld 
O 
< 
Ol 
CO 
a: 
o 
£ 
a 
u 
N 
< 
<r 
o 
2 - 
0.0 
0.2 
0.4 0.6 0.8 
LINK RATIO a,/t 
Figures 3-6 illustrate the variety of workspace 
cross-sections that can be obtained with different  
dimensions, ranging from favorable (Fig. 3), to fair (Fig. 
4) to unacceptable (Figs. 5-6). 
Figure 7 illustrates the variation of workspace with 
axial reach, z, for a particular robot configuration. 
This shows significant variation in the voidspace as 
well as in the workspace and workspace/void ratio  
(defined as 1 — void volume/workspace volume), the 
latter varying from approximately 0.53 to 1, depending 
on the axial reach z. 
The dimensions of ±90 degrees for the angular 
offsets a, and a2 were found to be the most  
advantageous, and these have been used in all of the 512 cases 
comprising the search. 
Figures 8-13 illustrate the nature of the workspace/ 
void ratio as a function of robot parameters. The  
effect of variation in the linear offsets s2 and s2 (s2 = 
s3 = 0, 1, or 10) can be observed in Figs. 9, 11, and 13. 
From these, it is evident that the lowest value 
(s2 = si = 0) is optimal. 
The overall optimum robot configuration  
(maximizing workspace and workspace-to-void ratio) is 
shown in Figs. 8 and 9 and corresponds to the follow- 
Lin and Freudenstein 117 
Fig. 13. Workspace/void 
ratio for robots with  
dimensions s2 = s3 = 10 and 
a, = ot2 = ± 90°, as a  
function of the dimensional 
ratios (a,/l) and (a3/a2). 
a ° 
0_ 
CO 
Q 
O 
< 
-2 
o 
> -4 
O 
2-5 
CO 
*: 
cr 
o 
5-6 
4, - a-j + a2+ 03 + S2 + S3 
S2=S3 = 10 
c^ = a2= +90° or-90° 
-7 
ing dimensions: 
a, =0.01,a2= 1.0,^3= 1.0, 
s2 = -*3 = 0, a, = a2 = ±90°. 
The normalized workspace = 4.1736//3, where 
/ = ax + a2 + a3 + s2 + s3 and the void-to-workspace 
ratio is unity. 
The dependence of the workspace/void ratio on the 
linkage proportions a3/a3 and ax/l is also shown in 
Fig. 9. When ai/a2 = 1, we obtain the optimum case, 
providing a unity workspace/void ratio over a  
substantial range of the ratio ajl. When the ratio a3/a2  
deviates from unity, the optimal proportions are found 
within a narrow range (close to 0.4) regardless of the 
magnitude ofa3/a2. The optimum workspace/void 
ratio remains near unity but decreases more rapidly 
with ajl than the optimum case in which ajl = 1. 
Figs. 10-13 illustrate the nature of the workspace 
when 5, = ^2 = 1 and 10. As can be seen from Figs. 11 
and 13, the variation in linkage proportions is more 
pronounced at the higher ^-values (Fig. 13), the  
optimum ax/l ratio increasing with increasing sx, s2 values, 
while the optimum a^/a2 ratio remains unity. 
4. Conclusion 
The proportions of three-link, turning-pair-connected 
robot arms, which maximize the useful workspace, 
have been determined over a wide range of linkage 
proportions. The algebraic approach, which has been 
used in the problem formulation, has proven to be an 
efficient and versatile tool in the synthesis of the  
optimum workspace. This suggests that the workspace 
optimization for robots with more than three links 
based on the numerical evaluation of an algebraic  
approach would constitute a suitable subject for further 
research. 
References 
Cwiakala, M, and Lee, T. W. 1984. Generation and  
evaluation of a manipulator workspace based on optimum path 
search. Trans. AS ME, J. Mechanisms, Transmissions and 
Automation in Design 106:1 -11. 
Freudenstein, F., and Primrose, E. J. F. 1984. On the  
analysis and synthesis of the workspace of a three-link, turning- 
pair connected robot arm. Trans. ASME, J. Mechanisms, 
Transmission and Automation in Design 106:365-370. 
Gupta, K. C, and Roth, B. 1982. Design considerations for 
manipulator workspace. Trans. ASME, J. Mechanical 
Design 104:704-711. 
Lee, T. W., and Yang, D. C. H. 1983. On the evaluation of 
manipulator workspace. Trans. ASME, J. Mechanisms, 
Transmissions and Automation in Design 105:70-77. 
Roth, B. 1976 (Oct.). Performance evaluation of  
manipulators from a kinematic point of view. t/.S. Department of 
Commerce and National Bureau of Standards, NBS  
Special Publication 459. 
Tsai, Y. C, and Soni, A. H. 1981. Accessible region and 
synthesis of robot arms. Trans. ASME, J. Mechanical  
Design 103:803-811. 
Tsai, Y. C, and Soni, A. H. 1984. The effect of link  
parameter on the working space of a general 3R robot arm. J. 
Mechanisms and Machine Theory 19 (1):9-16. 
Yang, D. C. H., and Lee, T. W. 1983. On the workspace of 
mechanical manipulators. Trans. ASME, J. Mechanisms, 
Transmissions and Automation in Design 105:62-69. 
118 Optimization of the Workspace 
Appendix 
Fig. A. Flow chart for  
determination of workspace, 
voids, and workspace/void 
ratio for R3 robot. 
(start) 
INPUT: LINK DIMENSIONS 
AND ANGULAR OFFSETS: 
(at, s„ i= 1,2, 3;a,,a2) 
STEP SIZES: A<f>, Az 
EXTREME VALUE 
OF AXIAL REACH, 
z, FROM EQ. (5) 
AXIAL REACH z = zK 
RADIAL REACH (X, Y, r) 
FROMEQ. (1) 
NO 
EXTREME VALUES OF 
Z),,Z)2,Z)3,Z)4,AS 
SHOWN IN FIG. 2 
WORKSPACE, VOID, AND 
WORKSPACE/VOID RATIOS 
(LISTING AND CUMULATIVE) 
YES 
WORKSPACE AREA 
= VOID AREA 
= 0 
NO 
TYPE-1 VOID 
AREA = 0 
NO 
TYPE-2 VOID 
AREA = 0 I 
= z + Az\(- 
NO 
YES 
PRINT RESULT 
Lin and Frcudenstein 119 
K c. Gupta On the Nature of 
Robot Workspace 
Abstract 
This paper demonstrates that workspace analysis is not 
merely a tool of volumetric analysis. In order to emphasize 
its broad implications in the configuration synthesis of robot 
manipulators, we use the term workspace theory. After  
reviewing some recent research on robot workspaces, it is shown 
that workspace theory leads to an anthropological observation 
in biomanipulation, qualitative transformations of holes and 
voids (central or toroidal), the geometric inversion method for 
the prediction of the number of solution sets, the existence of 
solution transition boundaries within the workspace  
(dexterous or total), and the influence of joint variable limits on 
the workspace and the multiplicity of solution sets. 
1. Introduction 
This paper presents some recent developments on 
robot workspaces. A clear understanding of the nature 
of robot workspaces leads to useful insights into the 
configuration synthesis of robots. The workspace 
H',(P) with respect to /th axis is defined as the totality 
of points that can be reached by the gripper point or 
tool tip P. The shape of the workspace is a complex 
solid of revolution when the first joint is revolute, and 
a hollow/solid prismatic shape when the first joint is 
prismatic. Workspace can be determined from: 
1. the description of the manipulator in terms of 
either the parameters a, (link length), ott (link 
twist), 0t (joint angle), or v, (joint offset) (Den- 
avit and Hartenberg 1955) or joint axes  
locations Q,o and directions u^ in a zero reference 
position (Gupta 1981): and 
2. joint variable ranges. 
This paper was first presented at the Israel Conference on  
Mechanical Engineering, Haifa, Israel, in June 1984. Reprinted by  
permission of the Israel Journal of Technology, Weizman Science Press of 
Israel. 
The financial support of the U.S. Army Research Office under the 
contract number 20125 1-G/DAAG29-83-K0144 is gratefully 
acknowledged. 
Several methods for the determination of workspaces 
have been developed in Gupta and Roth (1981), 
Kumar and Waldron (1981), Sugimoto and Duffy 
(1981), Tsai and Soni (1981), Lin and Duffy (1982), 
Hansen (1983), Hanson, Gupta, and Kazerounian 
(1983), and Yang and Lee (1983). 
2. Quantitative Global Evaluation 
After a manipulator has been normalized, for example 
with respect to its maximum reach, it can be evaluated 
or optimized in terms of workspace volume. A  
comparative study of various manipulators based upon a 
volumetric index is given in Yang and Lee (1982). 
The total workspace can be divided into primary (or 
dexterous) and secondary workspaces. In the primary 
(or dexterous) workspace, all tool orientations around 
the tool tip point Pare possible. The questions of  
existence and determination of primary workspace are 
investigated in Gupta and Roth (1981) and Kumar 
and Waldron (1981). A common robot configuration 
with six degrees of freedom consists of a three-degrees- 
of-freedom positioning of a wrist point //, followed by 
a three-roll wrist (or equivalent configuration with 
three revolutes cointersecting at a wrist point). Primary 
workspace for such arrangements can be determined 
easily: first, the workspace WX(II) of the wrist point // 
is determined. Then a sphere of radius IIP is moved 
with its center on the boundary of the workspace 
W\{H). The inner and outer envelopes are the  
boundaries of primary and total workspaces, respectively. 
Primary workspaces of several manipulator  
arrangements are considered in Gupta and Roth (1981). 
A useful indicator of workspace quality is its  
primary (or dexterous) fraction. This fraction should be 
as large as possible. For manipulators with a terminal 
three-roll wrist, the primary workspace decreases 
monotonically, and the total workspace increases 
monotonically with an increase in hand size h = HP 
(Gupta and Roth 1981). Hand size is taken to be the 
distance between the cointersection wrist point and 
tool tip point. For zero hand size (i.e., HP = 0), the 
120 Nature of Robot Workspace 
Fig. 1. Kinematic wire  
diagram of human arm (upper) 
and workspace radii vs. 
hand size with joint J7 
frozen (lower). 
primary workspace becomes equal to the total  
workspace, and the fraction becomes unity. A zero hand 
size is impossible to achieve, however, due to hardware 
considerations. Therefore the hand size HP should be 
as small as possible. Examples of a three-roll wrist 
with three cointersecting and sequentially orthogonal 
revolutes with joint mounted motors are found in 
Stanford Arm, Unimation Puma, and IBM robots. An 
example of a geared three-roll wrist that represents an 
interesting modification of mechanical differential and 
uses remote joint actuators is found in Bendix robots 
(Freudenstein, Longman, and Chen 1984; Gupta 1985). 
For manipulators without a terminal three-roll wrist 
(with the last three axes cointersecting at a point), 
hand size can be defined as the distance between the 
tool tip point and the last or next to last axis that does 
not pass through the tool tip. Existence of a primary 
(or dexterous) workspace in such cases is not insured. 
Also, in some cases the volume of the primary  
workspace has an optimum value for a finite hand size 
(Gupta and Roth 1981). An interesting application of 
this case to biomanipulation now follows. 
2.1. Biomanipulation 
The study of manipulation in the biological domain 
falls under the category of biomanipulation. Of special 
interest is the articulation of the human arm.  
Manipulators such as Cincinnati-Milacron T3 and the space 
shuttle manipulator are patterned after human arm  
articulation. A kinematic wire diagram of the human 
arm (without a five-fingered hand) is shown in Fig. 1. 
The joints are labeled 71, . . . ,77 (all revolutes). 
The links are labeled LI, ... , L8, with the base as 
the first link. Symbolically, this manipulator  
configuration can be represented as R _L R _L Rl R± RL Rl 
R: here R represents revolute, P represents prismatic 
(none present), II or _L means that adjacent axes are 
parallel or perpendicular, and the curved bar on a pair 
or group of joints means cointersection at a single 
point. A more precise mathematical description can 
be written, but it is not necessary for this illustration. 
In Fig. 1, the shoulder is modeled as three  
cointersecting revolutes with shoulder yaw 71, pitch 72, and 
roll 73. The elbow is revolute 74. The wrist is modeled 
as three cointersecting revolutes with wrist roll 75, 
L4 
^V^rV> 
CASE : 
WRIST YAW (J7) 
J7 
F ROZEN 
TOTAL 
WORKSPACE 
a 2a 
EFFECTIVE HAND SIZE h 
pitch 76, and yaw 77. All of the seven joints have  
partial mobility ranges. The degree of freedom with the 
smallest mobility range is the wrist yaw of  
approximately 45 degrees. The shoulder roll is about 90  
degrees. The ranges of the remaining joints are  
approximately 180 degrees (shoulder yaw and pitch, elbow, 
wrist roll and pitch). The hand size h is defined as the 
distance between the wrist pitch axis and the finger 
tips (or the tool tip if a tool is gripped by the fingers). 
If we now ignore the rather limited wrist yaw (77) 
degree of freedom, we are left with a six-degrees-of- 
freedom manipulator without three cointersecting 
terminal joints. Its workspace with full mobility joints 
7,, 76 is spherical. A plot of its total and dexterous 
workspace radii with respect to the hand size is shown 
in Fig. 1. Therefore the point of optimum dexterity 
occurs when the following condition on three distances 
is satisfied: D (shoulder, elbow) = D (elbow, wrist = D 
(wrist, tool tip) = a. This observation also remains 
Gupta 121 
Fig. 2. XY and XZ sections 
of the approach length ray 
graphs for a point P in the 
primary workspace. Z axis is 
the vertical base column axis. 
valid approximately when the seventh degree of  
freedom of a rather limited yaw 77 is added. This  
observation is very interesting because it suggests that the 
conditions of optimum dexterity are nearly met when 
the fingers are outstretched or the hand is holding a 
small tool, such as a mechanic's screwdriver, an artist's 
brush, etc. Of course, all tools have specific functions, 
but whether their use optimizes dexterity or  
mechanical skill is an important but otherwise overlooked 
observation derived from the workspace theory. This 
may be another hidden motivation for the rapid  
development of tools over the course of civilization and the 
instinctive behavior of primates when provided with 
small objects. 
3. Quantitative Local Evaluation 
The capability of the robot is limited in the secondary 
workspace. However, a local analysis of several points 
in the secondary workspace may be done and stored 
for future use. Local analyses are done in terms of 
approach angles and approach lengths. 
In the secondary workspace, only certain tool  
orientations are possible around the tool tip point. The 
possible angles of a tool axis are called approach 
angles, and their limiting values are the approach 
angle limits. Collectively, permissible orientations of a 
tool axis define a reachable solid angle about the tool 
tip and a service coefficient 0 (Roth 1976) can be  
defined as follows: 0 = -r- (reachable solid angle). The 
approach angle is a useful concept in intricate  
assembly and nut-tightening operations where tool  
orientation capability in a localized zone is important. 
Linear axial travel of the tool away from a tool tip 
point along various directions defines approach lengths 
and their limits. Approach length is a useful concept 
in operations such as drilling and insertion. A  
convenient way to present approach angle and approach 
length data is in terms of ray graphs in two planes 
(Hansen 1983). The ray graphs for a point P in the 
primary (or dexterous) workspace are shown in Fig. 2. 
This point can be approached from all directions. The 
tool can be moved axially from a point on the solid 
boundary to point P. This particular set of ray graphs 
shows that approaches to point P from the right are 
XY SECTION 
XZ SECTION 
rather restricted. The ray graphs for a point in the 
secondary workspace are shown in Fig. 3. In this case, 
the point cannot be approached at all from the right. 
The boundary of the ray graph now contains the point 
P as a cusp. This cusp provides the approach angle 
limits at point P. 
122 Nature of Robot Workspace 
Fig. 3. AT and XZ sections 
of the approach length ray 
graphs for a point P in the 
secondary workspace. 
XZ SECTION 
4. Qualitative Evaluation 
4.1. Holes and Voids 
It has been shown that under special geometrical  
conditions, holes and voids may be present in the  
workspace (Gupta and Roth 1981; Yang and Lee, 1983). 
Holes occur around the first axis and have an irregular 
shape in the axial cross-section. A simple example is 
the hole in a donut. Voids are internal empty spaces. 
Two types of voids are possible: 
1. Central voids occur around the first axis and 
are like the core of an apple. 
2. Toroidal voids or noncentral voids occur within 
the active workspace and are like the hollow 
part of a hollow ring. 
The generative process for determining a workspace 
follows the sequence: W6(P) = point, W5(P) = circle, 
WA{P) = torus, W3(P) = complex solid of  
revolution, . . . , WX{P) = complex solid of revolution. The 
geometry of a torus is well understood. When a torus 
is revolved around an axis, a complex solid of  
revolution with holes and central and toroidal voids is  
generally obtained. Let us discuss the transformations of 
holes and voids when a complex solid of revolution 
Wk+i(P) is revolved around the axis k to obtain  
another complex solid of revolution W^P). 
A hole changes into another hole if the axis k passes 
through the hole of workspace Wk+l(P) without  
intersecting it. A hole is eliminated if the angle between the 
axes k and k+1 is small and the axis k does not pass 
through the hole. The hole becomes a central void if 
the angle between the axes k and k + 1 is large and the 
axis k cuts the workspace Wk+x(P), passing nearly 
centrally through the hole. The hole becomes a  
toroidal void if the angle between the axes k and k + 1 is 
large and the axis k does not pass through the hole. 
Finally, the hole becomes both a central void and a 
toroidal void if the angle between the axes k and k + 1 
is large and the axis k cuts the workspace Wk+l(P), 
passing off centered through the hole. 
A central void changes into another central void if 
the axis k passes through it; otherwise, it is eliminated. 
A toroidal void becomes another toroidal void if the 
axes k and k + 1 are nearly the same (i.e., small angle 
and distance). If the axis k passes through the toroidal 
void, then the toroidal void becomes a central void. If 
the axis k is outside of the workspace Wk+x{P) then 
the toroidal void is eliminated. This also occurs when 
the angle between k and k + 1 is large but the axis k 
does not lie outside of the workspace Wk+x(P). These 
qualitative results are summarized in Table 1. 
4.2. Number of Solutions 
A six-degrees-of-freedom robot can have up to 32 
possible solution sets of joint variable values to reach 
Gupta 123 
Table 1. Transformations of Holes and Voids 
In Wk+x(P) 
Distance (k, k + 1) 
Additional requirement 
Angle {k, k + 1) relative Wk+{(P) In Wk(P) 
hole 
hole 
hole 
hole 
hole 
central void 
central void 
toroidal void 
toroidal void 
toroidal void 
toroidal void 
small 
large 
large 
large 
small 
small 
large 
k through hole, 
no intersections 
k does not pass 
through the hole 
k intersects, passes 
almost centrally 
through the hole 
k does not pass 
through the hole 
k intersects, passes 
off-centered through 
the hole 
k passes through the 
central void 
k does not pass 
through the central 
void 
k passes through 
toroidal void 
k is outside 
k is not outside 
hole 
solid 
central void 
toroidal void 
central & 
toroidal void 
central void 
solid 
toroidal void 
-central void 
solid 
solid 
the same end-effector position (Roth 1976; Duffy and 
Crane 1980). However, some of these solutions may 
not be physically attainable due to joint variable range 
limits, mechanical interference among the links,  
collisions with obstacles in the environment, etc.  
Therefore, from the point of view of task-related flexibility, 
the manipulator configuration should have a large 
number of solution sets. The disadvantage is that the 
complexity or difficulty of closed-form solutions  
increases as the number of possible solution sets  
increases. The increased amount of computation makes 
the control of the manipulator more difficult. Some 
specific examples of the multiplicity of solution sets are 
the IBM robot with two solutions, the Stanford Arm 
with four solutions, and the Unimation Puma and 
Cincinnati-Milacron T3 with eight solutions. 
A common arrangement involves a three-degrees-of- 
freedom positioning of the wrist point H, and a three- 
roll wrist with revolutes cointersecting at the wrist (or 
equivalent wrist configurations). In such an  
arrangement, there are up to four possible ways to position the 
wrist point H, and up to two possible ways to orient 
the tool tip point P with respect to the wrist point H. 
Thus there are up to eight possible solution sets for 
such an arrangement. For the three-degrees-of-freedom 
positioning of the wrist point //, there are eight  
combinations of revolutes and prismatics: PPP, PPR, PRP, 
RPP, PRR, RPR, RRP, RRR; there are 12 Denavit 
and Hartenberg parameters that define the  
corresponding geometry. Analytical details for these  
arrangements can be found in Pieper and Roth (1969) 
and Spanos and Kohli (1985) and in the known  
solutions for configurations such as IBM, Unimation Uni- 
mates, Stanford Arm, Unimation Puma, Cincinnati- 
Milacron-Electric, and Bendix (Pieper and Roth 1969; 
Duffy 1980; Gupta 1981; Paul 1981; Litvin and Par- 
entiCastelli 1984). 
We now present a method for deducing the number 
of solution sets for three-degrees-of-freedom  
positioning from the workspace theory. We will first consider 
124 Nature of Robot Workspace 
Fig. 4. A two-jointed robot 
(upper) and its kinematic  
inversion (lower). 
Fig. 5. Three-jointed  
positioning of the wrist point H. 
P1 € Wj(P3) 
W^PDH W2(P3) 
the two-revolute jointed chain in Fig. 4. The  
workspace W2(P) is a circle and WX(P) is a torus. Depending 
upon the link dimensions, the torus can take many 
different shapes (Fichter and Hunt 1975). We need to 
know in how many ways a point on the torus can be 
reached. The geometric argument is based upon a 
kinematic inversion with respect to link 2. This is done 
by temporarily fixing link 2 and freeing link 1.  
Interpreting point P on link 1 as Px and on link 3 as P3, we 
can define the solution as the intersection of  
workspaces W2(Pt) and WX(PX), both of which are circles. 
For the original manipulator, the corresponding  
question is: As the workspace W2(P3), which is a circle, 
revolves around the axis 1, how many times does it 
pass through point PI The answer could be zero (Px is 
not in the workspace), one (circle W2(P3) is generally 
oriented), or two (axes 1 and 2 are parallel or  
intersecting). These are the possible number of solution sets 
for the RR chain. 
If the two-link chain consists of RP joints, then the 
workspace W2(Py) is a line. As the workspace W2(P3) 
goes around axis 1, it may pass through point Px the 
following number of times: zero (Px is not in the  
workspace), one (line W2(P3) is generally oriented), or two 
(axes 1 and 2 are perpendicular). These are the possible 
number of solution sets for the RP chain. 
If the two-link chain consists of PR joints, then the 
workspace W2(PJ) is a circle. As it is translated along 
axis 1, it may pass through the point the following 
number of times: zero (Px is not in the workspace), one 
(circle W2(Pt) is generally oriented), or two (axes 1 and 
2 are perpendicular). These are the possible number of 
solution sets for the PR chain. 
The situation becomes slightly more complex when 
a three-jointed chain is considered (Fig. 5). Let the 
joints be numbered 1 (base), 2, and 3 and point H on 
terminal link 4 be HA and on the base link be //,. The 
method is applied in two steps. 
The first step involves joints 2 and 3 only, and the 
above discussion dealing with two-jointed chains is 
directly applicable with axes numbers suitably  
interpreted. The number of times the circle W'3(//4) can 
pass through H2 is determined. Thus there can be zero, 
one, or two possible ways in this step. 
The second step involves all three joints. The  
workspace W2(HA) is a torus in its general or special form. 
As the workspace W2(HA) revolves around axis 1, it 
may pass through point //, the following number of 
times: zero (point //, is not in the workspace); two 
(general torus, special torus such as sphere or plane); 
or four (general torus). 
Gupta 125 
Fig. 6. A 3R manipulator 
(upper), its workspace at 
joints J2 (middle) and Jl 
(lower). Zones of two and 
four solution sets are  
indicated in the workspace 
W,(H4) at joint Jl. 
The number of solution sets for the three-jointed 
chain is obtained by multiplying the possible numbers 
of ways in the first and second steps. It may appear 
that there could be up to eight possible solution sets for 
the three-jointed chain, but this is incorrect. If a  
kinematic inversion with respect to link 2 is considered, 
i.e. link 2 is temporarily fixed and link 1 is free, then 
the solutions are given by the intersection of torus 
W2(H4) and circle WX(HX). Although the torus is a 
fourth order surface and the circle is a second order 
curve and one may expect up to eight possible  
intersections, there are at most four real solutions due to 
the circularity of the circle and torus. Thus the three- 
jointed chain for the positioning of the wrist point H 
has up to four possible solution sets, not eight. 
For example, consider the R _L R ± P construction 
for spherical positioning. The workspace Wy(H4) is a 
line perpendicular to axis 2. As this line revolves 
around axis 2, it passes through a point H2 twice. 
However, only one of these solutions is usable; the 
other solution would be impractical because it would 
involve sliding point H4 through the prismatic joint 
and moving it to the other side of the second revolute. 
Next, the workspace W2(H4), which is a plane  
containing the first revolute axis, is revolved around the first 
axis and it will pass through point //, twice. Thus, 
only two (not four) solution sets are usable in the 
spherical RRP construction. Examples of spherical 
construction are Unimation Unimates and Bendix. 
The above analysis is applicable with minor  
modifications to the RRP construction of the Stanford Arm. 
As another example, consider the articulated R _L 
R II R construction of Unimation Puma. The  
workspace W\(H4) is a circle that lies in a plane  
perpendicular to axis 2. When this circle is revolved around the 
axis, it passes through point H2 twice. The workspace 
W 2(//4) is a circular plate whose plane is parallel to 
axis 1. When this plate is revolved around axis 1, it 
passes through point Hx twice. Therefore, there are 
four (2 X 2) solution sets. 
Another important observation is that the  
workspace WX(H4) can be divided into zones with different 
numbers of possible solution sets. Let us consider the 
situation where the workspace W3(H4) passes through 
the point H2 only once. Then, as the torus W2(H4) is 
moved with respect to the joint axis 71 (revolved if 71 
is revolute, translated if 71 is prismatic), it may pass 
L2 
J_ L3 J3 
|J O L4 'H 
W2(H4) 
4 SOLUTION SETS 
2 SOLUTION SETS 
through the point 77, zero or two or four distinct times. 
The actual number of solutions (product of 1 with 0 
or 2 or 4) will depend upon the shape of the torus and 
the relative locations of point //, and torus W2(H4). 
The workspace WX(H4) therefore will contain  
transition boundaries where some of the otherwise distinct 
solutions coalesce into fewer solutions. A simple  
illustration with the R II R 1 R configuration is shown in 
Fig. 6. The zones where four and two distinct solutions 
exist, and the boundaries where three or one distinct 
solutions exist are shown in Fig. 6. 
A similar argument when used for the R _L R \\ R 
configuration of Puma indicates that four distinct  
solution sets exist throughout the interior of the  
workspace Wt(H4), and transition cases occur at the  
boundaries of the workspace WX(H4). 
These transition boundaries represent singular  
configurations of three-jointed positioning. When a three- 
126 Nature of Robot Workspace 
roll wrist with the last three cointersecting revolutes is 
added, then the primary (or dexterous) workspace of 
the six-degrees-of-freedom robot can be determined. It 
is clear that portions of the above-mentioned  
transition boundaries may lie within the dexterous workspace. 
In a more general case, where this decoupling of 
position and orientation does not occur, it is also  
possible for manipulator singularities to exist within the 
dexterous workspace. 
For other approaches to manipulator singularities, 
Hansen (1983), Litvin and Parenti Castelli (1984), and 
Spanos and Kohli (1985) should be consulted. 
4.3. Joint Variable Ranges 
The full ranges of 360-degree rotation at revolute joints 
and arbitrary travel at prismatic joints are not possible 
due to space and hardware limitations and mechanical 
interference among the links. When the joints have 
limited travel, both the magnitudes and mid-point 
placement of joint variable ranges affect the workspace 
significantly. Figures 7 and 8 show two workspaces of 
Cincinnati-Milacron T3 configuration (Table 2), 
where the variable ranges are the same but the  
midpoint placements of the ranges are different (Cases I 
and II). One may therefore do a volumetric  
optimization of the workspace with respect to the limited  
variable ranges and mid-point placements of the ranges. 
Alternately, the joint angle ranges and their  
midpoint placement may often be chosen to eliminate or 
reduce their influence upon the workspace. That is, 
the manipulator with full angle ranges and the one 
with limited angle ranges may have identical or nearly 
similar workspaces under certain conditions. 
That this can be done at all is surprising, and the 
key is a judicious exploitation of the multiplicity of the 
solution sets. Let us discuss the examples shown in 
Fig. 9. In the first case, if joint 2 has full mobility but 
joint 3 has 180-degree mobility as shown, then the 
workspace WX(H) remains unchanged. The difference 
however is that while there are four (2 X 2) solution 
sets for the positioning of point H in the interior of 
the workspace when all joints have full mobility, there 
are only two (1X2) solution sets when joint 3 has 
180-degree mobility as shown. If joint 3 has partial 
mobility greater than 180 degrees, then the workspace 
Fig. 7. Workspace of  
Cincinnati-Milacron T3  
manipulator with data in Table 2, 
Case I. 
contains zones where 2 and 4 solution sets exist. 
In the second case, if joint 2 has full mobility, then 
the joints 4 and 6 can have 180-degree mobility as 
shown without affecting the workspace WX(P).  
Likewise, if joint 1 has full mobility, then joints 3 and 5 can 
Gupta 127 
Fig. 8. Workspace of  
Cincinnati-Milacr on T3  
manipulator with data in Table 2, 
Case II. 
have 180-degree mobility as shown without affecting 
the workspace WX(P). 
In the third case, if joint 2 has full mobility, then 
joints 3 and 4 can have 180-degree mobility as shown 
without affecting the workspace WX(P). And if joint 1 
has full mobility, then joint 5 can have 180-degree 
128 Nature of Robot Workspace 
Fig. 9. Influence of joint marked joints have full 360 
angle ranges on manipulator degree ranges, while the 
workspace. Workspaces in marked joints have full 360 
above three examples are degree ranges or 180 degree 
unchanged when the un- ranges as indicated. 
£& H 
,J3 ,J5 
[ J3 J4 
J1 I 
Table 2. Parameters for Cincinnati-Milacron T3 
0t midpoint 
a, 
0 
40" 
40" 
8" 
0 
0 
a 
90° 
0 
0 
-90° 
90° 
0 
s, 
0 
0 
0 
0 
0 
0 
A0, 
240° 
90° 
120° 
240° 
240° 
360° 
mobility as shown without affecting the workspace 
WX{P). 
In general, if the workspace Wk+x(P) is symmetric 
with respect to a plane through the axis of full mobility 
joint k, then some joints with indices higher than A: 
can be restricted without influencing the workspaces 
Wk{P). 
5. Conclusions 
Recent advances in the configuration synthesis of 
robots are presented. It is also shown how the work- 
space theory can be used to further our understanding 
of biomanipulation, existence of holes and voids,  
multiple solution sets, and joint variable range effects. 
6. Acknowledgments 
Permission of the Israel Journal of Technology, Weiz- 
mann Science Press of Israel to republish this paper 
(final revision December 27, 1985) is gratefully  
acknowledged. This paper was first presented at the 18th 
Israel Conference on Mechanical Engineering, Haifa, 
June 27-28, 1984. 
References 
Denavit, J., and Hartenberg, R. S. 1955. A kinematic  
notation for lower pair mechanisms based on matrices. ASME 
J. Applied Mechanics 77:215-221. 
Duffy, J. 1980. Analysis of mechanisms and robot  
manipulators. New York: Wiley-Interscience. 
Duffy, J., and Crane, C 1980. A displacement analysis of 
the general spatial 7 link 7R mechanism. Mechanism and 
Machine Theory 15:153 -169. 
Fichter, E. F., and Hunt, K. H. 1975. The fecund torus—its 
bitangent-circles and derived linkages. Mechanism and 
Machine Theory 10:167- 176. 
Freudenstein, F., Longman, R. W., and Chen, C. K. 1984. 
Kinematic analysis of robotic bevel gear trains. ASME J. 
of Mechanisms, Transmissions, and Automation in Design 
106:371-375. 
Gupta, K. C. 1981 (Dec. 7-9, Kansas City, Mo.). A note on 
position analysis of manipulators. Proc. 7th Applied  
Mechanisms Conf, pp. 2.1-2.3. Also see: 1984. Mechanism 
and Machine Theory 19:5-8. 
Gupta, K. C. 1985. Kinematic analysis of robotic bevel gear 
trains—discussion. ASME J. of Mechanisms,  
Transmissions, and Automation in Design 107:142- 143. 
Gupta, K. C, and Roth, B. 1981. Design considerations for 
manipulator workspace. ASME Paper 81-DET79. Also 
see: 1982. ASME J. of Mechanical Design 104:704-711. 
Hansen, J. A. 1983. Generation and evaluation of the  
workspace of a manipulator. Master's thesis, University of 
Illinois at Chicago. 
Hansen, J. A., Gupta, K. C, and Kazerounian, S. M. K. 
1983. Generation and evaluation of the workspace of a 
manipulator. Int. J. Robotics Res. l-.ll-'iX. 
Kumar, A., and Waldron, K. J. 1981. The workspace of a 
mechanical manipulator. ASME J. Mechanical Design 
103:665-672. 
Lin, P. N., and Duffy, J. 1982 (Aug. 15- 19, San Diego). 
The mapping and structure of the workspace of robot  
manipulators with revolute and prismatic pairs. Proc. ASME 
2nd Int. Computer Eng. Conf, pp. 165-172. 
Litvin, F. L., and Parenti Castelli, V. 1984 (Atlanta). Robot's 
manipulator: simulation and identification of  
configurations, execution of prescribed trajectories. Proc. IEEE Int. 
Conf. Robotics, pp. 34-44. 
Paul, R. P. 1981. Robot manipulators. Cambridge: MIT Press. 
Pieper, D. L., and Roth, B. 1969 (Warsaw). The kinematics 
of manipulators under computer control. Proc. 2nd 
IFToMM Int. Congress on Theory of Machines and  
Mechanisms 2:159- 168. 
Roth, B. 1976. Performance evaluation of manipulators 
from a kinematic viewpoint. Performance Evaluation of 
Programmable Robots and Manipulators. NBS #459. U.S. 
Govt. Printing Office, pp. 39-61. 
Spanos, J., and Kohli, D. 1985. Workspace analysis of  
mechanical manipulators using polynomial discriminants. 
ASME J. Mechanisms, Transmissions, and Automation in 
Design 107:209-222. 
Sugimoto, K., and Duffy, J. 1981. Determination of extreme 
distances of a robot hand — Part 1. ASME J. Mechanical 
Design 103:631-636. 
Tsai, Y. C, and Soni, A. H. 1981 (Dec. 7-9, Kansas City, 
Mo.). The effect of link parameters on the working space 
of general 3R robot arms. Proc. 7th Applied Mechanisms 
Conf, pp. 3.1 -3.6. 
Tsai, Y. C, and Soni, A. H. 1983. An algorithm for the 
workspace of a general N-R robot. ASME J. Mechanisms, 
Transmissions, and Automation in Design 105:52-57. 
Yang, D. C. H., and Lee, T. W. 1982. Optimization of  
manipulator workspace. Robotics Res. and Advanced  
Applications. ASME Winter Annual Meeting, pp. 27-33. 
Yang, D. C. H., and Lee, T. W. 1983. On the workspace of 
mechanical manipulators. ASME J. Mechanisms,  
Transmissions, and Automation in Design 105:70-77. 
Gupta 129 
A. Kumar 
Mayank S. Patel 
Abstract 
This paper describes an algorithm to map the workspace of a 
generalized manipulator on computer graphics. A workspace 
that can be simulated, displayed, and manipulated in real 
time on computer graphics is a very useful and efficient tool 
for the analysis, design, and motion planning of a  
manipulator. The algorithm is developed for generalized manipulators 
with constrained revolule and prismatic joints. Workspace 
characteristics such as size, shape, and presence of holes and 
voids are investigated. We have tested the algorithm and 
have concluded that it is computationally feasible and  
effective in mapping the manipulator's workspace on interactive 
computer graphics. 
1. Introduction 
Great progress has been made in the kinematic  
analysis of mechanical manipulators in the last decade. 
Roth (1975) suggested a number of criteria to evaluate 
a manipulator's performance, one of which is the 
workspace of the manipulator, the volume within 
which a reference point on a manipulator hand can 
reach. This criterion can be used for the selection of 
geometric parameters as well as for the evaluation and 
comparison of manipulator geometries. 
From a kinematic point of view, the investigation of 
workspace characteristics is of special interest, but it is 
an inherently complex problem because of the large 
The work was done at the Department of Mechanical and Aerospace 
Engineering. University of Delaware, Newark, Delaware 19716 
130 Mapping the Manipulator Workspace 
Mapping the 
Manipulator 
Workspace Using 
Interactive Computer 
Graphics 
number of degrees of freedom involved. Several  
investigations have appeared in the literature in the last five 
years using different approaches to solve the problem: 
Kumar and Waldron 1980, 1981; Derby 1981; Sugi- 
moto and Duffy 1981a, 19816; Gupta and Roth 1982; 
Yang and Lee 1982a, 19826; Hansen, Gupta, and 
Kazerounian 1983; Selfridge 1983; Vijaykumar, Tsai, 
and Waldron 1985; Young and Lee 1982. This paper is 
concerned with the development of an algorithm for 
mapping the workspace of a generalized manipulator 
using interactive computer graphics. A workspace that 
can be simulated, displayed, and manipulated in real 
time on computer graphics is a very useful and  
efficient tool for the analysis, design, and motion planning 
of mechanical manipulators. 
2. Notation 
A manipulator with n degrees of freedom has 3« design 
parameters and n joint variables. It has (n + 1) links 
and n one-degree-of-freedom joints and is shown  
schematically in Fig. 1. In this work, links and joints are 
numbered from the end effector to the base; the first 
link is the end effector and the (« + l)th link is the 
base of the manipulator. A design parameter S0  
specifies the length of the end effector. 
A notation similar to Denavit and Hartenberg 
(1955) is used in this work. It is shown in Fig. 2 and 
described below. The kth frame is fixed so that the Zk 
axis is along the kth joint axis, and the Xk axis is along 
the common normal between the (/c -I- 1 )th and Arth 
joint axes and is directed from the (k + 1 )th to the kth 
joint axis. Ak is the shortest distance between the Zk 
and Zk_x axes measured along the Xk_x axis and is 
always positive. ak is the angle between the Zk and 
Zfc_, axes, lying in the range — 180° < ak *s 180°, and 
Fig. 1. A schematic  
representation of a generalized  
manipulator. 
its sign is determined using the right-hand rule about 
the Xk_x axis. Sk is the distance measured along the Zk 
axis between the common normals of axes Zk and 
Zfc+i and that of axes Zk_x and Zk. 6k is the angle  
between Xk_{ and Xk axis, lying in the range — 180° < 
0k =* 180°, whose sign is also determined using the 
right-hand rule about the Zk axis. 
Using these notations, the transformation from one 
coordinate frame to another is represented using a 
4X4 matrix A*, where 
Afc- 
cos 6k — sin 6k cos ak sin 0k sin ak Ak cos 6k 
sin 6k cos 6k cos ak —cos 0k sin ak Ak sin 0k 
0 sin ak cos ak Sk 
0 0 0 1 
If the kth joint is revolute, 6k is the joint variable. If 
the foh joint is prismatic, Sk is the joint variable. If we 
Fig. 2. Relationship between 
two adjacent links. 
know the values of the design parameters and joint 
variables, which specify the transformation matrix A* 
between successive coordinate frames, the  
transformation from the frame attached to the end effector to the 
one attached to the base is expressed as 
M„- ABA„_,AW_2 . . . Ak . . . A2A,. 
Thus, the matrix M„ describes the position of the end 
effector relative to a frame fixed to the base of the 
manipulator. 
3. Analytical Representation of the 
Workspace 
Let Wk be the workspace of the manipulator at the A.1h 
joint. Thus, Wk is the set of all the points where a 
Kumar and Patel I3l 
Fig. 3. Representation of a 
constrained revolute joint. 
reference point on the end effector can reach, not  
considering the influence of the (A: + l)th to the «th joints. 
The steps described below are used to generate the 
workspace Wn of the manipulator: 
1. Coordinates of the reference point on the end 
effector are known in the zeroth reference 
frame. When they are transformed to the first 
frame and allowed to move in the permissible 
range with respect to joint axis 1, the point 
traces the workspace Wx. Wx is an arc or a  
circle for a revolute joint or a straight line in 
space for a prismatic joint. 
2. Workspace Wx is transformed to the second 
frame and is denoted by W\. Allowing W\ to 
move in the permissible range of joint 2  
generates workspace W2, which is a surface. 
3. Workspace W2 is transformed to the third 
frame to get W%. When W% is allowed to 
move about joint 3, it gives Wy, which is a 
volume. 
4. The procedure is repeated for successive joint 
axes to get Wn, the workspace of an H-degrees- 
of-freedom manipulator. 
Extra parameters need to be specified for  
constrained rotation or translation. For revolute joints, 
location angle fik specifies the relative position of two 
successive links. fik, as shown in Fig. 3, is an angle 
between Xk and Xk_x axes, when Xk_x is at the median 
position of the range angle yk of the joint variable 0k. 
If the kih joint is revolute, the initial angular  
position of the link is set at the location angle /?*+,. To 
transform Wk in the kth frame to the next frame 
(A: + l)th to get W%+x, the following transformation 
can be used: 
Xt+x = Xk cos &+, - Yk sin pk+x cos ak+x 
+ Zksinpk+X sinak+x + Ak+xcos pk+x, 
Y*+ i = *k sin Pk+1 + Yk cos fik+, cos ak+, 
- Zk cos pk+l sin ak+l + Ak+l sin &+,, 
Z*+i = Yk sin ak+l + Zk cos ak+1 + Sk+l. 
For a revolute joint, each transformed point is  
rotated about the (k + 1 )th axis to get the equation of an 
arc or circle. The points that belong to the workspace 
Wk+X are given by the following equations: 
**+,=*;?+, cos 0 - *TnSin 
y*+i=**+i sin0+ JTmCos 
Zk+\ = Z k+l, 
(2) 
where 
7k 
P-< 
7k- 
For a prismatic joint with constrained motion, SL 
and SH are the lower and the higher limits of offset 
parameter S as shown in Fig. 4. The transformation of 
points from Wk to W%+x is done at S = SL and is 
given by 
Xt+\ = Xk cos ek+i - Yk sin 6k+l cos ak+x 
+ Zk sin 6k+x sin ak+l + Ak+X cos 6k+x, 
Y*+i = Xk sin 6k+x + Yk cos 6k+x cos a^+1 
- Z*cos 6k+x sin ak+x + Ak+X sin 0k+l, 
Z*+\ = Yk sin ak+x + Zk cos ak+l + SLk+x. 
(3) 
132 Mapping the Manipulator Workspace 
Fig. 4. Representation of a 
prismatic joint. 
Since each of these points is translated along the 
(k + l)th joint axis to get workspace Wk+X, the points 
in W'k+x are given by 
y = y* 
Yk+l = Yt+x, (4) 
where 
0^S^SHk+x-SLk+x. 
Equations (l)-(4) give the general recursive formulae 
for generating the workspace of a manipulator. 
4. Algorithm to Generate the Workspace 
On a digital computer, the curve describing workspace 
Wx can be represented by qx points. These points trace 
out curves when rotated about axis 2 to get workspace 
W\. If each of these curves is represented by q2 points, 
the total number of points describing W2 is qx X q2. 
The procedure is continued by rotation or translation 
about the successive joint axes up to the nth axis to get 
the manipulator workspace. Thus, the total number of 
points describing the workspace Wn is qx X q2 X 
<?3 X . . . X qn. The total number of points describing 
the workspace is very large and difficult to store and 
handle on a digital computer and in interactive 
graphics. Therefore, we have developed an algorithm 
that reduces the number of points carried over to the 
next step for rotation and translation. 
Any volumetric shape is represented by its  
enveloping surfaces, so the points that do not lie on the  
enveloping surfaces are removed without loss of  
information. The enveloping surfaces can be represented 
graphically by a set of contours. To remove the points 
that do not lie on the enveloping surfaces and to find 
contours that describe the enveloping surfaces, the 
cross-sections of the workspace are taken. The cross- 
sections are digitized, and the boundaries of the  
digitized cross-sections are searched to remove all interior 
points, giving contours of the enveloping surfaces. 
The cross-sections are selected by the algorithm to 
take advantage of the symmetric characteristics of the 
workspace. A revolute joint with complete rotatability 
has a workspace that is a surface of revolution about 
the Z-axis; hence a single cross-section in a plane  
containing the Z-axis is sufficient to describe the entire 
workspace. Manipulators with constrained joint  
motion and small link lengths near the base do not have 
symmetric workspaces. The nonsymmetric end  
portions of these workspaces hold significant volume and 
thus require more cross-sections to represent the  
workspace without loss of information. 
4.1. Workspace Cross-sections for Revolute 
Joints 
For a revolute joint, the workspace is symmetric about 
the Z-axis. Therefore, a convenient cross-section is in 
the 6-Z plane as shown in Fig. 5. For a joint having 
360° rotation, one cross-section is adequate, but for 
joints with limited rotatability, more than one cross- 
section is needed. Cross-sections can be directly  
obtained from workspace Wk*+X using the following  
procedure. Let each point P^ transformed from Wk into 
Wk+X be represented in cylindrical coordinates by 
r*+i> V*+i> and Z£+,. Note, when W%+1 is rotated 
Kumar and Patel 133 
Fig. 5. Cross-section planes: 
revolute joint. 
Fig. 6. Cross-section planes: 
prismatic joint. 
about the axis (k + 1), all the points P*+, sweep an arc 
of angle yk+l and give the workspace Wk+l. The rth 
point at an angle y/*+l sweeps an arc from angle 
(V*+\ ~ y*+i/2) to (y/t+i + y*+i/2). The conditions for 
the z'th point to pass through the 6-Z plane at 6P when 
rotated about the (k + 1 )th axis are given below. 
If 
6-Z plane at 6 is given by 
(0,-Vf+i)<O, 
Afc+, — r^, cos 6p, 
Yk+i = r*+i sin 0p, 
7 = 7* 
^k+\ ^y 
then 
(0„-Vki)< 
and if 
y^ 
or 27f-(0_-^jf+l)< 
y*n 
(0,-vf+i)<o, 
The method is very efficient computationally, as 
there is no need to compute coordinates of all the 
points in Wk+l. Simply check whether a point will 
pass through the 6Z plane at 6p when rotated and also 
has a projection on the OZ plane. Thus the storage 
need does not increase at each step; in fact it virtually 
stays around (<?, X q2) points. The storage  
requirements are reduced further by storing only the  
boundary points of the cross-section. 
then 
2* + (op-rt+l)<Zf- or (vU-eP)<yjY 
The projection of all the points passing through the 
4.2. Workspace Cross-sections for Prismatic 
Joints 
For prismatic joints, convenient cross-sections are 
planes parallel to the XY plane as shown in Fig. 6. Let 
134 Mapping the Manipulator Workspace 
Fig. 7. Digitization of the 
cross-section. 
K+1 
each point Pf transformed from Wk to W*+l be  
represented by its coordinates X£+l, Y 
k+l 
'k+l 
When 
is translated along the (/c + l)th axis, each point 
Pf translates by a distance (SHk+l — SLk+l). The 
condition for the /th point to pass through the XY 
plane at Zp, when translated along the (k + l)th axis, is 
Zp> Zf+i and Zp> Zk+, + SHk+, - SL*+,. 
The projection of all the points passing through the 
XY plane at Z is given by 
^max> J'min* and ^ are the four limits, and  
digitization is restricted to the rectangle formed by these 
limits. The rectangle is divided into small rectangular 
grid elements of the size AX and AY. Each grid  
element is searched; if it is occupied, a 1 is stored in a 
matrix M0, where (i,j) represents the grid number. A 
grid element lies on the boundary if its corresponding 
matrix element has a different value than that of a 
neighboring matrix element. So the conditions are 
M(i, j) * M(/, j+l) or M(/, j) * M(i, j - 1), 
or 
M{iJ)*M(i+lJ) or M(i,j)*M(i-lJ). 
The center of each boundary element is considered 
as a boundary point (X, Y) and is given by 
X = Xtt 
Y= Y 
+ (/-0.5)AX, 
+ (j-0.5)AY. 
For prismatic joints, the cross-sections are in a plane 
parallel to the XY plane. For revolute joints, the cross- 
sections are rotated by — 6p about the Z-axis and — 90 
degrees about the X-axis to bring it into the XOY 
plane. After digitizing, an inverse transformation is 
performed to get back to the 6P plane. 
The boundaries at each step are used to generate the 
workspace of the next joint axis. The algorithm is very 
efficient to implement on interactive computer 
graphics. The software was developed on Evans & 
Sutherland Multi-Picture System and VAX-11/780. 
*k+\ ^fc+l' 
Y = Y* 
1k+l J k+l5 
Zk+i 
= 7* 4. 7 
4.3. Cross-section Boundary Generation 
To further reduce the number of points, the workspace 
cross-section obtained is digitized and its boundary 
determined. Figure 7 shows digitization of a cross- 
section taken in a plane parallel to the XOY plane. 
First, maximum and minimum limits of the cross- 
section in the Xand Y directions are searched. Xmin, 
5. Examples 
There are a number of manipulator configurations 
taken to verify the algorithm and the software  
developed. The three examples we present are representative 
of all types of industrial robots. 
5.1. Example 1 
Kumar and Waldron (1981) chose one manipulator 
configuration whose parameters are given in Table 1: 
Kumar and Patel 135 
Fig. 8. Cross-section  
boundary of workspace for  
example 1. 
20 
10 
0 
-A/ 
10 
2o 
Table 1. Parameters of Manipulators Chosen by 
Kumar and VValdron (1981) 
Axis Joint Type a 
a 
R 
R 
R 
R 
R 
R 
1 
2 
4 
8 
16 
32 
0° 
143° 
86° 
-24.5° 
123.5° 
26.7° 
0° 
0° 
0° 
0° 
0° 
0° 
y 
360° 
360° 
360° 
360° 
360° 
360° 
The offset of the end effector S0 is 2. The cross-section 
boundary of the workspace is shown in Fig. 8. 
5.2. Example 2 
The second example used is a PUMA, whose model is 
simplified by removing the first two joints. The size of 
the gripper is negligible and therefore has little effect 
on the workspace. The simplified model of the PUMA 
has the following parameters: 
136 Mapping the Manipulator Workspace 
Fig. 9. Cross-section of 
workspace for PUMA: a real 
case. 
Fig. 10. Boundary of the 
cross-section: a real case. 
15 
\ • *4 
. • • • \ 
•»••••*. • • • • •?*• t»« 
••••-.. -..-. • ~«\ 
• • • •. • •-••:•; 
,— . •. •.¥..— «* 
I • • • • jl • •• t 
- U ' i . i , A^. • •;.£ 
• • • *u •*«• > 
is-:*.-. • •. .:.-.-5 
• .,* 
• ". • • .•*¦ 
• • • ¦ • • 
- . mm *•' 
• • • - 
• • • • 
• • • • 
' • . . • 
15 
• • • • 
IS 
* 
Table 2. Parameters of Simplified Model of PUMA 
Robot 
Axis 
1 
2 
3 
Joint Type 
R 
R 
R 
a 
0 
18 
0 
a 
90° 
180° 
90° 
S 
4 
0 
0 
fi 
0° 
90° 
-90° 
V 
270° 
350° 
320° 
cross-section and a boundary that are very similar to 
those available in other sources. 
5.3. Example 3 
A four-degrees-of-freedom manipulator with prismatic 
joints is chosen as the third example. The parameters 
The offset parameter S0= 17. Figures 9 and 10 give a of the manipulator configuration are: 
Kumar and Patel 137 
Fig. 11. Cross-section of 
workspace for example 3. 
larity 3. 
Table 3. Parameters of a Four-degrees-of freedom 
Manipulator with a Prismatic Joint 
Axis 
1 
2 
3 
4 
Joint 
Type 
R 
R 
P 
R 
a 
5 
0 
4 
0 
a 
0° 
90° 
90° 
120° 
S 
4 
10 
5-20 
15 
fi 
0 
0 
— 
40 
7 
300° 
360° 
— 
200° 
0 
— 
60° 
— 
The result is shown in Fig. 11. From the cross-section, 
it can be seen that the workspace contains a hole but 
no void. 
6. Conclusions 
In this paper we introduced a computer-aided  
technique to analyze manipulator workspace. An  
algorithm was developed and tested using interactive  
computer graphics. It was found to be computationally 
possible and effective in mapping the manipulator 
workspace in real time. The algorithm was developed 
for generalized manipulators with constrained revolute 
and prismatic joints, thus covering all possible  
industrial kinematic configurations. The algorithm and the 
computer graphics program provided a very effective 
tool for the design, analysis, and motion planning of 
manipulators, and for the design of work cells. 
References 
Denavit, J., and Hartenberg, R. S. 1955. A kinematic  
notation of lower pair mechanisms based on matrices. J.  
Applied Mechanics. Trans. ASME 77:215-221. 
Derby, S. 1981. The maximum reach of revolute jointed 
manipulators. Mechanism and Machine Theory 16:255 — 
261. 
Gupta, K. C, and Roth, B. 1982. Design considerations for 
manipulators workspace. / of Mechanical Design 104:704- 
711. 
Hansen, J. A., Gupta, K. C, and Kazerounian, S. M. K. 
1983. Generation and evaluation of the workspace of a 
manipulator. Int. J. Robotics Res. 2(3):22-31. 
Kumar, A., and Waldron, K. J. 1980. The dextrous  
workspace. ASME Paper No. 80-DET-108. 
Kumar, A., and Waldron, K. J. 1981. The workspaces of a 
mechanical manipulator. J. of Mechanical Design 
103(3):665-672. 
Roth, B. 1975. Performance evaluation of manipulators 
from a kinematic viewpoint. National Bureau of Standards 
Workshop on Performance Evaluation of Manipulators. 
Selfridge, R. G. 1983. The reachable workarea of a  
manipulator. Mechanisms and Machine Theory 18(2): 131-137. 
Sugimoto, K., and Duffy, J. 1981a. Determination of  
extreme distances of a robot hand—part 1: a general theory. 
J. of Mechanical Design 103:631-636. 
Sugimoto, K., and Duffy, J. 19816. Determination of  
extreme distances of a robot hand — part 2: robot arms with 
special geometry. J. of Mechanical Design 103:776-783. 
Vijaykumar, R., Tsai, M. J., and Waldron, K. J. 1985 
(March). Geometric optimization of manipulator  
structures for working volume and dexterity. Proc. 1985 IEEE 
Int. Conf. on Robotics and Automation: 228-236. 
Yang, D. C. N., and Lee, T. W. 1982a (Sept.). On the  
workspace of mechanical manipulators. ASME. Design  
Engineering Technical Conf. 
Yang, D. C. N., and Lee, T. W. 19826. On the evaluation of 
manipulator workspace. ASME Paper No. 82-DET-126. 
Young, D. C, and Lee, T. W. 1982. Optimization of  
manipulator workspace. W. J. Book, Ed. ASME Robotic  
Research and Applications. Book No. 400236. 
138 Mapping the Manipulator Workspace 
Atul Bajpai 
Bernard Roth 
Abstract 
This paper examines the geometry of a group of closed-loop 
manipulators with structures based on a planar, revolute 
jointed, five-bar chain. Of primary interest is the influence of 
the link lengths on the reachable workspace of the  
manipulator. Unlike the commonly used open-loop manipulators, the 
entire workspace for a closed-loop manipulator will not be 
freely reachable, in general. The issues pertaining to the 
independent mobility of the driving links are discussed at 
length. A classification is made based on mobility criteria, 
and these mechanisms are further categorized into two types 
depending upon the influence of the link lengths on the  
manipulator's workspace. Based on this analysis, some general 
guidelines are laid down to assist the designer in making 
rational choices in selecting manipulator link lengths. 
1. Introduction 
One of the primary functions of a manipulator is to 
reach a set of desired points in space and to do so with 
its end in prescribed orientations. Thus, from the 
point of view of kinematics, a manipulator is  
essentially a positioning device. Although almost all of the 
early manipulators were constructed in the form of 
open kinematic chains, there is now some interest in 
manipulators with closed-loop portions in their  
structures. One of the principal advantages of a closed-loop 
structure of the type discussed in this paper is that it 
can facilitate the elimination of gear trains, chains, 
belts, lead screws, harmonic drives, or other drive 
transmissions. To avoid complicated transmission 
mechanisms, even open-loop manipulators can be 
driven directly at the joints, but this can result in  
undesirably heavy members to move large size motors. 
Financial support from the National Science Foundation and 
Systems Development Foundation is gratefully acknowledged. 
Workspace and 
Mobility of a Closed- 
Loop Manipulator 
We present and analyze here the basic kinematic 
geometry and workspace properties of the simplest 
closed-chain manipulator with revolute joints that can 
be used to position a point in space. Although a 
wealth of literature is available on open-loop multi- 
degrees-of-freedom mechanical manipulators,  
relatively little work has been done in the area of closed- 
loop robot manipulation. Asada and Ro (1984) applied 
the idea of direct drive to closed-loop mechanisms to 
overcome the problems faced in open-loop  
arrangements. Another mention of a closed-loop mechanism 
for a robot manipulator is found in Trevelyan, Kovesi, 
and Ong (1984), where an experimental  
sheep-shearing robot is described. In both of these works, the 
manipulators employ what is essentially a planar five- 
bar mechanism as far as the motion in a plane is  
concerned. While Asada and Ro use an additional rotary 
degree of freedom to generate a pencil of planes to 
span the three-dimensional workspace, Trevelyan,  
Kovesi, and Ong employ a prismatic pair to obtain  
transverse motion, thereby generating a series of parallel 
planes in space. While both works use essentially the 
same linkage studied in this paper, neither of them 
reports any systematic study of the workspace. In fact, 
our study of the effects of link lengths on the  
workspaces of the manipulator and the systematic  
classification based on mobility of driving links of such 
mechanisms is believed to be entirely new. The other 
works on the kinematics and workspace of closed-loop 
manipulator systems deal with the six-degrees-of-free- 
dom system known as the Stewart Platform (Stewart 
1965). This system has previously been used for flight 
simulators and is known to have a very restricted 
workspace. 
2. The Manipulator Under Consideration 
As shown in Fig. 1, link 1, link 4 and link 5 are the 
three driving links whose independent motions  
provide the three degrees of freedom for the manipulator 
to position point P. Point P is referred to as the wrist 
Bajpai and Roth 139 
Fig. 1. The manipulator 
studied. 
Fig. 2. Simplified version. 
Joint 4 
Link-2 
Joint 5 
Link-1 
Joints 7, 8, 0 
(of wrist) 
point, and the entire set of points that can be reached 
by P constitutes a volume called the workspace of the 
manipulator. Those portions of the workspace that 
correspond to positions of a driving link that can be 
attained regardless of the position (orientation) of the 
other driving link(s) will be referred to as the freely 
reachable workspace. 
For a fixed position of link 5, the wrist point's  
motion will be restricted to a plane determined by the 
With these modifications, our closed-loop manipulator 
is reduced to the simplified version shown in Fig. 2. In 
Fig. 2, if joint 1 is kept at a fixed position and only 
joints 2 and 3 are driven, the wrist point P will move 
on a plane instead of in space. A coordinate frame of 
reference is attached to link 5 at point A as shown in 
Fig. 2. For convenience, we have chosen the x- and 
j-axes to be aligned with the horizontal and vertical 
respectively. All angles are measured from the positive 
v-axis in counter-clockwise direction. The lengths of 
links 1 -4 and the extension line on link 2 are denoted 
by l\,h,h,U, and e respectively. The orientations of 
the links are denoted by 0,, 62, 03, and 04  
respectively. The location of the wrist point P(x, y) is* 
x = /, cos 0X + (/2 + e) cos 
;• = /, sin 6X + (/2 + e) si 
n I tan-1 ( 
sin 04 — /i sin 0, 
cos 64 — /, cos 0, 
l4 sin 64 — /, sin 0 
l4 cos 64 — /, cos 6 
h*-('^)y «¦> 
angular position of link 5. The entire workspace can 
be considered to be made up of an infinite set of such 
planes, each containing an identical section of the 
workspace. 
To simplify the initial discussion, the following two 
modifications will be made to the manipulator: 
Let the wrist point be along the line of joints on link 2. 
Let the joint axes at A and E be collinear, so that 
fixed pivots A and E are coincident. 
* In Eqs. (I), (2), (30), (Al), and (A4) the arctangent function is 
considered to be an unambiguous single-valued function in the  
interval 0 to 2n (or — n to n). In each of these cases, the function is of 
A 
the form a = tan ' —, where A = k sin a and B = k cos a (k being 
B 
a positive constant) and hence can always be evaluated by use of a 
two-argument arctangent function (often written in the form arc- 
tan 2{A, B)). Alternatively, these equations can be written in the 
form a = 2 tan' 
\k + B/ 
n <a< 7t, where k is J A2 + B2. 
140 Workspace and Mobility 
Fig. 3. Class /, type I  
mechanism. 
where 
r1 = V/2 + /2-2/1/4cos(0,-04)- (3) 
It may be pointed out here that it is not always  
possible to assemble the mechanism for any arbitrary 
choice of (0i, 04). We shall discuss those cases later in 
this paper. 
3. Classification of Mechanisms 
We can systematically study such manipulators by 
dividing them into two classes. Class I includes all 
those mechanisms for which the driving links can  
assume any orientation relative to each other. For such 
mechanisms, we have 
O^A0^2tt, (4) 
where 
A0 = |0,-04|. (5) 
Class II will include the rest of the mechanisms: those 
for which the range of A 0 is given by 
A6min^A0^A6max, (6) 
such that 
|A0wax-A0w/J*27r. (7) 
Based on the effects of link lengths on the workspace 
of the manipulator, each of the two classes are further 
categorized into two types. Type I includes all  
mechanisms whose workspace is independent of the lengths 
of links 3 and 4. Type II includes all mechanisms  
resulting in workspaces that are dependent on the lengths 
of all of the links. Thus we have the following  
categorization: 
1. Class I: complete independent rotatability of 
the driving links. 
• Type I: workspace is independent of/3 and /4. 
• Type II: workspace is dependent on /3 and /4. 
2. Class II: incomplete independent rotatability 
of the driving links. 
• Type I: workspace is independent of/3 and /4. 
• Type II: workspace is dependent on /3 and /4. 
A brief summary of the direct and inverse kinematic 
solutions for such mechanisms is given in the Appendix. 
4. Class I Mechanisms: Complete 
Rotatability of Driving Links 
4.1. Class I, Type I Mechanisms 
Since class I mechanisms have complete independent 
rotatability of the two driving links, complete annular 
regions are obtained as their freely reachable  
workspaces. (Figure 3 shows an example of class I, type I 
mechanisms.) Let the angle between links 1 and 2 be 
denoted by /?, as shown in Fig. 3. 
First, let link 1 be driven (its position being  
described by the variable 0,) and let link 4 be held fixed. 
Then the wrist point will be restricted to a single curve 
on the plane, and the location of P on that curve will 
be a function of 0, alone. In the most general case, the 
trajectory generated by P will be a sixth order curve, 
commonly known as a coupler curve of a four-bar 
mechanism. With link 4 fixed, class I, type I  
mechanisms correspond to four-bar linkages that satisfy the 
well-known Grashof criteria, with /, as the shortest link. 
Bajpai and Roth 141 
Fig. 4. Class I, type II  
mechanism. 
If, on the other hand, we fix link 1 at various  
positions and let link 4 be driven (its position being  
described by the variable 04), the loci of P will be circles. 
The annular region enclosed by the common  
externally tangent circle (Cetc) and the common internally 
tangent circle (Cilc) to such circular loci will constitute 
the workspace of the mechanism. It may be noted that 
Celc and Citc will also be tangent to the coupler curves 
referred to in the previous paragraph. 
From this it follows that in terms of polar  
coordinates, the locus P(r, 6) is bounded by 
0^6<2n 
where 
rmax = li + (12 + e) 
'/.-(/2 + e), 
.(/2+ ?)-/,, 
with 
*'-'*+*. 
if/,^(/2 + *); 
otherwise 
for maxima, 
for minima. 
(8) 
(9) 
(10) 
(10 
(12) 
These results all follow by inspection from Fig. 3, and 
they can also be easily derived analytically (Bajpai 
1984). 
It should be mentioned here that the same rmax and 
rmin will still determine the workspace (volume) in the 
3-dimensional (3-D) case when joint 1 is freed (see 
Fig. 2). The only difference will be that in the 3-D case, 
the workspace will be the volume of a spherical shell, 
whereas in the planar case ?t will be the area of a  
hollow disc. 
IF 6?, rotates with the speed of 0, and 64 rotates 
simultaneously with the speed of ndx (where n is any 
finite number, positive or negative), then the wrist 
point traces a curve known as a geared five-bar coupler 
curve. The degree as well as other geometric properties 
of such curves depend upon the gear ratio (Freuden- 
stein and Primrose 1963; Primrose and Freudenstein 
1963). These become circles when the gear ratio is 
unity and four-bar coupler curves when n = 0. It 
should be noted that when /5 =£ 0, n = 1 yields a four- 
bar coupler curve and not a circle. However,  
regardless of the value of n, the workspace will always be the 
same for manipulators having the same /,, /2, and e. 
4.2. Class I, Type II Mechanisms 
For type II mechanisms, the situation is slightly  
different. When link 4 is fixed, these mechanisms  
correspond to four-bar linkages for which Grashof's criteria 
are satisfied, with /4 as the shortest link. (Figure 4 
shows an example of class I, type II mechanisms.) 
Although the workspace continues to be a complete 
annular region, it is no longer independent of/3 and /4. 
In fact, for a fixed 0X, the wrist point generates only 
an arc of a circle. Both extremities of the arc  
correspond to the situation when links 3 and 4 lie along the 
same line; in one case, the two links are stretched 
open, and in the other case, they are in an overlapping 
folded position. These two situations correspond to 
the maximum and the minimum of the angle/?: 
'max/min 
= cos" 
I]+ 11 
(/3 
+ 
2/,/2 
—) 
(13) 
142 Workspace and Mobility 
Fig. 5. Class II, type I  
mechanism. 
The farthest points that can be reached by P will occur 
whenever p = j?^, and similarly the nearest points 
will occur at p — Pmin. The loci of the farthest and 
nearest points will be concentric circles centered at the 
origin with radii: 
W/m,* = >//? + di + ef - 2/,(/2 + e) cos pmax/min. (14) 
The above equations in conjunction with Eqs. (8), (9), 
and (13) describe the workspace of type II  
mechanisms. The effect of /3 and l4 is included in the cos p 
terms of Eq. (14). As expected, for )?maJf = n and 
pmin = 0, Eq. (14) reduces to Eqs. (10) and (11). 
5. Class II Mechanisms: Case of Incomplete 
Rotatability 
Class II mechanisms are characterized by incomplete 
rotatability of the two driving links relative to each 
other. For this class, the freely reachable workspace 
will only be a portion of the workspace described by 
Eqs. (8-11). We are concerned only with the relative 
rotatability of the two driving links: links 1 and 4. 
Here we wish to determine the values of A 6min and 
A0waxr in terms of link lengths so that the range of  
permissible relative orientations of the driving links is 
known and the corresponding freely reachable  
workspace can be established. The cos-1 term in Eqs. (1) 
and (2) will exist and P will be on a real plane only if 
\ll + r}-l\\ 
2/2r, 
1.0 
or 
(/2-/3)2 
r\ 
Hi + /3)2- 
(15) 
(16) 
As expected, r, = |/2 — /3| at one extreme position and 
r, = (/2 + /3) at the other. Substitution for r, from Eq. 
(3) into Eq. (16) yields the permissible range of A0 
purely in terms of the link lengths: 
The preceding equation follows directly from the  
manipulator geometry as well. Once the maximum 
(A0max) and minimum (A6min) separation between the 
driving links is known, the workspace of class II  
mechanisms can be determined based on their type. 
5.1. Class II, Type I Mechanisms 
First, let us consider class II, type I mechanisms— 
those whose workspace is independent of the lengths 
of links 3 and 4. With link 4 fixed, these mechanisms 
correspond to four-bar linkages satisfying Grashof's 
criteria, with l2 as the shortest link. (Figure 5 shows an 
example of such a mechanism along with its freely 
reachable workspace, which is screened.) The circle 
Cmax is the locus of P resulting from the one-degree-of- 
freedom motion obtained by driving only link 4 and 
keeping link 1 fixed such that initially A0 = A0majf. 
Similarly, Cmin is the locus of P when link 1 is fixed, so 
that initially A6 = A6min. Cmax and Cmin have equal 
radii; i.e., /2 + e. The area common to these two circles 
is the void region and is not freely accessible. Of 
course, by changing the initial positions of both links 
1 and 4 by the same amount, a new set of Cmax and 
cos 
2/,/4 
-j*s A0=scos-1 ( 
(Ij + ID-V: 
2/,/4 
+ /3)2> 
(17) 
Bajpai and Roth 143 
Fig. 6. Class II, type II 
mechanism. 
Fig. 7. Closed-loop  
manipulator. 
P(x, y) 
Cmin will be obtained. Let Citc and Crtc denote the 
circles that are internally and externally tangential to 
all of the circular loci of P. Then, the entire annular 
region between Citc and Cac will form the workspace of 
the mechanism. This is the same region as given by 
Eqs. (8 -11). As expected, the workspace is  
independent of the lengths of links 3 and 4. 
5.2. Class II, Type II Mechanisms 
For class II, type II mechanisms, links 3 and 4 play an 
important role. With link 4 held fixed, the resulting 
four bars may or may not satisfy Grashof's criteria. 
Four-bar linkages that satisfy Grashof's criteria are  
referred to as "Grashof linkages." For Grashof linkages 
with /3 as the shortest link, the determination of the 
workspace is quite similar to that discussed above. 
Instead of getting complete circles, CmaJf and Cmin, onl> 
arcs of those circles will be obtained when we carry 
out the step-by-step procedure previously detailed for 
type I mechanisms. In this way, the screened area 
shown in Fig. 6 will form the freely reachable  
workspace of class II, type II mechanisms. Let p denote the 
angle between links 1 and 2 as shown in Fig. 6. The 
maximum and minimum values of)? correspond  
respectively to the far and near ends of the arcs. The 
workspace is described by Eqs. (8) and (9) in  
conjunction with Eqs. (13) and (14). The effect of/3 and /4 is 
included in the cos fi terms of the expressions for the 
radii of Citc and Cetc. 
For non-Grashof linkages, the workspace is once 
again given by the same equations as above but with 
the overriding condition that if pmax (pmin) does not 
exist (see Eq. 13) then we have 
rmax = h+ Oi + e\ 
rmin = \ll-U2 + e)\. 
(18) 
(19) 
6. Comparison With Open-Loop 
Manipulators 
The closed-loop (CL) manipulator will now be  
compared with an open-loop (OL) manipulator. The  
comparisons are made in the plane sections of the 3-D 
workspace. The kinematic arrangements of the CL and 
the OL manipulators for motion in a plane are shown 
in Figs. 7 and 8 respectively. 
If link 1 of the CL manipulator and link V of the 
OL manipulator are fixed, then the loci of both P and 
P' are circles with (/, cos 6X, lx sin 0,) and (/{ cos 9\, 
144 Workspace and Mobility 
Fig. 8. Open-loop  
manipulator. 
n*,v) 
nates by 
X 
l\ sin 6\) as centers respectively. The radii are (/2 + e) 
and l2respectively. \U\ = lx,l2 = l2 + eand 0', = Qx, 
the path of P' and P are precisely the same. However, 
variable speeds of the end effector can be obtained in 
the case of CL manipulators even with a constant 
speed motor. This is not possible for OL manipulators. 
If needed, a constant angular speed of link BP (see 
Fig. 7) for the CL case is attainable over a desired  
interval by the appropriate choice of link lengths. Also, 
motion reversal is possible for the CL manipulators 
without reversing the direction of rotation of the motor. 
Next, if link 4 (constant 04) of the CL manipulator 
and link 2' (constant 62) of the OL manipulator are 
fixed, then for the resulting one-degree-of-freedom 
motions, the trajectory of P is a general four-bar 
coupler curve, whereas the locus of P' is still a circle. 
This time it is centered at the origin and has a radius of 
V/j2 + 1'22 — 2l\l2 cos 6'2. Once again, a variable speed 
of P' cannot be obtained by a constant speed motor. 
Also, the trajectory of P' will always be a circle, 
whereas different and relatively more complicated 
trajectories are obtainable for P. 
When the two links are driven independently to 
generate a two-degrees-of-freedom motion, the  
workspace for the OL manipulator is given in polar coordi- 
l/i ~ l'i\ 
(/', + /0. 
(20) 
On the other hand, depending upon the type of  
mechanism (type I or type II) and irrespective of the class, 
the workspace of the CL manipulators is given by Eqs. 
(10-11) or Eqs. (13-14). Thus, we find that the  
workspace of the OL loop manipulator is the same as the 
type I CL manipulator. 
Finally, the relationship between angles p and 6'2 is 
examined. For the OL case, link 2' is driven directly 
and its orientation is measured relative to link 1' by 
the angle of rotation, 6'2. On the other hand, for the CL 
case, link 2 is not driven directly but by link 4 via link 
3. The orientation of link 2 relative to link 1 is given 
by the angle p. If at all times B\ = 0, and Q'2 = p, then 
the trajectory of the wrist point for both the OL and 
CL manipulators will be identical. However, since ft is 
not directly controlled, the problem is to determine 
the values of 04 such that they result in the desired 
values of)?. It may be noted that it is |0, — 04| and not 
just 04 alone that counts in the determination of)?. In 
general, 0 is a function of all the link lengths and also 
the relative orientations of the two driving links. This 
is in contrast with d'2, which is totally independent of 
any other parameter. If we draw the line BD in Fig. 7, 
so that p is divided into two parts 
then 
and 
P = Px+Pi, 
(21) 
(22) 
Therefore, given a fixed set of link lengths and a set of 
values of A0, it is easy to find the corresponding set of 
values for /?. Finding A 0 for a given /? follows exactly 
as above except that diagonal AC is used instead of 
BD. Once a set of A 0 is found, it is easy to regulate 04 
for a given set of 0,: 
= 0, ±A0. 
(23) 
Bajpai and Roth 145 
Thus, any trajectory that can be obtained by using 9\ 
and 02 of an OL manipulator can also be followed by 
a type I (both classes I and II) CL manipulator by 
simply using appropriate combinations of the values 
of 0, and 04. 
7. Wrist Point Not Along the Line of Link 2 
Let P be a general point in the X-Yplane such that the 
orientation of the line CP on link 2 is given by the 
angle S, as shown in Fig. 1. The versatility of any  
manipulator is increased if one adds extra freedoms. In 
our case, it is possible to easily add extra degrees of 
freedom to make 6 and/or e dynamic variables. Four 
variations are suggested, and manipulators may be 
built featuring one or more of these options: 
1. Let S represent a quasi-passive variable. A 
quasi-passive variable implies that 6 should be 
kept fixed for a particular job or operation of 
the manipulator but may be changed to a new 
value for a different operation. The workspace 
will be maximum for 6 = 0 and minimum for 
S = n. It will vary between these two limits for 
other values of 3. 
2. Let S be a dynamic variable and thus allow the 
extension to assume different orientations 
relative to link 2 during the operations of the 
manipulator. This variation provides an extra 
rotary degree of freedom. 
3. Let 6 = 0 at all times and let e be a quasi- 
passive variable such that er 
.A 
specific value of e may be chosen for each job. 
Of course, this will result in different  
boundaries and sizes of the workspace. 
4. Keep 6 = 0 at all times and let e be an active 
variable so that e varies between emin and ^maJf 
even during the operation of the manipulator. 
This provides an extra translational degree of 
freedom. That is, we may permit full extension, 
emaxi when operating at the remote corners of 
the workspace, operate at optimized extensions 
at other locations, and, if needed, shrink to 
emin at still other locations. 
Let us now briefly examine the effect of 8 on the 
workspace of the manipulator. For type I mechanisms, 
the farthest points that can be reached by the wrist 
point relative to the origin occur when 02 = 6X (links 1 
and 2 aligned) and S = 0: 
rmax\max = 'l + Ul + *)• 
(24) 
Similarly, if the sum of any two of/,, l2, and e is not 
greater than the third, the minimum value of rmin with 
respect to S is: 
Otherwise 
rmin\min = |/i ~ k\ ~ e. 
= 0. 
(25) 
(26) 
Let us see what happens when e is allowed to be a 
variable at 6 = 0. To get the largest possible workspace, 
we should maximize rmaJf and minimize rmin. Clearly, 
rmax increases with e and is unbounded. However, rmin 
also becomes very large for large values of e, making it 
undesirable to choose large values of e. The minimum 
of rmin is zero, and this occurs when /, = l2 + e.  
Therefore, a large value of e should be chosen only as long 
as (/2 + e) is approximately equal to /,. It should be 
noted that although e = ^maJf is needed to access points 
farthest from the origin, e = emin is not necessarily the 
required condition to keep to wrist point closest to the 
origin. 
8. Fixed Pivots Not Coincident in the X-Y 
Plane 
We now turn to the general form of the planar five-bar 
mechanism. Up to this point we have, in effect,  
chosen the length of the fixed link to be zero. If the axes of 
the fixed pivots are located at two distinct locations 
(Fig. 9), then the length of the fixed link will no longer 
be zero and consequently the size and the boundaries 
of the maximum achievable workspace will be  
different from what we have seen in Sections 4 and 5. 
The coordinate system, as before, is attached to A 
and the x- and y-axes are aligned with the horizontal 
and vertical respectively. The coordinates of the wrist 
146 Workspace and Mobility 
Fig. 9. Noncoincident fixed 
pivots. 
and 
k2 = Jlj + l\ + 2/4/5 cos 04. 
(32) 
point (Fig. 9) are 
The range of rotation of the driving links will depend 
on the values of the variables kx and k2. This is an 
important contrast with the mechanism studied in 
Sections 4 and 5, where the rotatability was dependent 
on fixed link lengths. As expected, kx and k2 become 
constants /, and /4, respectively, if l5 = 0. Workspaces 
of different sizes will be obtained depending upon the 
values of /,, l2, /3, U, kx, and k2. These cases are  
discussed below. 
Assume that link 1 is fixed at some orientation, 0X. 
Then kx becomes the constant fixed-link length of the 
resulting four-bar mechanism EDCB, and link 4 
serves as the input link. Now the sum (Sx) of the long- 
x = /, cos 6X + (/2 + e) cos (alg ± cos"1 i^jr1—-)), 
y = /, sin 6X + (l2 + e) sin (alg ± cos"1 (^J'*"7')). 
(27) 
(28) 
where 
and 
rXg = MagU^e*0* + l5e^ - lxe^] 
(29) 
Q:,^ = tan ' 
iA sin a4 
^/4 cos 04 
U sin 04 + l5 sin 65 - lx sin 6X \ 
n i + l5 cos 0S — /, cos 6X)' 
Note that both rXg and aXg include the length and 
orientation of link 5. The position of the wrist point 
therefore depends on the lengths of all of the links, the 
input condition (6X, 04), and the fixed value of 65. 
However, one simplification is immediately possible. 
The coordinate frame may be oriented such that its 
x-axis is aligned with link 5. With this choice, 65 = 0. 
Let the length BE be represented by the variable kx 
and the length AD by the variable k2, as shown in Fig. 
9. The variable input angles and the constant link 
lengths will determine the values of these variables: 
fc, = >//? +/i-2/,/5 cos 0, 
(31) 
est and shortest link lengths is compared with the sum 
(S2) of the lengths of the other two links of the four- 
bar mechanism. If Sx > S2, then complete rotation of 
link 4 is not possible. However, if Sx *s S2, then  
complete rotation of link 4 is possible only if either kx or /4 
is the smallest of /c,, l2, /3, and /4. Furthermore, if kx 
is smallest, then the wrist point generates a complete 
circle, whereas if /4 is smallest, then only an arc of the 
circle is traced by the wrist point for 0 =s 04 < 2n. 
Similarly, we may now fix link 4 at some  
orientation, 04. Then k2 becomes the constant fixed-link 
length of another four-bar mechanism, ABCD, and 
this time link 1 serves as the input link. Once again, 
Sx =s S2 is a necessary (but not sufficient) condition for 
link 1 to possibly assume any orientation between 0 
and 2jt. If Sx =s S2 is satisfied, then complete  
rotatability of link 1 is guaranteed only if either /, or k2 is the 
smallest of the link lengths of ABCD. Unlike the  
previous case when link 1 was fixed, here the wrist point 
traces a general sixth degree coupler curve instead of a 
circle whenever link 1 makes a complete rotation. 
In the above discussion, it is important to note that 
the lengths kx, k2 of the fixed links of the two four-bar 
Bajpai and Roth 147 
mechanisms that we considered will be different for 
different fixed values of Bx and 04. However, complete 
independent mobility of the driving links is  
guaranteed for all configurations if the following conditions 
are satisfied—either 1(a) or 1(b) and either 2(a) or 2(b): 
1. (a) 
/, + max(/2, /3, |/5 - /4|) ^ 2 otner tw0 
/, + max(/2, /3, (/4 + /5)) ^ J otner two 
(b) 
(/4 + /5)s£/,,/2,/3 
(U + /5) + max(/,, l2, /3) ^ 2 other two 
2. (a) 
/4*/2./3,l's-/il 
/4 + max(/2, /3, |/5 - /,|) ^ 2 otner two 
/4 + max(/2, /3, (/, + /5)) ^ 2 otner tw0 
(b) 
(/, + /5) + max(/2, /3, U) ^ 2 otner two 
where, if max(«,, «,, nk) is nt then: 
^ other two = nj + nk. 
9. Design Rules 
Our analysis suggests the following design rules: 
1. /,, /2, /3, and /4 should be such that the  
resulting mechanism belongs to class I. In this way, 
we guarantee that the driving links can be 
rotated arbitrarily. Class II mechanisms would 
probably be used only in applications that 
require local properties that are not easily  
attainable through class I mechanisms. 
2. The area (Atl) of the workspace for type I 
mechanisms is given by 
An = 4tt/,(/2 + e), (33) 
and the area (At2) for type II is given by 
Aa = 27T/,(/2 + £>)(C0S fimin - COS p^). (34) 
Therefore, from area considerations  
irrespective of the class, type I mechanisms are more 
desirable. 
3. For type I mechanisms, to get the whole  
circular disc as the workspace in a plane, /, should 
be equal to (/2 + e). Otherwise, only an annular 
portion of the disc would be reachable. 
4. For type I mechanisms, the lengths /3 and l4 
may be altered to get the desired motion  
properties without affecting the workspace. 
10. Conclusions 
This paper introduces some of the kinematic aspects 
of a CL manipulator. Two major questions are  
addressed: First, for a given total workspace, how do 
changes in link lengths affect the boundaries and areas 
of the freely reachable portions? Freely reachable  
portions, as described earlier, correspond to positions 
where any of the driving links can be driven in an  
arbitrary direction without being constrained by the 
position (orientation) of the other link(s). The entire 
workspace is freely reachable for class I mechanisms, 
but only limited portions are freely reachable for class 
II mechanisms. The boundaries of the freely reachable 
workspaces can always be expressed in terms of  
equations of circles for class I mechanisms and as unions/ 
intersections of sets represented by equations of circles 
for class II mechanisms. 
The second question has to do with the two  
constituent single-degree-of-freedom motions that are  
obtained by suppressing one degree of freedom at a time. 
In one case the point path is a circle, and in the other 
case it is a four-bar coupler curve. The geometric 
properties of such curves are well known, and they 
may be exploited to obtain desired motions of the wrist 
(i.e., desired velocities and accelerations in addition to 
positions). Quick return motions, dwell motions, and 
148 Workspace and Mobility 
Fig. Al. Feasible strips in Jc. 
other standard and nonstandard varieties of motions 
may be obtainable in different segments of the  
workspace, and such local properties of motion may be 
utilized within the workspace. 
We have restricted our analysis to manipulators 
where the CL portion is made up of a planar five-bar 
linkage. Furthermore, we have restricted the five-bar 
linkage to revolute joints. This basic structure could be 
generalized by using a spatial CL linkage with other 
types of joints as well. However, this is beyond the 
scope of our present analysis. More simply, one could 
investigate the effect of using one or more prismatic 
joints in place of revolute joints in the planar five-bar 
structure. So, for example, replacing joint 6 (Fig. 2) 
with a prismatic joint and setting /3 = 0 yields a design 
that might be more suited for workspaces that are 
cluttered with obstacles. These and other variants are 
candidates for further investigation. 
Appendix: Direct and Inverse Transformations 
For the sake of completeness we present the  
relationships between world coordinates ( Wc) and joint  
coordinates (Jc), giving the direct transformation (Jc to 
Wc) first and then the inverse transformation ( Wc to Jc). 
For our planar manipulator, Wc consists of a set of 
points (x, y) in Cartesian coordinates or (r, 6) in polar 
coordinates. The joint space, Jc, is made up of (6l, 04). 
Direct transformation deals with the determination 
of the location of the wrist point corresponding to the 
given angular positions of the driving links. The direct 
transformation is describd by Eqs. (1) and (2) and has 
been discussed in detail in Sections 4 and 5. Here, 
only three important aspects need be mentioned: 
1. The entire region covered by Jc will be feasible 
for class I mechanisms. 
2. Only portions of Jc will be feasible for class II 
mechanisms. 
3. For every feasible point in Jc, there will be two 
corresponding points in Wc. One will  
represent the so-called elbow-up configuration and 
the other will correspond to the elbow-down 
configuration. Two such points in Wc will 
coincide whenever links 2 and 3 are collinear 
for a corresponding point in Jc. 
Given a manipulator (i.e., all link lengths are 
known) and a desired position of the wrist point, P(x, 
y), one can find the corresponding orientations (6l, 64) 
of the driving links. The angular positions of the  
driving links (Fig. 2) are found to be 
fl^tan-'OVx) 
_Jx^ + y^ + l\-{l2 + ef\ 
±C0S \ ^VFT^ )' (A1) 
^-^±^<±5Slfl)- (A2) 
where 
a2 = Arg[/,<?/fl' + /2<?ft*], (A3) 
02 = t<m-l(y/x) 
± cos-' , ) (A4) 
V 2(/2 + £>)VFTP /' K } 
and 
r2 = Mag[/,£>'<?' + /2£>'<?2]. (A5) 
Bajpai and Roth 149 
Thus, Eqs. (Al) and (A2) yield (0,, 04) corresponding 
to any given (x, y) and a given manipulator. In  
general, there will be a total of four possible configurations 
of the manipulator that will enable the wrist point to 
reach a desired location. 
In the case of a manipulator with incompletely ro- 
tatable driving links, only two parallel strips will  
constitute the feasible region in Jc. The boundaries of 
these strips are lines representing |A0| = Admin/max and 
lines representing 6X = 0, 2k and 64 = 0, 2n. Let us 
consider the case when /, = 3.0, l2 = 1.5, /3 = 4.0, 
U = 5.0, and e = 1.0. Then, A6min = 22.3° and A0max = 
82.82° and the feasible portion of the region describing 
Jc consists of two parallel strips shown in Fig. Al. Care 
must be taken to insure that when the wrist moves 
from some initial point (lying in the feasible portion of 
Jc) to some final point (also in the feasible portion of 
Jc), the links are driven at speeds that guarantee that 
A0min =s A6 =£ A6max throughout the motion. In the 
special case when the links are driven at equal speeds, 
(#i, 04) always remain in the feasible region. 
References 
Asada, H., and Ro, I. H. 1984 (Oct., Cambridge, Mass.). A 
linkage design for direct-drive robot arms. ASME Paper 
No. 84-DET-143. Presented at ASME 18 th Mechanisms 
Conf. 
Bajpai, A. 1984. Workspace and mobility of links of a 
closed-loop manipulator. Engineers Thesis, Stanford  
University, Department of Mechanical Engineering. 
Freudenstein, F., and Primrose, E. J. F. 1963. Geared five- 
bar motion: part I—gear ratio minus one. ASME J.  
Applied Mechanics, Series E, 30(2): 161 - 169. 
Primrose, E. J. F., and Freudenstein, F. 1963. Geared five- 
bar motion: part II — arbitrary commensurate gear ratio. 
ASME J. Applied Mechanics, Series E, 30(2): 170- 175. 
Stewart, D. 1965 (London, England). A platform with six 
degrees of freedom. Proc. Inst. Mech. Engr., 180( 1 ):371 — 
386. 
Trevelyan, J. P., Kovesi, P. D., and Ong, M. C. H. 1984. 
Motion control for a sheep shearing robot. Robotics  
Research, 1st Int. Symp., eds. Michael Brady and Richard 
Paul. Cambridge: MIT Press, pp. 175-190. 
150 Workspace and Mobility 
George N. Sandor 
Yongxian Xu 
Tzu-Chen Weng 
Abstract 
The paper presents conditions for avoidance of branching in 
the synthesis of7-R spatial mechanisms. These conditions 
are based on the theory of linearly dependent screws by Hunt 
(1978) and on the theory about the existence of tangent loci 
in the so-called stationary configuration of the mechanisms 
{Sandor and Zhuang 1984a. andb). First, the conditions for 
stationary configuration are obtained on the basis of the 
above-mentioned theories. Then, since the related branches 
are at both sides of the special configuration, corresponding 
conditions for avoidance of branching are obtained. Finally, 
we present a numerical example of the synthesis of a 7-R 
spatial motion generator with prescribed finitely separated 
positions, prescribed crank rotations, and with application of 
branching defect avoidance. 
1. Introduction 
The technique of synthesizing mechanisms free from 
branching has been developed by several authors. 
The authors wish to acknowledge the support of the Engineering 
Directorate of the National Science Foundation, the Design, 
Manufacturing and Computer Engineering Division, Design Theory 
and Methodology Program, through Research Grant No. 
DMC-8508029 at the University of Florida. Co-author Yongxian 
Xu acknowledges the support of his employer, the Dalian Railway 
Institute, Peoples Republic of China. 
Synthesis of 7-R 
Spatial Motion 
Generators with 
Prescribed Crank 
Rotations and 
Elimination of 
Branching 
Filemon(1971, 1972) Waldron (1974a, 19746, 1975, 
1976, 1977). Waldron and Strong (1978a, 19786), and 
Waldron and Stevensen (1980) have contributed  
notable graphically based methods to this subject in planar 
linkages. Gupta (1980) and Gupta and Tinubu (1983) 
employed algebraic geometrical techniques to  
eliminate the branch defect in the synthesis of planar and 
spatial bimodal function generating mechanisms.  
Tinubu and Gupta (1984) also presented a method for the 
optimum synthesis of function-generating  
mechanisms with an unlimited number of design  
specifications; this method does not require the use of explicit 
branching constraints. To deal with inequalities such 
as the constraint conditions of avoidance of branching, 
some procedures for inequality manipulation have 
been developed by Gupta (1984). Recently, a vector- 
geometrical approach to eliminate the branch defect in 
the synthesis of spatial motion generators with at least 
one spheric joint was published by Sandor and 
Zhuang (1984a, 19846). The present paper is the  
continuation of the latter two works on the same problem 
in the synthesis of 7-R spatial mechanisms. In the near 
future, we plan to expand the results obtained in this 
paper to include the synthesis of mechanisms with P, 
C, and R joints. 
2. Background 
Linkage mechanisms in general have two or more 
branches for any one position of the input link: the 
Sandor. Xu. and Wetm 151 
kinematic chain from the input link to the output link 
may be assembled in two or more different ways. Two 
related branches may reach each other when the two 
end joints of the branches move away from (or closer 
to) each other. At this moment, the mechanism forms 
a special configuration. Inversely, when the two end 
joints move closer to (or away from) each other, a pair 
of branches will form, one at each side of the special 
configuration. 
There are three ways to explain the conditions under 
which the special configuration occurs: 
1. algebraically, when the input-output equation 
of the mechanism has several solutions for 
intermediate link positions; 
2. geometrically, when the two loci generated by 
two hypothetically disassembled elements of a 
joint, moving about the two end joints of the 
chain which forms the branches, are tangent to 
one another (Sandor and Zhuang 1984a); 
3. and statically, when the chain that forms the 
branches is under a condition of transitory 
static equilibrium (Hunt 1978). 
In the 4-R planar linkage, with input link 1 shown 
in Fig. 1, for example, the two related branches are 
DJLB and D0C0B. The chain that forms the branches 
is from joint D0 to B. When the two end joints of the 
chain, D0 and B, move away from (or closer to) each 
other and reach a limit position where they cannot 
move further, the two branches coincide and a special 
configuration A0BSCSD0 (or A0B'SC'SD0) is formed. 
As shown in Fig. 1A, assuming that A0BS is the 
driver, the special configuration D0CSBS is in a  
condition of transitory statical equilibrium. It could not be 
moved by the force frl and fr2 exerted at its two end 
joints, as shown in Fig. IB, and the link BSA0, having 
reached its extreme position, is transitorily inactive. 
Hunt (1978) defines this special configuration as a 
stationary configuration. Geometrically, at the special 
configuration, the elements of the hypothetically  
disassembled joint Cs, moving about the two end joints, D0 
and Bs, generate the loci L, and L2 (shown in Fig. 
IB), which are tangent to each other. Thus the  
following equation is valid: 
sf-t,Xt2 = 0, (1) 
Fig. LA. Crank and rocker 
planar 4-bar mechanism in 
its extreme positions, where 
the coupler and crank are 
collinear. B. Special  
configuration of crank and coupler 
at which branching can begin. 
where 
t, = S* X D0C, (2) 
t2 = 8* X CA (3) 
represent the direction of velocities of Cs along its 
alternate loci. 
Substituting Eqs. (2) and (3) into Eq. (1), we get 
K ¦ (§<*, X D0CJ X (s„ X C,BJ = 0, (4) 
where sc, sdo, and sb are the unit vectors along the 
axes of joints C\ D0, and B respectively. 
The algebraic signs for the two branches of the left 
side of Eq. (4) are opposite because of the opposite 
directions of (t, X t2) for the two branches (see Fig. 1 A): 
sc • (sdo • D0C) X (§„ X CB) < 0, (5) 
sf • (sdo X D0C„) X (s„ X C,B) > 0. (6) 
The same condition could be obtained from the 
configuration A0B'SC'SD0. As a result, the condition for 
avoidance of the branching problem in synthesis of 
the mechanism could be written as 
[8f •(8*,XD0CI)X(86XC1BI)] m 
• [§c • (§* X D0C,) X (Sf X C,B,)] > 0, [n 
where j = 2, 3 n. 
152 Synthesis of 7-R Spatial Motion Generators 
Fig. 2. Single-loop 7-R (7- 
link) spatial mechanism. 
Any one of all four floating 
links (links 2, 3, 4, and 5) 
could support the moving 
body for spatial motion 
generation; in the example 
given in this paper, link DE 
(link 4) carries the moving 
body. 
Fig. 3. In the special  
configuration of the 7-R single- 
loop mechanism, where 
branching can begin, all 
moving joint axes intersect 
one straight line. 
In spatial mechanisms, when the input link is a 
crank that can rotate a complete circle, the two related 
branches will not coincide anywhere in the whole 
cycle of the mechanism, but hypothetically they could 
be made to reach each other at a stationary  
configuration by moving the pivot A0 away from D0 with the 
direction of its axis unchanged. Then the two branches 
would be at both sides of this stationary configuration, 
and the same condition for avoidance of the  
branching problem would be obtained. 
coordinates denoting the axes of the six revolute joints 
be (sbs; sobs), (sa; s^), . . . , (s^0; s0^0), where sbs, 
§„,..., s^0 are unit vectors on the axes of joints Bs, 
Cs, . . . , G0 and sobs, sOT) . . . , sogo are the  
moments of the above unit vectors with respect to the  
origin of the fixed reference. Because of the linear  
dependence of the six rotors, the following determinant is 
equal to zero: 
3. Condition of the Stationary Configuration 
in 7-R Spatial Mechanisms 
Suppose the 7-R spatial mechanism with input link 1 
(as shown in Fig. 2) may be assembled from joints B 
to G0 in two ways. We hypothetically disassemble the 
joint A0 from the ground and make it move away 
from axis G0 with its axial direction unchanged. Thus 
the two branches move toward each other. At a limit 
position, the two branches coincide and the stationary 
configuration A0BSCSDSESFSG0 is formed (as shown in 
Fig. 3). At this instant, link 1 becomes inactive and 
the six rotors of the revolute joints from Bs to G0  
become linearly dependent (Hunt 1978). Let the Pliicker 
s/«; 
s 
Sds'i 
S 
aes i 
Sfs\ 
s 
^obs 
^ocs 
$ods 
Joes 
Sofs 
^ogo 
= 0 
(8) 
When Eq. (8) is valid, there must be a single rotor 
of pure force frsr(fr = |frl) reciprocal to these six rotors, 
and the line of sr intersects these six axes of the rotors. 
Furthermore, consider the following two facts. 
1. The force /X is exerted by link 1 through joint 
B on these rotors, and it passes through the 
joint Bs. 
Sandor. Xu. and Wens: 
153 
Fig. 4. Plane P containing 
the line where the moving 
joint axes intersect in the 
special configuration is 
perpendicular to the joint 
axis of the input link. 
2. Since there is a couple exerted on the input 
link 1 about the axis of A0, the line of pure 
force frsr can lie only in the plane P, which is 
perpendicular to the direction of sao on the 
axis of joint A0 (see Fig. 3). 
Therefore, the six intersection points, Bs, C's, D's, 
E's, F's, and G's of the vectors sbs, scs, sds, ses, sfs, and 
sgo with the plane P, which is through the point Bs and 
perpendicular to sao, are collinear. 
The coordinates of the intersection points, C's, D's, 
E's, F's, and G's could be obtained, since the point E's, 
for example, is in the plane Pand on the line of axis 
Es (see Fig. 4). Therefore, we have the equations: 
(B,-E;)-sflO = 0 (9) 
and 
e; = e, + a,s„. (io) 
Substituting Eq. (10) into Eq. (9) yields 
A,=(B'rE'j,§" do 
and 
*-5_L5 + 1—71 s„. (12) 
The coordinates of other intersection points could 
be obtained similarly. 
4. Conditions for Avoidance of the Branching 
Problem 
For the special configuration (Fig. 3) to exist, not only 
should the six axes intersect one line, but there also 
should be at least one pair of tangent loci. These loci 
should be generated by the elements of a  
hypothetical^ dissassembled joint in the chain, say joint Es, 
moving respectively with the chains ESDSCSBS and 
ESFSG0 about the two end joints Bs and G0. Now these 
tangent loci are both hyperboloids of revolution, and 
thus their common line element at which they are 
tangent, namely ses, must be perpendicular to sr. 
Let v' and v" denote the velocities of point E's when 
joint Es moves together with the axis of ses to form the 
surfaces of the two loci. Since the two loci are tangent 
at a line ESE'S, the velocities v' and v" should be co- 
planar with contact line ESE'S, which also means that 
v', v", and ses are coplanar. 
From the structure of the linkage, we know that 
v = <Dd%« x (e; - d,)) + ajjscs x (e; - cf» (... 
+ (Dbs(hs*(Vs-Bs)), K V 
v" = cofs(s/s X (EJ - F,)) + cogo(sgo X (E; - GJ), (14) 
where cods, u>cs, cobs, cofs, and cogo are the relative  
angular speeds of the links joined at D, C, B, F, and G0 
respectively at the moment when the special  
configuration is formed. 
The directions of the vectors represented by each 
term of the right sides of both Eqs. (13) and (14) are 
perpendicular to sr regardless of the values of cods, u>cs, 
cobs, wfs, and u>go. Therefore, they are coplanar with 
the unit vector ses. This means that the first terms in 
the right sides of Eqs. (13) and (14) are coplanar with 
154 Synthesis of 7-R Spatial Motion Generators 
Fig. 5. Positions of two 
adjacent floating links at the 
moment of the beginning of 
branching. 
ses, and thus the following equation is valid: 
§« ' [§* X (Ei - D,)] X [§* X (EJ - F5)] = 0. (15) 
When the joint B hypothetically moves toward axis 
G0 from the position Bs in the special configuration, 
the joint E at which the two loci are tangent could 
move in two different ways, while the other joints at 
which the loci are not tangent could move in only one 
way, determined by the moving direction of joint E. 
In this way, a pair of branches is formed. For the two 
branches, the intersection points of their axes of the 
joints with the plane P, C, D', E', F' and Cb,D'b,E'b, 
F'b will be at both sides of the line BG'0, as shown in 
Fig. 5. Thus, Eq. (15) turns out to be an inequality, 
and the sign of the non-zero left side of the inequality 
would remain the same within one branch. However, 
for the other branch it would change to the opposite, 
i.e., the sign of se • (sd X DE) X (S/X FE') is opposite 
to the sign of s^ • (sdb X DAE£) X (§# X FfcE£), because 
of the different directions of (sd X DE') X (s,X FE') 
from (sdb X DAE£) X (s^ X F^) (see Fig. 5). In other 
words, if the configurations at the first position and 
theyth position belong to the same branch, the  
following inequality would be valid: 
[sel ¦ (sdl X D.Ef) X (§„ X F,E',)] 
• [sej • (sdj X D7Ej) X (sfj X F,E;)] > 0 (16) 
j = 2, . . . , n. 
From Eq. (12), Ej and Ej can be obtained: 
Ei = E, + [(BirE^§Jsg„ (17) 
and subscript j covers all positions other than the 
starting position 1. This also means that if Eq. (16) is 
satisfied during the period from the first to theyth 
position, the mechanism synthesized will not have a 
branching problem within that period. 
It should be noted that if the value of sej • sao(j = 1, 
2, ...,«) is zero, the axis of £, is perpendicular to 
the axis of joint A0 and Eq. (16) would fail. In this 
case, we could check the position that is close but  
different from the one that caused the failure. 
Similarly, we may obtain the other three conditions 
for avoidance of branching in the other joints of the 
B-G0 chain as follows: 
[§„ •(§*,XB1Cl)X(8„lXDlCl)] 
• [sC7 • (§*; X B,C;) X (sdj X DjCj)] > 0, U V 
[8*1 ' (Sd X C,D',) X (§„ X E,D',)] 
• [sdj ¦ (sCJ X cpi) X (sej X EyDJ)] > 0, UU 
[§,, ¦(S(1XElP,)X(SwXG8Fi)] 
• [s^ • (sej x e7f;) x (v x cf;)] > o. KZl 
The intersection points C\, Cj, D\, D]\ and F\, Fi of 
the respective axes sc, sd, and s^with the plane P in 
Eqs. (19), (20) and (21) may be obtained by equations 
similar to Eq. (12). 
Sandor. Xu, and Wen si 155 
Fig. 6. The 7-R (7 links) 
spatial motion generator 
showing the moving  
coordinate system oxyz embedded 
in link DE. 
5. Synthesis Procedure for the 7-R Spatial 
Motion Generator 
The task is to design the 7-R motion generator  
mechanism with prescribed crank rotations and with  
application of branching defect avoidance. The input crank is 
link 1, and the "hand" is embedded in link 4, as 
shown in Fig. 6. It is to be guided to pass through n 
finitely separated prescribed spatial poses* each pose 
being prescribed by way of the position of the origin of 
the moving coordinate system and the orientation of 
the axes embedded in the moving system by way of 
Euler angles with respect to the fixed frame. Input 
crank rotations are also prescribed and coordinated 
with the prescribed poses of link 4. 
The mechanism may be divided at the moving  
origin o into a 4-R chain and a 3-R chain. Then, if the 
displacement ox Oj takes place, two closed loops are 
formed, as shown in Figs. 7 and 8, respectively. 
Since the conditions for avoidance of branching are 
related to the whole mechanism, the equations of the 
* Pose in European usage is equivalent to the position of a rigid 
body in a 3-D space, i.e., the position of a point and the orientation 
of the body. 
156 Synthesis of 7-R Spatial Motion Generators 
Fig. 7. Schematic diagram 
for synthesizing the 4-R 
chain. 
two closed loops are solved simultaneously with  
inequality constraints —Eqs. (16), (17), (20), and (21) — 
by way of numerical optimization techniques. 
5.1. Synthesis Equations of the 4-R Chain 
5.1.1. The Loop-closure Equations 
For the 4-R chain shown in Fig. 7, the first andyth 
position of the chain form a closed loop 
A0B{C{DxoxOjDjCjBjA0. Therefore, we may write the 
following loop-closure equation as 
(b^-b.)+ (€,--€,) 
+ (dJ-di) + (rdj-rdl)-SOJ = 0, (22) 
Fig. 8. Schematic diagram 
for synthesizing the 3-R 
chain. 
where j = 2, . . . n, with n the number of prescribed 
poses for link 4, and b, = B, — A,, c, = C, — B,, d, = 
D, — C,, rdx = o, — D,, and 
br^vUb^l^lb, (23) 
c, = [*,„, sao][RebJ, §*.]c, = [*2]c, (24) 
d, = [R0aj, sao][Rdbj, 8W][/^, Sdld, = [*3]d, (25) 
*dj = [Reaj, ho\[RebJ, hi][ReCJ, KiMedJ, Srfitai (26) 
= [RJr* 
where, 0aj, 6bj, 0CJ, and 0^- are the relative angular  
displacements of the adjacent links at joints Aot B, C, 
and D from the first position to theyth position. 
In our problem, 0aj are given as the prescribed crank 
rotations. In general, the rotation matrix [Re, s] (San- 
dor and Erdman 1984) for angle 0 about the axis with 
unit vector S is 
s2xve + ce sxsyve - szse sxszi e + SySe 
sjsyve + szso s2xve + ce syszve - sxse 
_SxSyV0-SyS0 SyS2Vd + SxSd S2J'8 + Cd J 
Thus, Eq. (22) may be rewritten with the rotation 
operators as: 
(27) 
(R, - I)b, + (R2 
I)c1 + (R3-I)d1 
-^ = 0, 
(28) 
where I is the 3 X 3 identity matrix. 
Equation (28), which deals with the relationship 
between the displacements of the vectors, may be also 
called the displacement equation. Also, since it  
includes Soj, the linear displacement vector of the  
moving origin, it could be called the motion increment 
equation. 
5.1.2. Orientation Equation 
Since rdj,j=l,2, . . . , n, are all embedded in the 
guided body, link 4, the following equation should be 
satisfied: 
where the matrix [RJ7 is 
(29) 
[RJ/ 
*\j y\j z\j 
X2j }'2j z2y 
L Xlj >'3/ Z3>. 
7=2, 
, « (30) 
where the elements of [Re]j are determined from the 
Euler angles defining the prescribed rotations of the 
moving body from position 1 to position7 (see Eq. 
(6.70) in Sandor and Erdman (1984). If we specify in 
the first position that the moving coordinate system is 
oriented parallel to the global system (i.e., the three 
Euler angles of the moving system with respect to the 
global system in the first position are all zero), then 
[RJ/ (J:= 2, . . . , n) are the absolute rotations  
prescribed for the moving body. Comparing Eq. (29) with 
Sandor. Xu. and Wen si 157 
Table 1. The Number of Equations, Unknown Variables, and Free Choices 
n 
2 
3 
4 
5 
Number of 
Scalar 
Equations 
6n 
12 
18 
24 
30 
4-R Chain 
Number of 
Scalar 
Variables 
3« -h 21 
27 
30 
33 
36 
Free Choices 
21 
-3/i 
15 
12 
9 
6 
Number of 
Scalar 
Equations 
6n- 1 
11 
17 
23 
29 
3-R Chain 
Number of 
Scalar 
Variables 
3« + 15 
21 
24 
27 
30 
Free Choices 
16 
-3/i 
10 
7 
4 
1 
Eq. (26), the following equation should be true: 
(R4-[Rel)rdl = 0,U=2, ...,/!). (31) 
Since Eq. (31) deals with the relationship between 
the given orientations and the realized orientation of 
the rigid body in the 4-R chain of the mechanism, it 
could be called the orientation equation. 
5.1.3. Unit Vecto Constraint Equations 
For the unit vectors, the following equations should be 
included: 
**ao 
sbl 
Sci 
• §«, - i = o, 
• §*, - 1 = 0, 
• scl - 1 = 0, 
(32) 
(33) 
(34) 
sd\ ' sdi 1 — 0, 
(35) 
5.1.4. Common Normal Constraint Equations 
To assure that b, is the common normal of sao and 
sM, the following equations should also be included: 
b,-S„ = 0, (36) 
b, • sbl = 0. (37) 
5.1.5. The Number of Scalar Equations and the 
Number of Unknown Scalar Variables 
There are 3(« — 1) scalar equations in both Eqs. (22) 
and (31), four unit vector constraint equations from 
Eqs. (32)—(35), and two common normal constraint 
equations. Thus the total number of scalar equations is 
6(n — 1) + 6 = 6n. The unknown variables, which 
need to be determined to define the 4-R chain, are the 
geometrical parameters A0, Sao, b,, sbl, c,, scl, d,, s^,, 
and the kinematical variables 6bj, 6cj, and 0dj 
(7 = 2,..., ri). The total number of unknown scalar 
quantities is 3(n — 1) + 24 = 3/7 -1-21. 
5.2. Synthesis Equations of the 3-R Chain 
The closed loop G0FxExoxOjEjFjG0 formed by the 
configuration of the 3-R chain at the positions 1 and j 
is shown in Fig. 8. The synthesis equations for this 
loop can be written similarly to those for the 4-R chain. 
5.2.1. Loopclosure Equations 
+ ([R»„, Ko)[RefJ, S/i][R<v S*il ~ !)r" 
~SOJ = 0 (7 = 2 n) 
(38) 
where f, = F, — G0, e, = E, — F,, rei = o, - E, and 
6gj, 6jj, and 6ej are the relative angular displacement of 
adjacent links at joint G0, F, and E, respectively, from 
position 1 to/ 
158 Synthesis ot 7-R Spatial Motion Generators 
Table 2. Prescribed Positions, Orientation Parameters, and Correlated Crank Rotation Angles 
Position 
Number 
Position Vector o, 
of the Moving 
Origin with Respect 
to the Fixed Frame 
Euler Angles of 
the Moving Body 
with Respect to 
the Fixed Frame 
Crank 
Rotation 
Angles 
(degs.) 
ojx 
1.50 
0.75 
0.40 
0.25 
°Jy 
1.50 
1.25 
0.75 
0.50 
0.75 
0.50 
0.35 
0.35 
o 
25 
30 
35 
Pi* 
0 
25 
30 
35 
C,/'t 
0 
10 
20 
20 
0 
30 
45 
60 
f The first subscript denotes the position and the second subscript denotes the axis of rotation (in degrees). 
Table 3. The Scalar Variables to be Assumed Arbitrarily 
Variable 
A ox 
Aoy 
Aoz 
$aox 
Jaoy 
$aoz 
Sb\x 
Value Assumed 
-2.50 
-1.50 
0.75 
0.35 
-0.55 
0.75829 
0.82 
Variable 
Sb\y 
sb\z 
Gox 
Goy 
Goz 
Sgox 
Value Assumed 
OAb 
0.34059 
3.50 
2.50 
-0.25 
-0.56 
5.2.2. Orientation Equation 
([R<v vMRflg* ^[R^, sel] 
-[R,]>,.=0 0 = 2, 
,n) 
where the matrix [RJ7 is the same as in Eq. (31). 
5.2.3. Unit Vector Constraint Equations 
5.2.4. Common Normal Constraint Equations 
f, • sgo = 0 
(39) 
Sgo ' S^ ~ 1 = 0 
§yi ' s/i ~ ! = ° 
s«i • se, - 1 = 0 
(40) 
(41) 
(42) 
fi • S/i = 0 
(43) 
(44) 
The total number of scalar equations for the 3-R 
chain is 6(n — 1) + 5 = 6« — 1. The unknown  
parameters are Ga, s^,, f,, sfl, e,, and sel; and the unknown 
variables are 6^, Qs and 6ej, or a total of 3(« - 1) + 
18 = 3n + 15 unknown quantities. 
For the synthesis of the whole mechanism, in order 
to guide the moving body (line 4) through the  
prescribed poses precisely, we should make the number of 
scalar design parameters equal the number of scalar 
equations and take the rest of unknown scalar  
variables as free choices. The number of equations,  
unknown variables, and free choices for the synthesis of 
these two chains are shown in Table 1. 
From Table 1, we see that five is the maximum 
number of the prescribed poses for which the  
mechanism could be synthesized to guide the moving body 
through precisely. When the number of the poses is 
more than five, the prescribed poses can be passed 
through by the rigid body only approximately. 
6. Optimization Techniques 
The practical approach to the problem of synthesis is 
using an optimization technique to obtain the optimal 
parameters of the mechanism that would lead to the 
minimum structural error at the prescribed positions. 
In the case where the number of equations equals the 
number of design parameters, we would expect to 
reduce the error to zero. 
The Hooke-Jeeves (1961) pattern search method is 
used in this example because of its simplicity and wide 
adaptability and because it does not require the calcu- 
Sandor, Xu, and Weng 159 
Fig. 9. Oj of the moving are embedded in the body of 
system is attached to the the coupler, represented by 
apex of the coupler triangle the screened triangle in Figs, 
shown in Figs. 10 and 11. 10 and 11. 
The moving coordinate axes 
0.2 0.4 0.6 0.8 1.0 1.2 1.4 1.6 Y 
0 
0.2 - 
0.4 . 
0.6- 
0.8- 
1.0. 
1.2- 
1.4- 
1.6. 
xl 
0.8- 
0.6- 
0.4- 
0.2- 
0 - 
J L 
J I 1 I L 
Ou Xu 0» 3 
y2 
,o», 
X2 
Oi ,Zi 
Xl 
D 
yi 
Oi,yi ' X! oi,yi 
ZA..W 
o2 
x2 
—i 1 1 1 1 1 1 1—^^ *^ 1 1 1 1 1 1 r 
0.2 0.4 0.6 0.8 1.0 1.2 1.4 1.6 Y X 1.6 1.4 1.2 1.0 0.8 0.6 0.4 0.2 
0.8 
-0.6 
-0.4 
-0.2 
0 
lation of gradients. An exterior penalty function is also 
applied for dealing with the inequalities in Eqs. (16), 
(19), (20), and (21). 
In order to obtain the optimal parameters of the 
mechanism, the following function should be  
minimized: 
<D(x, r) = £ Ft{xf + r £ < «/(x) > z, MM 
where F,, F2, . . . , F47 are the left sides of the scalar 
components of Eqs. (28) and (31)-(44) respectively, r 
is the positive penalty parameter, z is a positive even 
number, and g,, g2, . . . , gl2 are the inequalities in 
Eqs. (16) and (19)-(21), respectively. 
7. Numerical Example 
7.1. The Problem 
There are four prescribed positions of the rigid body 
in our example problem. The positions of the origin of 
the moving coordinate system and the orientation 
160 Synthesis of 7-R Spatial Motion Generators 
Fig. 10. Three orthographic 
views of the synthesized 7-R 
(7 link) motion generator; 
the screened triangle  
represents the moving body whose 
positions have been  
prescribed. The first prescribed 
position. 
parameters of the moving body in the prescribed poses 
are shown in Table 2. The scalar variables to be  
assumed arbitrarily as the free choices are in Table 3. 
The prescribed positions and orientations of the  
moving body are shown in Fig. 9. 
Sandor, Xu, and Weng 161 
Fig. 11. The fourth  
prescribed position. 
162 Synthesis of 7-R Spatial Motion Generators 
7.2. Solution 
Dimensions of the synthesized mechanism in the first 
and fourth positions are: 
A0 = - 
**ao 
b, = 
SM = 
b4 = 
SM = " 
Ci = 
Scl =¦ 
c4 = 
So4 = ' 
d, = 
sd\ = 
d4 = 
sd4 = 
*d\ =¦ 
XdA = ' 
re\ =¦ 
r* = 
ei =¦ 
sel = 
e4 = 
S^4 = 
f. = 
S/1 = 
u = 
S/4 = 
Go = 
^eo 
i 
-2.5000 
0.3500 
0.9120 
0.8200 
1.5135 
-0.0032 
-1.4804 
-0.6789 
-3.0667 
-0.6761 
4.6968 
0.9004 
4.6323 
0.8999 
-0.1284 
-0.3457 
-2.7776 
-2.6034 
-3.1578 
0.8317 
-4.4679 
0.9189 
3.9354 
0.3238 
3.9140 
0.1505 
3.5000 
-0.5600 
J 
-1.5000 
0.5500 
0.8551 
0.4600 
0.4870 
0.5849 
2.5325 
0.5873 
0.3138 
0.2235 
0.9550 
0.3681 
-1.1767 
0.1250 
-0.3676 
0.0151 
0.8501 
1.0267 
-3.5532 
-0.0875 
-3.3210 
-0.1689 
1.7031 
0.3377 
2.4306 
0.2464 
2.5000 
0.6230 
k 
0.7500 
0.7583 
-1.0412 
0.3406 
-0.3454 
0.8111 
0.9529 
-0.4408 
0.1015 
-0.7021 
-0.0282 
0.2319 
-0.3611 
0.4177 
0.1165 
0.2132 
-1.2733 
-1.4924 
4.3658 
-0.5483 
3.2658 
-0.3566 
-2.0925 
0.8838 
-1.2406 
0.9574 
-0.2500 
-0.5461 
additional prescribed conditions, such as limits on the 
transmission characteristic and complete crank  
rotation. The authors intend to pursue these extensions. 
Acknowledgments 
The authors appreciate the help of Mrs. Avis Clark 
with her excellent typing. 
Appendix: Glossary of Symbols 
1. A0BCDEFG0 and A0BCbDbEhFhG0: a pair of 
branch configurations. 
2. ASBSCSDSESFSG0: stationary configuration. 
The synthesized mechanism 
position is shown in Figs. 10 
8. Conclusion 
in the first and fourth 
and 11 respectively. 
A 7-R spatial motion generator has been synthesized 
by numerical methods with four prescribed positions 
and orientations of the moving body attached to one of 
the floating links of this single-loop chain. Constraints 
are demonstrated for the avoidance of branching  
according to criteria derived in this paper. 
The method demonstrated here can be extended to 
¦'• V*fos> ^obstf v*m> ^ocs)t 
, (§«,; s0goY Plucker 
coordinates of the rotors of the revolute joints 
B, C, . . . , G at the stationary configuration. 
Bs, C's, D's, E's, F's: intersection points on the 
plane P with the axes of the revolute joints B, 
C, . . . , Fat the stationary configuration. 
frsr: reciprocal rotor to the linearly dependent 
As, 
,)at 
6. 
10. 
11 
rotors (sfe;s^)(s 
the stationary configuration. 
Xe: Distance from point E's to Es along the 
axis of joint E at the stationary configuration. 
v', v": velocities of the point Es when  
elements of the hypothetically dissassembled 
joint Es are moving respectively with the 
chains ESDSCSBS and ESFSG0 about the two 
end joints Bs and G0 at the stationary  
configuration. 
wds, cocs, cubs, cofs, and cogo: relative angular 
speeds of adjacent links at the D, C, B, F, and 
G joints at the moment when stationary  
configuration is formed. 
AoBxCxDxExG0 and A0BjCjDjEjFjG0:  
configurations at the first andjlh positions. 
C\, D[, E\,F'X and Cj, D'j, Ej, Fj:  
intersection points on the plane P with the axes of 
the joints C, D, E, and F at the first and the 
yth positions respectively. P is the plane 
through B, perpendicular to the axis of A. 
rc and rd: position vectors of the joints C and 
D respectively in the moving coordinate  
system oxyz. 
Sandor, Xu. and Weng 163 
12. [RJ7: coordinate transformation matrix from 
the moving coordinate system oxyz to the 
fixed coordinate system OXYZ at theyth 
position. 
13. 6aj, 6fj and 6^: relative angular displacements 
of the links adjacent at joints A0, Fand G0 
from the first position to theyth position. 
14. [R0aj, sj, [Rd/j, sfl], [Rga, sgo]: rotation  
matrices of angle 0aj, dfj and 0^ about unit vectors 
sao, §y,, and sgo respectively. 
15. n: number of the prescribed positions of the 
moving body. 
References 
Filemon, E. 1971 (Sept. 13-20, Kupari, Yugoslavia). In 
addition to the branching theory. Proc. 3rd World  
Congress for the Theory of Machines and Mechanics, Vol. D: 
63-78. 
Filemon, E. 1972. Useful ranges of centerpoint curves of 
design of crank and rocker linkages. Mechanism and 
Machine Theory 7:47-53. 
Gupta, K. C. 1980. Synthesis of position, path and function 
generating four-bar mechanisms with completely rotatable 
driving links. Mechanism and Machine Theory 15:93- 101. 
Gupta, K. C. 1984 (July 11-13, Tokyo, Japan). Applications 
of inequality manipulation in defect-free mechanism 
synthesis. Proc. Int. Symp. Design and Synthesis: 649 -656. 
Gupta, K. C, and Tinubu, S. 1983 (Dec). Synthesis of 
bimodal function generating mechanisms without branch 
defect. Trans. ASME, J. Mechanisms, Transmissions and 
Automation in Design 105(4):641-648. 
Hooke, R., and Jeeves, T. A. 1961. "Direct search" solution 
of numerical and statistical problems. / Assn. for  
Computing Machinery 8:212-229. 
Hunt, K. H. 1978. Kinematic geometry of mechanisms. 
London: Oxford University Press. 
Sandor, G. N., and Erdman, A. G. 1984. Advanced  
mechanism design: analysis and synthesis, Vol. 2. Englewood 
Cliffs, N.J.: Prentice-Hall. 
Sandor, G. N., and Zhuang, X. 1984a (Sept.). On the  
elimination of the branching problem in the synthesis of spatial 
motion generators with spheric joints, part I: theory. 
Trans. ASME, J. Mechanisms, Transmissions and  
Automation in Design 106(3):312-318. 
Sandor, G. N., and Zhuang, X. 19846 (Sept.). On the  
elimination of the branching problem in the synthesis of spatial 
motion generators with spheric joints, part II: application. 
Trans. ASME, J. Mechanisms, Transmissions and  
Automation in Design 106(3):319-326. 
Tinubu, S. O., and Gupta, K. C. 1984 (Sept.). Optimal  
synthesis of function generators without the branch defect. 
Trans. ASME, J. Mechanisms, Transmissions and  
Automation in Design 106(3):348-354. 
Waldron, K. J. \914a. Range of joint rotation in planar 
four-bar synthesis for finitely separated positions, part 1: 
the multiple branch problems. ASME Paper, 74-DET-108. 
Waldron, K. J. 19746. Range of joint rotation in planar 
four-bar synthesis for finitely separated positions, part 2: 
elimination of unwanted Grashof configuration. ASME 
Paper, 74-DET-109. 
Waldron, K. J. 1975 (Nov., Chicago). Graphical Burmester 
design of four-bar linkage for a specified position order 
and with all positions reachable without disconnection. 
Proc. 4th OSV Applied Mechanisms Conf, pp. 8-1 -8-13. 
Waldron, K. J. 1976 (Feb.). Elimination of the branch  
problem in graphical Burmester mechanism synthesis for four 
finitely separated positions. Trans. ASME, J. Engineering 
for Industry, Series B, 98( 1): 176- 182. 
Waldron, K. J. 1977. Graphical solution of the branch and 
order problem of linkage synthesis for multiply separated 
positions. Trans. ASME, J. Engineering for Industry, 
Series B, 99:591-597. 
Waldron, K. J., and Strong, R. T., 1978a. Improved  
solutions of the branch and order problems of Burmester 
linkage synthesis. Mechanism and Machine Theory 
13(2):199-207. 
Waldron, K. J., and Strong, R. T. 19786 (Oct.) Improved 
precision position mechanism synthesis. NSF Final  
Report, No. TR-12, University of Houston. 
Waldron, K. J., and Stevensen, E. N. Jr. 1980. Elimination 
of branch, Grashof, and order defects in path-angle  
generation and function generation synthesis. J. Mechanism 
and Machine Theory 15:93-101. 
164 Synthesis of 7-R Spatial Motion Generators 
E F Fi^ter A Stewart Platform- 
Based Manipulator: 
General Theory and 
Practical Construction 
Abstract 
The Stewart Platform is one example of a parallel connection 
robot manipulator. This paper summarizes work that has 
been done at Oregon State University over the past several 
years on this topic. The work has fallen into two general 
areas: theoretical consideration of the generalized Stewart 
Platform and practical considerations for building a working 
machine. Both of these areas are covered in this paper. 
The theoretical part of the paper discusses the following 
four problems: 
1. Given the position and orientation of the end effector, 
what are the actuator coordinates"* 
2. Given the velocity, position, and orientation of the 
end effector, what are the actuator velocities? 
3. Given the forces exerted on the end effector by the 
external world and the accelerations of the end  
effector, what are the forces at the actuators? 
4. What are the singular configurations of the  
manipulator? For the Stewart Platform, the singular  
configurations are positions where the end effector gains one 
or more degrees of freedom. 
After the theoretical problems have been solved, there are 
still a group of practical problems to be tackled when a real 
machine is built. How can the general configuration be  
simplified to make the solution of the equations practical? Once 
a configuration is decided upon, what are the construction 
considerations for building a real machine? What is the 
range of motion of the end effector? What are the necessary 
ranges of motion of the joints? What are the implications of 
the singularities of the Stewart Platform and what are some 
practical ways of solving the problems they cause? 
In the process of doing this research, three machines were 
The work presented in this paper was supported in part by National 
Science Foundation Grant MEA-82-21403. 
built and a computer simulation was written and used. The 
most recent machine and the computer simulation will be 
described in this paper. 
1. Introduction 
Most of the literature on robot manipulators is  
concerned with serially connected mechanisms, that is, 
mechanisms whose links and joints alternate with one 
another in a long chain. Parallel connection is an  
alternative type, where the links and joints form two or 
more serially connected chains; these chains connect 
the base of the manipulator with the end effector. 
Figure 1 illustrates simple examples of these two  
configurations. A start at classifying the many possible 
parallel connection manipulators has been presented 
by Earl and Rooney (1983). There are also  
combinations in which part of the manipulator is serial and 
part parallel (Hunt 1983). 
The subject of this paper is a parallel connection 
manipulator called the Stewart Platform, illustrated 
simply in Fig. 2. The basic reference for this  
mechanism is the paper by Stewart (1965), which suggests 
using it as an aircraft simulator motion base. Diment- 
berg (1965) uses the body supported by six rods as an 
example application of screw calculus. Hunt (1978) 
suggests its use as a manipulator and mentions some 
of its advantages and disadvantages. Fichter and 
McDowell (1980) describes some of its advantages and 
disadvantages as a manipulator in greater detail. 
Fichter and McDowell (1983) describes a technique 
for determining the value of the joint variable for every 
joint of the mechanism, not only the powered joints. 
This information is valuable for the practical design of 
the joints in each of the supporting legs. Hunt (1983) 
discusses some alternative mechanical designs for the 
Stewart Platform. A group in Great Britain designed 
and built a manipulator based on the Stewart Platform 
Fichter 165 
Fig. 1. Simple planar (2-di- 
mensional) examples of 
series- and  
parallel-connected manipulators. 
(Powell 1981, Potton 1983). Yang and Lee (1984) 
presents a solution to the kinematics of a simplified 
version of the Stewart Platform but does not consider 
the general Stewart Platform. Yang and Lee (1984) 
also presents some preliminary information on a  
simulation. In a previous paper Fichter (1984) presented 
some of the material on kinematics and differential 
kinematics presented here, but this material has been 
clarified and expanded for this paper. 
The first part of the paper addresses the following 
four questions: 
1. Given a position and orientation of the end 
effector, what are the necessary actuator  
coordinates? This is sometimes called the inverse 
kinematics problem for serially connected 
manipulators. 
2. Given a position, orientation, and velocity of 
the end effector, what are the necessary  
actuator velocities? 
3. Given a position, orientation, and external 
force and torque on the end effector, what are 
the necessary actuator forces? 
4. Is the manipulator singular for a particular 
position and orientation of the end effector? 
These first four questions are initially considered for 
the completely general Stewart Platform. 
In the last part of this paper, the problem considered 
is how to build a practical manipulator. This  
discussion includes the simplification of the general  
equations derived in answering the first four questions, a 
description of a computer simulation of the Stewart 
Platform, and a description of a prototype machine. 
Fig. 2. One of the common 
kinematic arrangements of 
the Stewart Platform. 
2. Kinematic Equations for the General 
Stewart Platform 
The Stewart Platform consists of two bodies connected 
by six legs, which can vary in length (Fig. 3). One of 
the bodies is called the base and the other is called the 
platform. Notice the topological symmetry of each 
body relative to the other. This symmetry makes the 
assignment of these names arbitrary. 
Each of the six legs has one of its end points fixed in 
the base and the other end point fixed in the platform. 
The locations of these six points in each body are  
chosen arbitrarily. (There are a few restrictions on the 
choice of positions. For instance, if the points in the 
base and in the platform are at the corners of regular 
planar hexagons, the platform is not always con- 
166 A Stewart Platform-Based Manipulator 
Fig. 3. A generalized Stewart 
Platform with the base and 
platform coordinate systems 
shown. The six points in the 
base and the six points in 
the platform at the ends of 
the legs are illustrated along 
with the vector descriptions 
of points b, and p, in both 
coordinate systems. The 
relationships between the  
coordinate systems T, R, "T, 
andpR are also illustrated. 
strained relative to the base.) A right-handed  
coordinate system is defined at a convenient place in each 
body (Fig. 3). 
Each of the six points in the base is described by a 
position vector, B,, referenced to the base coordinate 
system. (Definitions for all symbols will be found in 
the Appendix.) Similarly, each of the points in the 
platform is described by a position vector ^P,,  
referenced to the platform coordinate system. The left 
superscript will be used to indicate the coordinate  
system to which a particular vector is referenced; P is for 
platform, and no left superscript is for base. Vectors 
will be treated as row matrices unless otherwise noted. 
The orientation of the platform relative to the base 
is defined by a rotation matrix, R. 
R = 
ocx px yx 
OCy Py 7y 
(*z Pz 7z. 
(1) 
The column vectors, a, p, and y, that make up this 
matrix are the unit vectors along the x-axis, y-axis, and 
z-axis, respectively, of the platform coordinate system. 
The matrix R can also be used to transform free  
vectors from the base coordinate system to the platform 
Fichter 167 
Fig. 4. The unnormalized 
Plucker coordinates of the 
line through points Q, and 
Q2 can be decomposed into 
two three-component vectors, 
SandM'. 
coordinate system. The matrix R will be used in both 
of these ways: as a description of the orientation of the 
platform relative to the base and as a transformation 
matrix. 
The position of the platform relative to the base is 
denned by a translation that may be written as a  
vector, T, from the origin of the base coordinate system 
to the origin of the platform coordinate system: 
T = [TX Ty Tz]. 
(2) 
Similarly, the orientation of the base relative to the 
platform is defined by a rotation matrix, PR: 
"R = R-' = Rr = 
ocx 
Ac 
Yx 
ay 
fiy 
Yy 
az 
& 
Yz. 
(3) 
The column vectors making up this matrix are the 
unit vectors along the x-axis, y-axis, and z-axis,  
respectively, of the base coordinate system. The matrix PR 
will be used in two ways: as a description of the  
orientation of the base relative to the platform and as a 
transformation matrix. 
The position of the platform relative to the base is 
defined by a translation that may be written as a  
vector, PT, from the origin of the platform coordinate 
system to the origin of the base coordinate system: 
T = -TR. 
(4) 
In this equation, the rotation transformation R is used 
to find the components of translation vector T in the 
platform coordinate system. The minus sign is  
required since the vector PT is in the opposite direction 
from the vector T. 
Equations (1) and (2) give a complete description of 
the platform coordinate system referenced to the base 
coordinate system, while Eqs. (3) and (4) give a  
complete description of the base coordinate system  
referenced to the platform coordinate system. 
It is convenient to treat the legs as lines and to  
represent them as line coordinates. The most applicable 
set of line coordinates are the Plucker coordinates, 
which may be determined from any two distinct 
points, Q, and Q2, on the line as shown in Fig. 4 and 
in the equations below: 
S = Q2-Q,, (5) 
M' = Q, X Q2 = Q, X S = Q2 X S. (6) 
The vector S lies along the line and the vector M' is 
perpendicular to the plane containing the line and the 
origin. The vector M' is the moment of the vector S 
about the origin. These two three-component vectors 
are assembled into the six-component vector of 
Plucker coordinates of the line: 
U' = [SX Sy Sz Mx M' M'z\. 
(7) 
It will be useful to normalize the Plucker coordinates 
with respect to the magnitude of the vector S: 
M = 
|S| 
M' 
(8) 
(9) 
168 A Stewart Platform-Based Manipulator 
where 
the equation below for the leg vector, S(: 
|S| = VS^S. S/ = T + (^P/R7')-B/. (11) 
The vector s is the unit vector in the direction of the 
line, and the magnitude of the vector M is the shortest 
distance from the origin to the line. Thus vector M is 
the moment about the origin of a unit force acting 
along the line. The vectors s and M can be assembled 
into the normalized Plucker coordinate vector: 
U = [sx sy s2 Mx My Mz]. (10) 
An alternative presentation of the Plucker  
coordinates is given by Hunt (1978). 
2.1. Determining Leg Lengths, Directions, and 
Moments 
The lengths, directions, and moments of the legs can 
be referenced to either the base coordinate system or 
the platform coordinate system. First, equations for 
these quantities referenced to the base coordinate  
system will be derived and then similar equations for the 
same quantities referenced to the platform coordinate 
systems will be derived. 
To determine these three quantities, we begin by 
writing an equation for the vector, S(, from B, to P,: 
S, = P,-B,. 
In this equation, the point in the platform is referenced 
to the base coordinate system. Hence, the coordinates 
of the platform point must be transformed to the base 
coordinate system: 
P, = T + ("P, pR), 
P( = T + (pP(Rr). 
The first term on the right side of this equation  
accounts for the translation from the origin of the base 
coordinate system to the origin of the platform  
coordinate system. The second term on the right side of this 
equation transforms the components of the vector PP, 
from the platform coordinate system to the base  
coordinate system. These equations may be combined into 
The length of the leg, ah is the magnitude of vector S,: 
ff, = |S,|=Vsrs;. (12) 
The direction of the leg referenced to the base  
coordinate system, s(, is the unit vector along S(: 
The normalized moment of the leg vector about the 
origin of the base coordinate system, M,-, can be 
found by substituting into Eq. (6): 
M, = B, X s, = [T + ("P, R7")] X s,. (14) 
In this equation, the unit vector, s(, is used so that the 
result is the normalized moment vector as defined in 
Eq. (9). The above equation gives the normalized  
moment vector referenced to the base coordinate system 
in terms of either end point of the leg. 
This completes the determination of the leg lengths, 
directions, and moments referenced to the base  
coordinate system. Before we go on to the determination 
of these quantities referenced to the platform  
coordinate system, it should be noted that the direction, s(, 
from Eq. (13) and the normalized moment, M(, from 
Eq. (14) can be combined using Eq. (10) to form the 
normalized Plucker coordinates, U(, of the leg  
referenced to the base coordinate system. 
The equation for the leg vector referenced to the 
platform coordinate system can be written using a  
derivation that is parallel to the derivation used for the leg 
vector equation referenced to the base coordinate 
system: 
'SI- = 'P,-*B„ 
'B, = T + (B, R). 
If we eliminate''B,, 
"S, ='P,-- T - (B, R). (15) 
Fichter 169 
Fig. 5. The front and right 
side view of the configuration 
discussed in the first  
example. The coordinate system in 
the base is labeled with 
uppercase letters and the 
coordinate system in the 
platform is labeled with 
lowercase letters. 
Alternatively, since S, is a line vector, it may be  
transformed to the platform coordinate system using the 
orientation relationship R. 
"S, = S, R. 
(16) 
The equivalence of Eqs. (15) and (16) can be verified 
as follows: substitute for PT in Eq. (15) using Eq. (4) 
and collect terms: 
"S—'P. + KT-BJR]. 
Use the identity RT R, factor out R, and rearrange: 
"S^T + WR^-BJR. 
From Eq. (11), the factor in brackets is equal to S(. 
This verifies the equivalence of Eqs. (15) and (16). 
Since the leg vector is the same vector no matter 
what coordinate system it is referenced fo, the length 
of the leg, o(, in either coordinate system must be the 
same: 
a, = rs/i=^s^s; = ^s7s7. 
(17) 
The identity of ot in Eqs. (12) and (17) can be verified 
by substituting Eq. (16) into the far right side of Eq. (17). 
The direction of the leg referenced to the platform 
coordinate system, ps(, is the unit vector along PS(: 
"s( = —- = s, R. 
<7, 
(18) 
The normalized moment of the leg vector about the 
origin of the platform coordinate system, ''M,, can be 
found by substituting into Eq. (6): 
"M, = "P, X "s, = [pT + (B, R)] X "s,. 
(19) 
This equation is similar to Eq. (14) except that it gives 
the normalized moment vector of the leg vector about 
the origin of the platform coordinate system with the 
moment vector referenced to the platform coordinate 
system. 
As above, the normalized Plucker coordinates, PU(, 
of the leg are obtained by combining ps, from Eq. (18) 
< 
fM1 
'X 
X 
^JLx 
/P: 
B1 
and PM, from Eq. (19). These Plucker coordinates are 
referenced to the platform coordinate system. 
A relatively simple relationship exists between the 
two vectors M, and PM(. This relationship is derived 
here beginning with Eq. (19): 
^M/ = ["T + (B,R)]X^s/. 
Expand with Eqs. (4) and (18) and collect terms: 
^M/ = [(-T + B/)R]X(s/R), 
= [(B,--T)Xs,]R, 
= [(B,-Xs,)-(TXsl-)]R. 
Simplify this using Eq. (14) to obtain 
"M, = [M, - (T X s,)] R. (20) 
This completes the derivation of the equations for 
leg length, direction, and moment. Equations (12) and 
(17) with Eq. (11) and either Eqs. (15) or (16) answer 
the first question cited in the introduction; given the 
position and orientation of the platform, what are the 
necessary actuator coordinates? 
An example of how these equations are used follows 
(see Fig. 5). The coordinates of the end points of the 
one leg to be considered in this example are given below: 
B, = [9 6 2], 
"P, = [2 -3 -1]. 
The rotational and translational relationships between 
the two bodies are given below. The equations in this 
example are labeled with the general equation  
numbers primed. 
170 A Stewart Platform-Based Manipulator 
0 
1 
0 
4 
0 
0 
-1 
4 
0 
0 
-1 
7 
1 
0 
0 
7 
-1 
0 
0_ 
? 
-2], 
0" 
-1 
0_ 
-2] 
? 
"0 
1 
0 
0 
0 
-1 
-l" 
0 
0 
0') 
(2') 
(3') 
(4') 
R = 
T = [ 
PR = 
pj = -[ 4 
= [-7 -2 4]. 
The vector along the leg in the base coordinate system 
and in the platform coordinate system is determined 
as follows: 
The unit vectors in the base and the platform  
coordinate systems are determined from Eqs. (13) and (18): 
s,= —[-4 3 -1] = [—0.78 0.59 -0.20], 
(13') 
5.1 
"s, = —[3 1 4] = [0.59 0.20 0.78]. (18') 
The moment of the leg about the origin of the base 
coordinate system may be calculated using either of 
the two parts of Eq. (14): 
S, = [2 -3 -1] 
0 1 0 
0 0-1 
-10 0 
+ [4 7 -2]-[9 6 2], (IT) 
S, = [-4 3 -1], 
PS, = [2 -3 -l] + ([4 7 -2] 
-[9 6 2]) 
0 0 
1 0 
_0 -1 
"S, = [3 1 4], 
"S, = [-4 3 -1] 
= [3 1 4]. 
0 0-1 
1 0 0 
_0 -1 0_ 
-1 
0 
0 
(15') 
(16') 
The last equation is a verification of the results of Eq. 
(15'). The length of the leg can be found by using 
either Eq. (12)orEq. (17). 
oY = V(-4)2 + 32 + (-l)2 = 5.1 (12') 
<t, = V32+ 12 + 42 = 5.1 (17') 
M, = [9 6 2] X [-0.78 0.59 
M, = [-2.38 0.24 9.99]. 
0.20]. 
(14A') 
M,= [2 -3 -1] 
0 1 0 
0 0-1 
-10 0 
+ [4 7 -2] fx [-0.78 0.59 -0.20] (14B') 
= [5 9 l]X[-0.78 0.59 -0.20], 
M, = [-2.39 0.22 9.97]. 
The moment vectors calculated in the two parts of Eq. 
(14') differ slightly because of round-off error. The 
moment of the leg about the origin of the platform  
coordinate system may be calculated using either of the 
two parts of Eq. (19) (only the first part of Eq. (19) 
will be presented in this example). 
"M, = [2 -3 -1]X[0.59 0.20 0.78], 
'M, = [-2.14 -2.15 2.17]. 
This result can be verified by using Eq. (20): 
"M, = {[-2.38 0.24 9.99]-([4 7 -2] 
0 0-1 
X[-0.78 0.59 -0.20])) 
(19A') 
1 0 
0 -1 
(20') 
"M, = [-2.12 -2.17 2.16]. 
This completes the examples of the use of these  
equations. 
Fichter 171 
Fig. 6. The ISA of a body is 
shown with the velocity, V, 
along the ISA; the angular 
velocity, co, about the ISA; 
the unit vector, s, along the 
ISA; and the moment, M, of 
the ISA about the origin. A 
point, Q, in the body defined 
by vector Q is related to the 
ISA bv the vector D 
2.2. Determining the Components of Leg 
Velocity 
The components of the velocity of a leg are the rate of 
change of length of the leg vector and the rate of 
change of the direction of the vector. These are  
components of the vector rate of change of the leg vector. 
The vector rate of change will be determined using 
screw theory. It can be verified that any motion of a 
body in three-dimensional space is a screwing motion, 
as described by Hunt (1978). At every instant during 
the motion of a body in space, there is an  
instantaneous screw axis (ISA), a unique line that the body is 
rotating about and translating along. In the general 
case, when the body is both rotating and translating, 
the angular velocity vector for the body and the linear 
velocity vector for a point in the body are parallel if, 
and only if, the point lies on the ISA. The pitch, h, of 
the ISA is the ratio of the linear velocity, V, of any 
point on the ISA to the angular velocity of the body, co. 
V = hco. 
(21) 
If there is no linear velocity, the pitch is zero; and if 
there is no angular velocity, the pitch is infinite. 
If the Pliicker coordinates, or vectors s and M, of 
the ISA are known along with any two of the three 
quantities h, V, and co, then the velocity of any point 
in the moving body can be found by using the  
following equation. (Vectors s and M referred to here are 
not related to any of the legs, but describe the ISA of 
the platform.) 
Q = V + wXD. 
These vectors are shown in Fig. 6. The vector D  
originates at the head of the vector labeled s X M and  
terminates at point Q. Vector D is not necessarily  
perpendicular to the ISA; it is eliminated below: 
Q = V + wX[Q-(sXM)]. 
(22) 
This equation is used to find the velocity of point 
PP, referenced to the base coordinate system by  
replacing vector Q with point P(, as in Eq. (11). 
P, = V + o> X [T + ("P.-R7") - (s X M)]. 
X, 
Since the other end of the leg is fixed relative to the 
base coordinate system, this is the equation for the 
vector velocity of the leg vector referenced to the base 
coordinate system. 
S, = V + o> X [T + ("P,^7") - (s X M)]. (23) 
Now this vector leg velocity can be broken into its 
components. Figure 7 shows the relationship between 
the leg vector, S, and the leg velocity vector, S; it also 
shows the components of the leg velocity vector, 
which are given algebraically below: 
d, = S, • s,-. 
(24) 
The equation gives the magnitude of the rate of change 
of length of the leg. To determine the vector rate of 
change of direction of the leg, s(, the vector rate of 
change of the length of the leg is required; this is just 
(JjSi. 
s, = S( 
ff.-s,- 
(25) 
Note that s, is not a unit vector. The angular velocity of 
the leg, A,, has the magnitude equal to the length of 
s, divided by the length of the leg and the direction of 
the cross-product of s, and s(. It is given by the  
following equation: 
172 A Stewart Platform-Based Manipulator 
Fig. 7. The vector rate of 
change, S, of vector S is 
shown along with the  
components ofS in the direction of 
S and perpendicular to S. 
A, = — (s, X s,). 
(26) 
The following equations give the same results as 
Eqs. (23)-(26), but with reference to the platform  
coordinate system. 
"S, -pV + "(yX ["P, - (ps X "M)]. 
(27) 
The leg velocity vector referenced to the platform 
coordinate system can also be written directly in terms 
of the leg velocity vector referenced to the base  
coordinate system and the rotation transformation between 
the two coordinate systems. 
'S, = S,R. 
(28) 
The verification of the identity of Eqs. (27) and (28) 
follows. Begin by transforming the free vectors in Eq. 
(27). 
"S, = (VR) + (coR) X ["P, - ((sR) 
X [(M - [T X S])R]}] 
The second term in the curly braces comes from Eq. 
(20). The terms in the braces can be simplified as  
follows. 
(sR)X[(M-[TXs])R] 
{sX(M-[TXs])}R 
{(sXM)-(sX[TXs])}R 
{(sXM)-[(s-s)T] + [(s-T)s]}R 
Since s is a unit vector, the second term inside the 
braces in the factor above is — T. Substitute this factor 
into the equation above and factor out R. 
PS, = {\ +co X[T + (pPiRT) 
-(sXM)-{(s-T)s)])R 
The last term in the square brackets will disappear 
since it is parallel to the angular velocity, co, (Fig. 6), 
leaving the factor in the braces equal to S, from Eq. (23). 
The magnitude of the rate of change of leg length 
referenced to the platform coordinate system is given 
below: 
By substituting Eqs. (28) and (18) into the far right 
side of Eq. (29), it can be verified that the rate of 
change of the leg length referenced to the platform 
coordinate system is the same as the rate of change of 
leg length referenced to the base coordinate system. 
The vector rate of change of direction, ''s,, and the 
angular velocity, ^A,-, of the leg referenced to the 
platform coordinate system can either be found in a 
manner parallel to Eqs. (25) and (26) or by 
transformation of these quantities referenced to the 
base coordinate system. Both definitions are given 
below: 
/'sl- = /'Sl--<7l-/'sl- = sl-R, 
"A, = — ("sl-X"s/) = Al-R. 
(30) 
(31) 
The above equations give the components of the leg 
velocity in terms of the ISA, the linear velocity, V, of 
the body in the direction of the ISA, and the angular 
velocity, co, of the body. If these parameters are not 
known, then the components of the leg velocity can 
still be determined if the angular velocity, co, of the 
body and the linear velocity, V, of some point, Q, in 
the body are known. 
Consider a point, Q, not on the ISA; its linear  
velocity is composed of two components, one parallel to 
the ISA and one perpendicular to the ISA, as shown 
in Fig. 8A. The first component is the linear velocity of 
the body along the ISA, V, given by the following 
equation: 
<7,- = l'S.--psl- = 'Sl-l'sr 
(29) 
„ V • co co V • co 
V = = CO, 
\co\ \co\ co • co 
(32) 
Fichter 173 
Fig. 8. A body is moving 
with angular velocity w, and 
point Q in the body is  
moving with linear velocity V. A. 
The components of\' in the 
direction of a) and  
perpendicular to o) are shown. B. 
The shortest vector from the 
ISA to point Q is shown. 
(jJA 
v 
V 
N 
(a) 
(b) 
where 
\0)\=J< 
CO • CO. 
Now the linear velocity along the ISA, the angular 
velocity about the ISA, and the direction of the ISA 
are known. Only a point on the ISA needs to be found 
to determine the moment, M, of the ISA about the 
origin. The second component of the linear velocity of 
Q, N in Figure 8A, is related to the angular velocity of 
the body and to the distance from the ISA to the 
point, Q, by the equation below (Fig. 8B): 
N = ©XD. 
(33) 
The vector D goes from the ISA to point Q and is 
perpendicular to the ISA, as shown in Figure 8B. 
Hence, by determining D, a point on the ISA will be 
found. In Figure 8 A, D points out of the paper and N, 
co, and D are mutually perpendicular. The unit vector 
in the direction of D is found as follows: 
_5. = J^v — 
JDJ_|N| Icof 
The vector D is found by rearranging this equation: 
D = 
N||ft>| 
NXo>. 
From Eq. (33), the definition of the cross-product and 
the fact that co and D are perpendicular the following 
equation can be written. 
|N| = |a>||D|. 
Eliminate the magnitudes of N and D from the above 
equations. 
NXw 
D = 
D = 
\(O\\C0\ ' 
NXft) 
CO ' CO ' 
(34) 
Another relationship involving N results from Figure 
8A. 
N = V - V. (35) 
Equation (35) is substituted into Eq. (34) to get an 
equation for D in terms of known quantities. 
D = 
(V'-V)Xw 
co • co 
This equation is simplified. 
(V'X(y)-(VX(y) 
D = 
CO ' CO 
Since V and co are parallel, the second term on the 
right vanishes. 
D = 
V'Xftj 
CO ' CO 
(36) 
Now equations for the s and M vectors can be written 
co 
s = 
GO 
M = (Q - D) X s. 
(37) 
(38) 
This completes the deiermination of the ISA and V 
from the angular velocity of the body and the linear 
velocity of an arbitrary point in the body. These equa- 
174 A Stewart Platform-Based Manipulator 
Fig. 9. A. The platform is 
translating along and  
rotating about the ISA. The  
moment shown is the moment of 
the ISA about the origin of 
the base coordinate system. 
B. The scale is expanded by 
a factor of five to show the 
change in the vector from B, 
to P | as the platform moves 
along and about the ISA. 
tions are independent of a coordinate system. The ISA 
and V found are referenced to the same coordinate 
system that the V and a> are referenced to. Equations 
(24) and (29) with Eq. (23) and either Eqs. (27) or (28) 
answer the second question cited in the introduction; 
given the position, orientation, and velocity of the 
platform, what are the necessary actuator velocities? 
Here is an example to illustrate the use of the above 
equations. This example is an extension of the one 
used above. The angular velocity, a>, of the platform is 
[0 0 1 ] radians per second and the linear velocity, 
V, of the point in the platform that is currently at 
[3 5 4] in the base coordinate system is [0 0 3] 
units per second. The velocity, V, along the ISA and 
the vector, D, from the ISA to the point are calculated 
as follows. Since the given linear velocity is parallel 
with the given angular velocity, the point for which the 
linear velocity is given must be on the ISA as verified 
below. 
v^[0 0 3]-[0 0 1] 
V [0 0 l]-[0 0 l]lU J' 
V = [0 0 3] 
[0 0 3]X[0 0 1] 
[0 0 1] • [0 0 1] 
(32') 
(36') 
The s and M parts of the Plucker coordinate vector 
for the ISA are calculated as follows: 
s = j[0 0 l] = [0 0 1], (37') 
M = [3 5 4]X[0 0 1] = [5 -3 0]. (38') 
Figure 9A shows the configuration. Next, the vector 
rate of change is calculated. 
s, 
= [0 
X < 
0 3] + [0 0 
[2 -3 -1] 
1] 
0 1 
0 0 
-1 0 
0 
-1 
0 
(23') 
+ [4 7 -2]-[0 0 1]X[5 -3 0] 
S, = [-4 2 3]. 
(a) 
(b) 
The rate of change of length of the leg is determined 
below: 
d, = [-4 2 3]-[-0.78 0.59 -0.20], (24') 
<j, = 3.70 units/second. 
The current position of point P, is [5 9 1] in the 
base coordinate system. If the velocity, S,, above is 
continued for 0.1 seconds, the position of P, would be 
[4.6 9.2 1.3] and the change in length of the leg 
would be given by the following calculation: 
V(4.6 - 9)2 + (9.2 - 6)2 + (1.3 - 2)2 -5.1= 0.39. 
Fichter 175 
Fig. 10. The nine wrenches 
acting on the platform. 
This checks, within round-ofF error, with the value of 
ai arrived at above. 
The rate of change of the direction of the leg vector 
is determined below: 
s, = [-4 2 3]-(3.70)[-0.78 0.59 -0.20], (25') 
s, = [— 1.1 1 -0.18 3.74], 
A, =-^-([-0.78 0.59 -0.20] X [- 1.11 0.18 3.74]), (26') 
A, = [0.43 0.62 -0.16]. 
Figure 9B shows an enlargement of the original leg 
vector and the leg vector after 0.1 seconds of the  
velocity in Eq. (23')- The figure also shows the A, vector. 
This completes the development of the kinematic 
equations for the general Stewart Platform. 
3. Dynamics of the General Stewart Platform 
The reason for examining the dynamics of a  
manipulator is to determine the force or torque required of 
the actuators to balance the inertia forces and any 
forces applied to the manipulator by the external 
world. The dynamic analysis presented here is based 
on screw theory as presented by Hunt (1978). Hunt 
develops the concept of a wrench consisting of a force 
acting along some line and a couple acting about the 
same line. The force and the couple are related by the 
following equation, where h' is the pitch of the wrench 
and the magnitude of the force, j\ is the intensity of 
the wrench. 
C = h'¥. (39) 
Figure 10 is a free body diagram of the platform. 
There are nine wrenches acting on the platform; six are 
exerted by the legs, one by the gravity field, one by the 
inertia load, and the last is exerted by the external 
world. The wrench exerted by the gravity field has 
pitch equal to zero (there is no couple) since the field 
is uniform. This paper will assume that the wrenches 
exerted by the legs also have zero pitch, which implies 
that screw joints are not used in the legs. 
To ease the development of the dynamic equations, 
assume that the legs are massless. The sum of the force 
parts of the wrenches acting on the platform must 
equal zero. 
6 
"F, + PFG + PFE + J) "F, = 0. 
/=] 
The inertia force on the platform may be replaced by 
minus the mass times the acceleration, and the gravity 
force may be replaced by the acceleration due to the 
gravity, pg, times the mass. 
6 
PFE + 2 PF, = w'a - rnpg. 
If the external force is moved to the right side of the 
equation, the left side can be written as a matrix product 
ps*fT=m(pa-pg)-pFE, (40) 
where ps is the matrix of unit vectors along the legs in 
the platform coordinate system and f is a vector made 
up of the intensities of the wrenches exerted by the 
legs. This equation can be expanded. 
176 A Stewart PI at form-Based Manipulator 
~pslx ps2x . 
PSXy "S2y . 
|_%z PS2z ¦ 
. '5 
. PS 
. PS 
-1 
6jc 
6y 
6z J 
r/,i 
fi 
h 
h 
fs 
UJ 
m{Pax-Pgx)-PFEx 
m{pay-Pgy)-pFEy 
lm(Paz-Pgz)-pFEz_\ 
(41) 
A similar development is done for the moment 
balance equation. 
i-l 
PM*fr = pC/-pC£, 
(42) 
where PM* is the matrix of moment vectors about the 
origin of the platform coordinate system. The sign of 
pCf results from the sign convention used here; this 
term can be expanded as follows: 
pC, = -(pI "co7)- 
0 
coz 
-COy 
-coz 
0 
cox 
COy 
-co 
0 
npcoT. 
pMlx *>Mlx 
PMXy "M2y 
pMlz "M2z 
PM6 
PM{ 
pM, 
6y 
6z J 
fi 
fl 
h 
u 
h 
u. 
^Ix ^>Ex 
—pC, — pCr- 
^ly ^Ey 
(43) 
— PC — PCr- 
^/Z ^EZ _ 
Equations (40) and (42) can be combined into a single 
equation by using the Plucker coordinates of the leg 
vectors. 
*n(pax-pgx)-pFEx' 
"UF = 
m(pay - 
m(paz — 
—pC 
— PC 
~PC,z 
Pgy)-PFEy 
Pg;)-PFEz 
-pcEx 
— PC 
^Ey 
— PCr- 
^Ez 
(44) 
All terms on the right side of Eq. (44) are known, as 
is the matrix of Plucker coordinates. The forces  
exerted by the legs can be solved for by inverting the 
6X6 matrix of Plucker coordinates. An example of 
the use of this equation will be given later in this paper. 
This solution for the forces exerted by the legs has 
assumed massless legs and has also assumed that the 
legs exert pure forces. Relaxation of these limits will be 
discussed in a future publication. Equation (44) is a 
partial answer to the third question cited in the  
introduction; given the position, orientation, and external 
force and torque on the platform, what are the  
necessary actuator forces? 
4. Singular Positions of the Manipulator 
Every mechanism has singular positions in which the 
general equations for the motion of the mechanism do 
not hold. In series-connected manipulators, the  
singular positions result in the loss of one or more degrees 
of freedom. In parallel-connection manipulators, the 
singular positions result in the gain of one or more 
degrees of freedom. 
The singular positions of the Stewart Platform are 
determined from a screw system analysis, as described 
by Hunt (1978). The platform is kinematically  
constrained by six wrenches exerted by the six legs. As 
indicated above, the discussion in this paper will be 
limited to mechanisms in which the legs exert pure 
forces. To successfully constrain the platform, these six 
forces must act along lines that are linearly  
independent. When the six lines of action of the forces are 
linearly dependent, the platform is in a singular  
position and gains one or more degrees of freedom. 
The search for singular positions has thus been re- 
Fichter 177 
duced to the search for positions in which the six leg 
vectors are not linearly independent. This condition 
can be tested for by checking for singularities of the 
matrix of the Plucker coordinates, U, of the six legs. If 
the determinant of this matrix is zero, the manipulator 
is in a singular position. 
The general solution to this problem is beyond the 
scope of this paper. Particular solutions to the singular 
position problem for the practical versions of the  
manipulator discussed later in this paper are presented 
below. 
In a real manipulator, the results of this analysis are 
complicated by the other three wrenches acting on the 
platform and by the bearing clearances at the joints. 
This provides a partial answer to the fourth question 
cited in the introduction — Is the manipulator singular 
for a particular position and orientation of the platform? 
Fig. 11. Two views of the 
most recent Stewart Platform 
built at Oregon State  
University. 
5. Design of a Practical Stewart Platform 
Manipulator 
The equations derived above are for general positions 
of the ends of the legs in the base and the platform. 
The construction of a real machine requires that  
practical constraints be placed on this general case. Such a 
practical machine, which has actually been built, is 
described in the following paragraphs. The design aids 
and design procedures used in the construction of this 
machine are also discussed. Figure 11 shows some 
photographs of the most recent Stewart Platform built 
at Oregon State University. 
The ends of the legs in the base are arranged in a 
plane, as are the ends of the legs in the platform. The 
six points in each of these planes are arranged in semi- 
regular hexagons, as shown in Fig. 12. If regular  
hexagons are used in both base and platform, the equations 
derived above do not hold; screw theory can be used 
to verify this fact. The planes in which these hexagons 
lie are the z = 0 planes in the base and platform  
coordinate systems. The vector representations of the six 
points in the base can now be written as follows: (Note 
that in the following equations the terms in square 
brackets are the components of vectors.) 
/ 
$> 
where 
™b\ 
^Bi ~ 
Ada 
<f>B, 
2 
3 
2 
3 
n-<f>B, 
7l + (f)B, 
(§*+*») 
(46) 
¦Ad*. 
(I*-**) 
^i=rB[cABisABi0], 
(45) 
lB6 
3 
~4>B 
4>b), 
178 A Stewart Platform-Based Manipulator 
Fig. 12. Simplified Stewart 
Platform. A. The six points 
in the base. B. The six points 
in the platform. 
In the above equation, the c and s prefixes of the angles 
stand for cosine and sine respectively. Vector  
representations of the six points in the platform can be 
written in a similar way. 
*P, = r,[a4„s<4„0], (47) 
where 
(f)p 
2 A 
-n + (f>p 
-(!*+*,)- 
-(!- 
~4>P 
4>p) = 
K 
'I' 
n 
= 3' 
--n, 
= n, 
n 
n 
h 
l . 
• 
(b) 
This mechanism is further simplified by setting the 
angle <f)P to — radians as on the right above. As Fig. 13 
shows, this makes the points in the platform coincide 
in pairs. 
5.1. Leg Vectors and Leg Moments 
This arrangement of points allows a certain amount of 
simplification in the leg vector and leg moment  
equations. The leg vector Eq. (11) can be rewritten as  
follows as three component scalar equations: 
Su = rp(ctx cAPi + fix sAPi) +Tx-rB cABi, 
Siy=rp(ay cAPi + py sAPl)+Ty-rB cAB„ (49) 
Siz = rp(az cAPi + pz sAPl) + Tz. 
The leg moment Eq. (14) can be rewritten as follows: 
M,= raM„ sABi 0]X-[Stx Sly Siz], 
"i 
M, = ^([cABl sABl 0]X[Six Siy S,Z]\ 
<*i 
Fichter 179 
Fig. 13. The kinematic  
arrangement of the simplified 
Stewart Platform with  
triangular platform is shown in 
top. front, right side, and 
pictorial views. 
P34 PI2P5€ 
Vs%* 
%% ^6 % H *2 
M, = ^[(Siz sABl)(-Siz cABl) 
(Siy cABi — bix sABi)\. 
This equation can be expanded into three scalar  
equations as follows: 
T *w4 
Mix = -~-^{rp(az cApl + /]z sAPi)+Tz], 
pSix=rP cAPi + (Tx-rB cABl)ax 
+ (Ty - rB &ABi)ay + Tz az, 
pSiy = rP cAPi + (TX- rB cABi)px 
+ (Tz-rB sABl)py+Tz pz, 
pSiz = (Tx-rB cABi)yx 
+ (Ty-rB sAJyy+Tz yz. 
This equation is further expanded below: 
"Six = rP cAPi +TX ax+ Ty ay + Tz az 
- r^(xx cABi + ay sABl), 
"Siy=rP cAPi+Tx px+Ty Py+Tz fiz 
-r£fix cABi + fly sABl), 
"Su =TX yx+ Ty yy + Tz yz- rg(yx cABl 
+ 7y ^Bi)- 
(51) 
Equation (19) for the leg moment is rewritten below. 
"MIX = ^^{TX yx+Ty yy+Tz yz 
-rg(yx cABi+yy sAB,)}, 
PMin = Zlr2d£L{Tx yx+Ty yy+Tz yz 
r^x cABi+yy sABi)}, 
rPcA 
PMi2='JL^1pl{Tx f)x+Ty py+Tz fi2 (52) 
-r^Px cABi + Py &ABl)} 
— 'p 
rP sA 
~{TX OLx+Ty ay+Tz az 
rg(ax cAB, + ay &ABl)). 
Miy = 
M, 
* Bl{rP{otz cAPl + pz sAPt)+Tz). 
(50) 
rB^i 
{rP(ay cAPi + p sAn) + T), 
rB &Abi 
{rP(ax cApi + px &APi) + Tx). 
The leg vector and leg moment equations referenced 
to the platform coordinate system also simplify.  
Equation (15) for the leg vector is rewritten below. 
5.2. Forces Exerted by Legs 
What are the forces in the legs in this simplified  
Stewart Platform? Take the simple example with no  
rotation and translation only in the z-direction to see how 
the general equations presented above work. This is 
the position illustrated in Fig. 13. 
1 0 0 
R= 0 1 0 
0 0 1 _ 
T = [ 0 0 Tz] 
180 A Stewart Platform-Based Manipulator 
With these values for rotation and translation, Eq. 
(51) for the leg vector and Eq. (52) for the leg moment 
simplify as follows: 
Six = rp cApi — rB cABi, 
^iy = rP $Api rB SABii 
PC = T 
°/z l z ¦> 
"Mix = -rP Tz sAPi, 
o 
PM, 
fp Tz cApj, 
a 
pMiz = — rB rP s(APi - ABi). 
Make the further assumptions that there is no external 
force, that the platform is not accelerating, and that 
the force due to gravity is a vector in the platform — z 
direction with unit magnitude. Then the leg force Eq. 
(44) is as follows: 
(rpCAPi - rBcABI) 
(rPsAPl - rBsABl) 
{rPcAP6 /'flC/iB6) 
(rpSAP6 rBsAB6) 
T, 
T, 
rPT,sA, 
rp I _C/i pi 
rBrPs(APi-ABl) 
rPT,sA. 
rPT,cA, 
crfc 
rBrpS{AP6 AB6) 
~ 
j\ 
k 
k 
k 
k 
k 
L J 
- 
0 
0 
-1 
0 
0 
0 
_ 
For example, let rP = 5, rB = 15, aB = 10°, and 
Tz = 20. The above equation becomes: 
0.52 
0.074 
0.85 
3.68 
2.12 
2.44 
0.32 
-0.42 
0.85 
3.68 
-2.12 
-2.44 
0.20 
-0.49 
0.85 
0 
4.25 
2.44 
0.20 
0.49 
0.85 
0 
4.25 
-2.44 
0.32 
0.42 
0.85 
-3.68 
-2.12 
2.44 
-0.52 " 
-0.074 
0.85 
-3.68 
-2.12 
-2.44 
"/¦" 
k 
k 
k 
k 
-A. 
" 0 
0 
-1 
0 
0 
0 
When this equation is solved for/,-/6, each of the leg 
forces is found to be 0.196. They must be all the same 
because of symmetry. This is the correct value since 
the vertical component of the force is 0.85 X 0.196, 
which multiplied by 6 equals 1. 
5.3. Stewart Platform Leg Mechanism 
Up to this point, the Stewart Platform has been  
considered to be two bodies connected by six legs with 
each leg connected to each body by a ball-and-socket 
joint. Figure 13 shows the manipulator now being 
considered with six distinct points in the base and the 
six points in the platform coinciding in pairs. Notice 
that there are three triangles supporting the platform, 
BlB2Pl2, BiB4PM, and B5B6P56. In each triangle the 
point Pjj can lie anywhere in the plane of the  
supporting triangle (within the mechanical limits). Each  
triangle can rotate about the line BtBj, allowing each point 
Pjj to be positioned anywhere in space. 
Since the points P{j move in a plane, any mechanism 
that moves a point in a plane can be substituted for 
the triangle. Figure 14 shows some possibilities  
including the present one; the controlled variables are all 
labeled. With each of these possibilities except for the 
present one, there is the mechanical disadvantage of 
depending on bending moments for support. With the 
present arrangement, the platform load is supported 
by tension or compression of the legs. 
A second implication of this view of the mechanism 
Fichter 181 
Fig. 14. Four mechanisms 
that position a point in a 
plane. A. The one used in the 
Stewart Platform. 
Fig. 15. The platform of a 
simplified Stewart Platform 
has the same motion as it 
would if the base of the 
mechanism were a triangle 
produced by extending the 
long sides of the semiregular 
hexagonal base. 
wrr^k M 
7777T 
(b) 
(d) 
is illustrated in Fig. 15, where the lines BtBj have 
been extended to their intersections at points Bmn. If 
the original supporting triangles were replaced with 
B6lB2iP 12, and so forth, the motion of the platform 
would not change since the points Pu that define  
platform position and orientation still move in the same 
plane rotating about the same line in the base.  
However, the lengths, velocities, and forces required of the 
actuators would change. 
The Stewart Platform manipulators built at Oregon 
State University have all used screw jacks driven by 
electric motors as leg actuators. This design has the 
advantage of being light and easy to control. Velocity 
and position control can be done using shaft encoders 
and tachometers. Friction can be minimized in a 
screw drive by using a ball screw, and the backlash in 
the ball screw can be eliminated by using double nuts 
preloaded with spring washers. It was noted above 
that, in general, using screw joints in the legs means 
that each leg will apply a couple to the platform. This 
is not true when adjacent legs are connected together 
to form triangles. In this case, each leg in a connected 
part counteracts the couple exerted by the other leg in 
the pair. The platform is effectively supported by six 
pure forces. 
The ends of the legs should be mounted on gimbals 
(Hooke joints), not on ball-and-socket joints. If it is 
designed properly, a gimbal gives a much greater range 
of motion than a ball-and-socket joint. Figure 16 
shows photographs of the base and platform gimbals 
on the last Stewart Platform built at Oregon State 
University. The platform gimbal is doubled to make 
the platform ends of two adjacent legs coincident. The 
platform gimbal has a third axis perpendicular to the 
platform plane, which makes it equivalent to a double 
182 A Stewart Platform-Based Manipulator 
Fig. 16. Some views of the 
joints at the ends of the legs 
of the most recent Stewart 
Platform built at Oregon 
State University. A. Two 
views of the gimbal joint at 
the base. B. Two views of the 
gimbal joint at the platform. 
The gimbal joint at the 
platform consists of a double 
Hooke joint and a pivot 
perpendicular to the platform 
plane. 
ball joint. The base gimbal has the first revolute axis 
inclined to the base plate to increase the useful range of 
motion of the joint. 
Figure 17 illustrates one of the leg triangles. The leg 
pivot at the base, at the intersection of the two  
revolute axes of the gimbal, is near the average center of 
mass of the leg/motor combination. The leg was  
designed in this way to minimize the bending of the leg 
due to its own weight. 
5.4. Determining Range of Motion 
A simulation of the Stewart Platform has been written 
to investigate some of its kinematics. The limits used 
to find the range of motion of the platform in this 
simulation are the maximum and minimum lengths 
of the legs and a limit on how close the platform  
hexagon is allowed to come to the base plane. No check is 
included for singular positions of the manipulator. 
Fichter 183 
Fig. 17. The leg triangle of 
the most recent Stewart 
Platform built at Oregon 
State University. 
platform bearing block 
platform gimbal 
base \ 
gimbal^s^ \base bearing block 
AcoupHng 
motor 
shaft encoder 
One of the two outputs of the simulation is a plot of 
a cross section of the work envelope of the  
manipulator. These plots are useful for developing an  
understanding of the size and shape of the work envelope. 
To make one of these plots, any four of the six  
parameters, a, >', z, roll, pitch, yaw, of the motion of the 
platform are held constant while the other two vary. 
The most useful results are obtained when roll, pitch, 
yaw, and one of the others are held constant; by doing 
this front, side, and top views of the work envelope 
can be drawn. The simulation has the capability of 
plotting multiple cross sections on parallel cutting 
planes, thus producing a contour map of the work  
envelope. Some examples of this output are shown in 
Fig. 18. 
After the plane to work in has been chosen, the 
simulation works by finding a point on the boundary 
of the work envelope and then following the boundary. 
The method of following the boundary is a variation 
on the method described by Mason (1956) and Cor- 
dray(!957). 
The other output of the simulation is the extremes 
of movement of each one of the joints of any one of 
the six legs. For any position of the platform, the  
position and orientation of the final joint in each leg may 
be found by a simple transformation. The values for 
each of the joint variables for a leg are then determined 
by applying the conventional series manipulator  
solution. This simulation output has been very useful in 
designing and orienting joints. For instance, the depth 
of the yoke on the base gimbal and the angle at which 
the base gimbal is set were determined in this way. 
Another example is the curve in the yokes for the  
platform gimbal. 
This simulation allows the designer to first choose a 
range of motion for the platform from a catalog or an 
interactive run of the simulation. The results of this 
first part of the simulation are size and shape of  
platform and base planes. Then the joint range of motion 
part of the simulation is run to facilitate joint sizing 
and orientation. 
5.5. Singular Positions 
When experimenting with a model Stewart Platform 
manipulator, it is not difficult to find two apparently 
different varieties of singular position as illustrated in 
Figs. 19 and 20. In Fig. 19, all three points on the 
platform and the points in the base at the other two 
corners of one of the supporting triangles lie in a plane. 
The six leg vectors all intersect one line, line P$(,Pl2 in 
Fig. 19, a configuration that Hunt (1978) has shown 
to be a special case always resulting in linear  
dependence of the six leg vectors. The degree of freedom 
gained is a pure rotation about the line that all six leg 
vectors intersect. 
This singular position of the mechanism is reached 
by a rotation about the y-axis. When the platform is a 
triangle, the angle of this rotation can be obtained 
from the geometry, as shown in Fig. 21. The equation 
follows: 
Ry = arctan — 
rBcA 
B1 
In this equation, the rotation about the r-axis  
depends only on the translation in the x and z directions. 
184 A Stewart Platform-Based Manipulator 
Fig. 18. Three sample plots The other parameters are as Platform short side = 0; 
of the work envelope pro- follows. A. Platform short 
duced by the simulation of side = 0.75; platform long 
the Stewart Platform. For side = 10; base short 
each of the three samples, the side =4.1; base long 
rotation, R, is the identity. side = 26; plane: x = 0. B. 
platform long side = 6; base 
short side= 4.1; base long 
side — 40; plane: y= 0. C. 
Platform short side = 0.75; 
platform long side = 10; 
base short side —4.1; base 
long side = 33; plane: 
z = 35, 38, 41. 
40.0011 
¦ II 
¦ ¦¦ 
¦ ¦¦ 
¦ ¦¦ 
!¦¦ 
30.00 ¦ 
¦ ¦¦ 
¦ ¦ 
-a£o 
A 
-zLao -lie 
¦ ¦¦ ¦ 
¦ ¦ ¦ 
¦ ¦¦ 
¦ ¦ 
¦ ¦ 
¦ ¦ 
¦ ¦ 
¦¦¦¦ ¦¦ 
¦ ¦¦¦ 
¦ n* 
1*4.40 
2^-BO Si 00 
Y-AXIS 
!§7J» 
¦ ¦ 
¦ ¦ ¦ 
¦ ¦ 
¦ ¦ 
¦ ¦ 
¦ ¦ 30.00 
urn 9 
¦ ¦¦¦ < 
¦ ¦ ¦,!, 
¦ ¦ ¦ 
¦ ¦¦ 
¦ B 
-aitoo -zLaa -uLa 
B 
¦^j 
Platform 
Short side = 0.75 
Long 9ide = 10 
Base 
Short 9ide =4.1 
Long 9ide - 26 
x - 0 plane 
¦ ¦ 
¦ ¦ 
¦ ¦¦ 
¦ ¦ 
¦ ¦ 
¦ ¦ 
¦ ¦ 
¦ ¦¦ 
¦ ¦¦ 
¦ ¦ ¦ 
¦ ¦ 
¦ ¦ 
as 
Platform 
Short side = 0 
Long side = 6 
Base 
Short side =4.1 
Long side = 40 
y = 0 plane 
liflo 
StijJO 30*. 00 
X-AXIfl 
Fichter 185 
..:" 
11 
11 
-g^,3o -iAi?<£ """i-^.i 
i^rffll: 
"ti ¦:. 
=i \ i. 
4-oo m 
¦ ¦ 
»¦¦¦ 
-*r 
iii ¦ 
mi ¦ 
urn ¦¦¦ 
.¦¦:¦"" 
zLoQ 
"SLoo 
Platform 
Short side = 0.75 
Long side = 10 
Base 
Short side =4.1 
Long side = 33 
z = 35, 38, 41 planes 
The y-translation is arbitrary, and the rotation of the 
platform about the platform z-axis is also arbitrary. 
Changes in these two parameters leave the six leg  
vectors intersecting the same line. 
The equation above specifies a rotation about the 
y-axis to reach this singular position. From symmetry, 
there are two other lines that can be rotated about to 
reach similar singular positions. These require some 
combination of rotations about the x-axis and the 
y-axis. 
The degree of freedom gained in the singular  
position illustrated in Fig. 20 is a screw motion of the 
platform about the platform z-axis. Examine the 6 X 6 
matrix of Plucker coordinates of the leg lines to  
determine the characteristics of this singularity. The  
rotation and translation are given below: 
R = 
cRz -sRz 0 
sRz cRz 0 
0 0 1 
T = [ Tx Ty Tz]. 
The unnormalized Plucker coordinates are written. 
Six = rP(cRzcAPi - sRzsAPi) + TX- rBcABi, 
Siy = rP(sRzcAPi - cRzsAPi) + Ty - rBsABi, 
*\r = ' zi 
M'iX=rBTzsABi, 
M'iy = -rBTzcABi, 
M\z = rBcABi{rP(sRzcAPi + cRzsAPi) + Ty) 
- rBsABi{rP(cRzcAPi - sRzsAPi) + Tz). 
These equations are simplified as follows: 
Su = rPc(APi + Rz) +TX- rBcABi, 
Siy = rPs(APi + Rz) + I y — rBsABi, 
*\r ~ * zi 
M'ix=rBTzsABi, 
M'ly = -rBTzcABi, 
M'iz = rBrPs(APi - ABi + Rz) + rBTycABi - rBTxsABi. 
These six equations each form a row of the matrix as i 
varies from 1 to 6. Since the third row of the matrix is 
constant, another constant row will make the determi- 
186 A Stewart Platform-Based Manipulator 
Fig. 19. The top, front, and 
right side views and a  
pictorial view of the Stewart 
Platform in a singular  
position. In this position, the 
platform has gained an extra 
degree of freedom, which is a 
pure rotation about line 
Sbr\2- 
Fig. 20. The top, front, and 
right side views and a  
pictorial view of the Stewart 
Platform in a singular  
position. In this position, the 
platform has gained an extra 
degree of freedom, which is a 
screwing motion about the 
platform z-axis. 
% Bj 
^2%6 
9*03 %% 
B3 Bg ^83 BjBg 
P34 ^56 
h** 
*Z*Z 
nant zero. The last row is replaced with the following 
linear combination of rows without changing the 
value of the determinant: 
T T 
Substitute for M'ix, M'iy, and M'iz from the above 
equations and simplify. 
rBrP{s(APi - ABi)cRz + c(APi - ABi)sRz). 
What are the values of APi — ABi as /' varies from 1 to 6? 
APi 
%7T — (})P 
%7T + (f)P 
-(%7T + 0P) 
-<pp 
Abi 
4>B 
%7T — <pB 
%7T + <pB 
-(%7T + 0J,) 
-(%K-0,) 
~4>B 
¦A pi ABi 
4>P~<t>B 
-{<pP-<pB) 
<f>P~<f>B 
-((f>p-<f)B) 
<pp-<pB 
-(cf)P-4)B) 
The factor c(APi — ABi) is constant for all six values of 
i, but the factor s(APi — ABi) is not constant. Thus, the 
last row of the matrix as modified is constant if, and 
K 71 
only if, Rz has the value + — or — —. This result does 
not make use of the restrictions imposed by having the 
platform a triangle; it is true for the semi-regular  
hexagon platform. 
According to this result, if the platform is positioned 
anywhere and rotated one quarter turn in either  
direction about the platform z-axis while maintaining its 
plane parallel to the base plane, then the manipulator 
is in a singular position. This is easy to verify by  
building a paper model, which can be done by making 
eight triangles of the appropriate shape and fastening 
them together with tape. The resulting model will 
move a small amount. This is an interesting  
verification of the usefulness of screw theory since the  
common wisdom says that closed forms built only of  
triangles are rigid. 
Fichtcr 187 
Fig. 21. The top, front, and 
right side views and a  
pictorial view of the Stewart 
Platform in a singular  
position. The derivation of the 
formula for this singular 
position is illustrated. 
PI2 ?iP56 
%Pz *&z 
6. Conclusions 
e^ 85 
85^ 
^^ 
This paper presents the necessary equations for use of 
the Stewart Platform as a robot manipulator.  
Equations for the completely general case and for a special, 
more practical, case have been discussed. This has 
been a completely theoretical presentation in the sense 
that no consideration has been given to the real-time 
solution of the equations. 
The Stewart Platform appears to have some  
advantages over more conventional manipulator designs in 
certain situations (Fichter and McDowell 1980). The 
equations presented here allow control of position, 
velocity, and force. 
There are several areas needing further work. 
Among these are force control, dynamics, and singular 
positions. These topics will be discussed in greater 
depth in future publications. 
Acknowledgments 
Mr. Fernando Terracena did the coding and some of 
the programming of the simulation. I would like to 
thank Professor Kenneth Hunt and Professor Joe 
Davidson for the discussions we have had on screw 
theory. I would also like to thank Dr. Edward  
McDowell, who encouraged me to work on the Stewart 
Platform. 
Appendix 
D, 
"A, 
Abi 
B, 
"B, 
C 
"C, 
pc, 
N, S 
F 
"F, 
'F, 
angular velocity of leg /; referenced to the 
base coordinate system 
angular velocity of leg /; referenced to the 
platform coordinate system 
angle from the v-axis of the base  
coordinate system to the line connecting the 
origin to point B, 
angle from the v-axis of the platform 
coordinate system to the line connecting 
the origin to point F, 
vector acceleration of the platform;  
referenced to the platform coordinate system 
vector description of the end of leg / in 
the base; referenced to the base  
coordinate system 
vector description of the end of leg / in 
the base; referenced to the platform  
coordinate system 
couple vector 
couple vector exerted on the platform by 
the external world; referenced to the 
platform coordinate system 
couple vector exerted on the platform by 
the inertia of the platform; referenced to 
the platform coordinate system 
couple vector exerted on the platform by 
leg /'; referenced to the platform  
coordinate system 
vectors 
force vector 
force vector exerted on the platform by 
the external world; referenced to the 
platform coordinate system 
force vector exerted on the platform by 
the gravity field; referenced to the  
platform coordinate system 
force vector exerted on the platform by 
188 A Stewart Platform-Based Manipulator 
the inertia of the platform; referenced to 
the platform coordinate system 
PF, force vector exerted on the platform by 
leg /'; referenced to the platform  
coordinate system 
/ magnitude of force vector; intensity of 
wrench 
f vector made up of the magnitudes of the 
six forces exerted by the legs on the  
platform 
pg vector acceleration of the platform due to 
the gravity field; referenced to the  
platform coordinate system R 
h pitch of the ISA 
h' pitch of wrench 
pl inertia tensor of the platform about the 
platform coordinate system 
ISA instantaneous screw axis 
M moment of vector about the origin  
normalized with respect to the magnitude of 
the vector 
M' moment of vector about the origin 
M, normalized moment of vector S, about 
the origin of the base coordinate system; 
moment vector of leg / in the base  
coordinate system; referenced to the base 
coordinate system 
PM, normalized moment of vector S, about 
the origin of the platform coordinate 
system; moment vector of leg / in the 
platform coordinate system; referenced 
to the platform coordinate system 
PM* 3X6 matrix in which each column is the 
normalized moment vector of one of the 
legs; referenced to the platform  
coordinate system 
m mass of the platform 
P, vector description of the end of leg / in 
the platform; referenced to the base  
coordinate system 
PP, vector description of the end of leg / in 
the platform; referenced to the platform 
coordinate system 
P, velocity of the point at the platform end 
of leg /'; referenced to the base coordinate 
system 
Q point 
R rotation matrix that describes the  
orientation of the platform relative to the base; 
also used to transform free and line  
vectors from the base coordinate system to 
the platform coordinate system;  
referenced to the base coordinate system 
PR rotation matrix that describes the  
orientation of the base relative to the platform; 
also used to transform free and line  
vectors from the platform coordinate system 
to the base coordinate system; referenced 
to the platform coordinate system 
, Ry, Rz description of the orientation of the  
platform as rotations about the platform 
x-axis, y-axis, and z-axis 
rB distance from the origin of the base  
coordinate system to points Bh i = 1 . . . 6 
rP distance from the origin of the platform 
coordinate system to points Ph i = 
1 ... 6 
S, vector from the end of leg / in the base to 
the end of leg / in the platform;  
referenced to the base coordinate system 
PS, vector from the end of leg / in the base to 
the end of leg / in the platform;  
referenced to the platform coordinate system 
S, vector velocity of leg /; referenced to the 
base coordinate system 
PS, vector velocity of leg /; referenced to the 
platform coordinate system 
s unit vector in the direction of vector S 
s, unit vector along leg / in the direction 
from the base toward the platform;  
referenced to the base coordinate system 
ps, unit vector along leg / in the direction 
from the base toward the platform;  
referenced to the platform coordinate system 
s, component of the vector velocity of leg / 
that is perpendicular to the direction of 
the leg; vector rate of change of direction 
of leg /; referenced to the base coordinate 
system 
ps, component of the vector velocity of leg / 
that is perpendicular to the direction of 
the leg; vector rate of change of direction 
of leg /; referenced to the platform  
coordinate system 
Fichtcr 189 
ps* 3X6 matrix in which each column is the 
unit vector of one of the legs; referenced 
to the platform coordinate system 
Oi magnitude of vector Sj; length of leg /'; 
actuator coordinate 
d, magnitude of the component of the  
vector velocity of leg /' that is parallel to the 
direction of the leg; rate of change of 
length of leg /; actuator velocity 
T translation vector that describes the  
position of the platform relative to the base; 
the vector from the origin of the base 
coordinate system to the origin of the 
platform coordinate system; referenced 
to the base coordinate system 
PT translation vector that describes the  
position of the base relative to the platform; 
the vector from the origin of the platform 
coordinate system to the origin of the 
base coordinate system; referenced to the 
platform coordinate system 
U Plucker coordinates of a line normalized 
with respect to the magnitude of the  
vector formed by the first three components 
of the Plucker coordinates; made up of 
the -hee components of the unit vector 
along the line and the three components 
of the moment of the unit vector about 
the origin 
U' Plucker coordinates of a line; made up of 
the three components of a vector along 
the line and the three components of the 
moment of that vector about the origin 
U, normalized Plucker coordinates of leg /; 
referenced to the base coordinate system 
PU, normalized Plucker coordinates of leg /; 
referenced to the platform coordinate 
system 
''U* 6X6 matrix in which each column is the 
normalized Plucker coordinate vector of 
one of the legs; referenced to the  
platform coordinate system 
V velocity of a body along the ISA 
V velocity of an arbitrary point in a body 
(D angular velocity vector of a body about 
the ISA 
pa> angular velocity vector of the platform; 
referenced to the platform coordinate 
system 
pw rate of change of angular velocity vector 
of the platform; angular acceleration 
vector of the platform; referenced to the 
platform coordinate system 
References 
Cordray, R. E. 1957. Remarks on a recent paper. / ACM 
4:524-529. 
Dimentberg, F. M. 1965. The screw calculus and its  
applications in mechanics. Moscow, U.S.S.R.: Izd. Nauka. Trans, 
into English. 1968. Foreign Technology Division 
WP-AFB, Ohio. 
Earl, C. F., and Rooney, J. 1983. Some kinematic structures 
for robot manipulator designs. Trans. ASME, J.  
Mechanisms, Transmissions, and Automation in Design 105:15- 
22. 
Fichter, E. F. 1984 (Oct. 7-10). Kinematics of a parallel 
connection manipulator. ASME Paper 84-DET-45,  
delivered at Design Engineering Tech. Conf. Cambridge, Mass. 
Fichter, E. F., and McDowell, E. D. 1980 (Aug. 12- 15, San 
Francisco). A novel design for a robot arm. Proc. Int. 
Computer Technology Conf., New York: ASME, pp. 250- 
256. 
Fichter, E. F., and McDowell, E. D. 1983 (Dec. 15-20, New 
Delhi, India). Determining the motions of joints on a 
parallel connection manipulator. Proc. 6th World  
Congress on Theory of Machines and Mechanisms. New Delhi: 
Wiley Eastern Ltd., pp. 1003-1006. 
Hunt, K. H. 1978. Kinematic geometry of mechanisms. 
Oxford, Great Britain: Oxford University Press. 
Hunt, K. H. 1983. Structural kinematics of  
in-parallel-actuated robot arms. Trans. ASME, J. Mechanisms,  
Transmissions, and Automation in Design 105:705-712. 
Mason, R. M. 1956. The digital approximation of contours. 
J. A CM 3:355-359. 
Potton, S. L. 1983. GEC advanced device for assembly. 
Proc. CIRP Conf. on Assembly Automation, pp. 126- 128. 
Powell, I. L. 1981. The parallel topology manipulator,  
kinematic analysis and simulation. MTR.81/30. Chelmsford, 
Great Britain: Marconi Research Laboratories, GEC  
Marconi Electronics Limited. 
Stewart, D. 1965 (London, England). A platform with six 
degrees of freedom. Proc. Inst. Mech. Engr. 180(1): 371- 
386. 
Yang, D. C. H., and Lee, T. W. 1984. Feasibility study of a 
platform type of robotic manipulator from a kinematic 
viewpoint. Trans. ASME, J. Mechanisms, Transmissions, 
and Automation in Design 106:191-198. 
190 
A Stewart Platform-Based Manipulator 
Theodore W. Nye 
David J. LeBlanc 
Raymond J. Cipra 
Abstract 
This paper describes the design of a computer-controlled 
planar manipulator and the modeling necessary to derive the 
dynamic equations of motion. The planar manipulator was 
built as an experimental research device for work in  
kinematics, dynamics, controls, design, and sensor development. 
The device consists of three joints and three links with a 
gripper and operates in a horizontal plane on air bearings. 
The planar manipulator was instrumented for position,  
velocity, and torque feedback from each joint and is controlled 
either manually, using a teach pendant, or directly from a 
computer. A modularity feature was also designed into the 
robot to allow for interchanging any electromechanical  
components and to enable structural substitutions for  
investigations into flexibility and vibrations. The completed robot 
successfully exceeded performance specifications and design 
criteria. 
The next phase of the research focused on the development 
and evaluation of a computer model designed to simulate the 
open-loop dynamic behavior of the three-link, three-jointed, 
high-speed planar manipulator. Describing equations were 
developed for both the servo actuator and arm dynamics at 
each joint. Significant terms included were coulomb, viscous, 
and hysteresis damping; and centripetal, Coriolis, and  
coupling inertial effects induced by relative motions of the arm 
structure. The model used the voltage into the power ampli- 
This research activity was funded by the Computer Integrated 
Design, Manufacturing and Automation Center (CIDMAC), which 
has since been incorporated into the Engineering Research Center 
for Intelligent Manufacturing Systems established at Purdue 
University by the National Science Foundation. 
Design and Modeling 
of a Computer- 
Controlled Planar 
Manipulator 
fiersfor each servo drive as the system input, and the joint 
angular position, velocity, and acceleration as the system 
output. Results from various inputs including a step-input 
function, a sinusoidal-input function, and a ramp-input  
function were found to compare closely with experimental data 
measured from the actual planar manipulator built during 
the course of the research. 
1. Introduction 
With the increase in performance demands for robotic 
manipulators during the last several years, a major 
need has arisen to design a "new" generation of  
manipulators that are lighter, faster, more controllable, 
and easier to program. Although academia has many 
theoretical tools for analyzing and possibly meeting 
many of these needs, there are very few experimental 
devices specifically designed for robot kinematics and 
dynamics investigation. In an effort to fill this void, a 
planar, high-speed mechanical arm was designed and 
built to verify and aid in developing new theoretical 
analysis methods and control strategies. This work was 
done at the School of Mechanical Engineering at  
Purdue University by Nye (Nye 1984a; Nye and Cipra 
1985), and was completed in 1984. This robotic  
device, with three revolute joints and three links,  
operates in a horizontal plane. Each joint is individually 
actuated and instrumented for position, velocity, and 
torque feedback. The robot was designed to be moved 
both with a manual teach pendant and directly with a 
computer. Work by LeBlanc (1985) interfaced the 
planar manipulator with a dedicated HP1000-A900 
minicomputer so that closed-loop computer control 
was accomplished. 
The planar manipulator provides a research vehicle 
for the evaluation and testing of various concepts and 
ideas relating to manipulators. Some of the areas of 
interest include redundant kinematic relationships, 
Nye, LeBlanc. and Cipra 191 
motion control strategies, structural compliance,  
dynamic effects including flexible links and vibration, 
obstacle avoidance, optical sensing strategies, graphical 
programming techniques, evaluation of high-speed 
computer simulations, and the evaluation of  
alternative hardware components such as sensors, motors, 
and gearing devices. The planar manipulator is  
intended to be used as a shared experimental tool to 
provide a medium for integration of effort in robotics 
and automation. 
The two-dimensional concept for a robot presented 
many very significant advantages over a six-degree-of- 
freedom robot operating in 3-D space. First, a planar 
robot with only three links and three joints is much 
easier to analyze than a six-degree-of-freedom  
manipulator, since it has simpler kinematic and dynamic 
modeling equations. In addition, the planar robot was 
designed to operate perpendicular to gravity, so that 
gravitational terms could be neglected. This is  
accomplished by operating the planar robot with frictionless 
air bearings to support its extended structure. Another 
asset of a planar device is its safety of operation. Since 
the robot operates on a table top, the workspace is 
always observable and readily defined and can be 
avoided if the robot should move unpredictably.  
Another inherent attribute of this simplified robot is that 
internal and external sensing devices can be readily 
installed or replaced. Lastly, since the robot operates 
in two dimensions, it can easily be displayed and  
analyzed on a graphics terminal. Assuming that the  
results learned from the two-dimensional robot can be 
directly extended to a more general 3-D robot, the 
planar manipulator provides a simplified version of a 
3-D robot for a more controllable, predictable, and 
easily simulated research tool. 
Past research has continually tried to understand 
and evaluate light, flexible, high-speed robots. Many 
investigations over the years have also been directed 
toward developing elaborate hybrid control systems 
(Paul 1972; Luh, Walker, and Paul 1980; Luh et al. 
1978-1981; Chung and Leininger 1984) that could 
not only yield the partial simultaneous control of  
position, velocity, and force sensing, but could begin to 
account for arm structural deformations and complex 
dynamic effects. One of the greatest obstacles  
researchers have confronted is dealing with the  
combined vast degree of actuator interactions and  
structural dynamics of the six-degree-of-freedom 
manipulator (Bejczy 1974). A reasonable and practical 
alternative to dealing with these complexities is to 
perform control and simulation investigations on a 
planar or three-degree-of-freedom device. The  
associated dynamic equations and their corresponding 
solution for such a device are shown here to be much 
less complex than a six-degree-of-freedom manipulator. 
This paper describes the planar manipulator system, 
the modeling equations, and some experimental  
results. Particular emphasis has been placed on including 
as many dynamic components as possible in the  
simulation. The describing equations of the  
electromechanical actuators (referred to as the servo equations) were 
derived and coupled to the dynamic equations for the 
arm structure (referred to as the mechanism motion 
equations). This yielded an accurate open-loop  
simulation model describing the position, velocity, and 
force output of the manipulator as a function of its 
power amplifier input voltages. Using this model, a 
study was performed to compare it to the dynamic  
behavior of the actual robot under similar input functions. 
2. Planar Manipulator System 
The planar manipulator system in the Mechanical 
Engineering Robotics Laboratory currently includes a 
planar manipulator device and an HP1000-A900 
minicomputer. The planar manipulator is a three-link 
robot that operates in a horizontal plane. The 
HP1000-A900 minicomputer is available to provide 
real-time control, trajectory calculation, and  
simulation capabilities. The planar manipulator hardware, 
computer, and pertinent interface information are 
described in this section. The design process for the 
manipulator is discussed in Nye (1984a) and  
additional specifications are found in Nye (19846). 
2.1. Planar Manipulator Hardware 
The planar manipulator system is shown in Fig. 1. It 
includes a robotic device having three revolute joints 
arranged so that the arm operates in a horizontal plane 
supported on a specially constructed table that houses 
all its required electronics. The three joints of the 
192 Computer-Controlled Planar Manipulator 
Fig. 1. Planar manipulator 
system. 
Fig. 2. Three-revolute-jointed 
manipulator. 
I 
planar manipulator are of the same basic construction, 
with joints 2 and 3 being supported on free floating air 
bearings. This assures a minimum of friction for the 
manipulator to overcome while moving throughout its 
workspace. The joints are connected by lightweight 
links with a gripper attached to the last link. Joint 1 is 
the "shoulder" joint attached to ground, as shown in 
Fig. 2. Joints 2 and 3 are the "elbow" and "wrist" 
joints, respectively. Future work will add another revo- 
lute joint for redundancy investigations. As shown in 
Fig. 2, these three joints yield three degrees of freedom; 
therefore the tip, or "end effector," of the arm can be 
located at a given position in its workspace with a 
given orientation. 
The three joints of the planar manipulator are of the 
same basic construction. Each joint is driven by a DC 
permanent magnet motor through a harmonic drive 
gear reduction unit. DC permanent magnetic torque 
motors were chosen as the prime movers mainly  
because of their ability to output a sizeable torque 
throughout a wide speed range. They are also very 
attractive because they can be operated in stalled  
conditions as long as cooling requirements are satisfied. 
The small, high gear reduction harmonic drives  
provide speed reduction of 160: for joints 1 and 2 and 
100:1 for joint 3. These speed reducers effectively 
provide an "inertia masking" for the prime movers in 
the sense that the high reduction makes the inertia of 
the arm negligible when compared to armature inertia 
and the inertia inherent in the harmonic drive's input 
wave generator. A torque transducer is attached to the 
output of the harmonic drive, and the output link is 
bolted to the other end of the torque transducer. The 
torque transducer was designed to be nine times stifFer 
than the harmonic drive in order to yield an overall 
joint stiffness of approximately 90% of the harmonic 
drive's torsional stiffness. This gives the manipulator 
an inherent high servo stiffness and a corresponding 
high natural frequency. The sweep of each joint is 
limited to approximately 235 degrees by electrical and 
mechanical stops. 
Position, velocity, and torque feedback is available 
at each joint. Position feedback is provided by  
incremental optical encoders. Directly coupled to the  
output member of each joint, the encoder does not have 
the position uncertainty associated with backlash or 
windup of the harmonic drive. Furthermore, since the 
encoder is not coupled directly to the motor, its  
maximum slew speed is well within the rotational velocities 
of each joint. With phase quadrature, these give 
10000, 2500, and 2500 counts per revolution for joints 
1, 2, and 3, respectively. Velocity feedback is from DC 
generator tachometers, which are driven from the 
motor shaft through either a friction drive or a spur 
gear set. The torque transducers use a four-arm bridge 
of semiconductor strain gages mounted on a thin- 
walled cylinder section. Bridge excitation and signal 
Nye, LeBIanc, and Cipra 193 
Fig. 3. Sectional view of 
joint 3. 
Table 1. Components of Joint 3 
conditioning is provided by BLH Model 5100 units. 
Figure 3 illustrates a typical joint's layout and shows 
the relative locations of all of its critical components, 
which are listed in Table 1. Figure 4 shows the gripper 
and last joint. 
Joint components and links were designed to be 
easily exchangeable for component performance  
evaluation and to allow investigation of flexible link  
dynamics. The robot was designed to be actuated either 
with a manual teach pendant or directly using a 32-bit 
HP1000-A900 minicomputer. The HP 1000 computer 
is able to provide real-time control, trajectory  
calculation, and simulation capabilities. 
2.2. Computer Interface System 
From a system perspective, the electromechanical 
components were designed to interface first through a 
monitoring panel, then to a control processor. A sche- 
1. DC Motor 
2. Motor Mount 
3. Upper External Support 
4. Tachometer Follower Wheel 
5. Tachommeter Mount 
6. Upper Internal Support 
7. DC Tachometer 
8. Joint Housing 
Internal Back Support 
Link-Joint Connector 
Lower Internal Support 
Encoder Mount 
Air Hose Fittings 
14. Air Pad 
15. Motor Coupling 
Upper Output Link Bearing 
Upper Output Link 
Tachometer Driver 
Input Drive Bearing 
Link 2-Joint 1 Connector 
Harmonic Drive 
22. Torque Transducer Housing 
23. Torque Transducer 
Lower Output Link 
Encoder Coupling Support 
Lower Internal Support Bearings 
Encoder Coupling 
Air Pad Springs 
9. 
10. 
11. 
12. 
13. 
16 
17 
18 
19 
20 
21 
24 
25 
26 
27 
28 
matic shown in Fig. 5 shows the layout of the control 
electronics. To supplement the supervisory computer, 
a manual control pendant was built for operation 
totally independent from the computer to verify that 
the manipulator was functioning properly. 
The planar manipulator is controlled from the 32-bit 
HP1000-A900 minicomputer via four input/output 
circuit boards interfaced directly into the backplane of 
the HP 1000. Command signals to the robot are sent 
to the power amplifiers through a four-channel, 
twelve-bit D/A card. The range of the D/A is ± 10.24 
volts, yielding 5 millivolt resolution. 
Position feedback from the digital encoders is first 
"decoded" to produce encoder counts using a custom- 
built microprocessor-based counter card. The  
computer accesses these counts through a 16-bit parallel 
interface card. Resolution of position feedback is then 
194 Computer-Controlled Planar Manipulator 
Fig. 4. Joint 3 and gripper. 
Fig. 5. Planar manipulator 
control system. 
0.036, 0.090, and 0.090 degrees for joints 1, 2, and 3, 
respectively. 
Velocity feedback from the tachometers and torque 
signals from the signal conditioning units are  
multiplexed into 12 bits of a 16-bit A/D card. This gives 
joint velocity resolutions of 0.031, 0.053, and 0.085 
degrees per second for joints 1, 2, and 3, respectively. 
Torque feedback was not utilized in this paper;  
however, approximate resolutions of 1.893, 0.9184, and 
0.06400 inch ounces are obtained for a typical setting. 
After some preliminary debugging, the planar  
manipulator more than exceeded many of its original 
performance requirements. Joints 1, 2, and 3 could 
move from one extreme end of their travel to the other 
in 1.2, 0.9, and 0.4 seconds respectively. Torque  
measurements showed that the robot was sensitive enough 
to measure the force from an individual blowing air 
on the structure. Tachometer and encoder outputs 
were measured to be relatively free of environmental 
HP 1000 
D/A 
A/D 
Gripper 
Assembly 
Computer 
Interface 
Manual 
Control 
External 
Disable 
Position Feedback 
Velocity Feedback 
Torque Feedback 
Torque Signal¦ 
Conditioning 
Limit 
Switches 
~\ r 
1 r 
Visual Display Panels 
(all feedback) 
noise and were more than adequate for the position 
and velocity measurement accuracy desired. 
3. Mathematical Model of the Planar 
Manipulator 
In order to simulate the planar manipulator, it is  
necessary to determine the equations of motion. These 
are commonly developed using either Lagrange's 
equation or a Newton-Euler formulation (Brady 
1983), using a joint coordinate system describing  
relative angular displacements between successive links. 
The result is a system of highly nonlinear, coupled 
equations representing inertial, centripetal, and Corio- 
lis coupling of the joints. Other nonlinear effects may 
include friction and gravity. 
Nye, LeBlanc, and Cipra 195 
Fig. 6. Planar manipulator 
model. 
The describing equations for the arm were  
formulated using a Lagrangian approach because of its  
simplified application to this type of system. Several  
simplifying assumptions were made—specifically, the 
following effects were neglected: flexibility in the links, 
gravity, dynamics resulting from the air pads,  
dynamics in the vertical direction, gripper dynamics, and 
unpredictable dynamics in the joint servos (e.g.,  
varying friction in the harmonic drives). 
Modeling of the planar manipulator was performed 
by Nye (1984a), with later refinements by LeBlanc 
(1985). Both a three- and a six-degree-of-freedom 
model were derived and included inertia, friction, and 
damping effects. Only the six-degree-of-freedom 
model will be discussed here. 
First, a model for the three-link manipulator (called 
the mechanism model) was derived with a torque 
applied to the output link at each joint. Next a model 
for the servo drive was derived to relate the motor 
torque to the output torque at each joint. These  
equations were then coupled together directly to form a 
three-degree-of-freedom system or were coupled with a 
torsional spring to form a six-degree-of-freedom  
system. The six-degree-of-freedom model includes  
torsional springs to model the combined harmonic drive 
and torque transducer flexibility in each joint. 
3.1. Development of the Mechanism Motion 
Equations 
The model used for the manipulator is shown in Fig. 6 
and is essentially a three-link pendulum. The  
kinematic equations were derived using planar kinematics, 
and due to their simplicity they are not repeated here. 
The dynamic equations for the arm were formulated 
using LaGrange's equation: 
d_ 
dt 
dKE 
ddf 
dKE 
~d~0~ 
= Q,. (i=l,2,3) 
(1) 
The potential energy term is zero since the planar 
manipulator operates perpendicular to gravity and 
there are no springs. 
The kinetic energy for the links can be expressed as 
follows. Consider links 1 and 2 to be composed of a 
driving end (d), tubing (t), and actuator end (a) as 
shown in Fig. 6. Then the kinetic energy for link 1 or 
2 is 
KE, = V2(midV}d+muVl + miaV}a) 
+ vi(iid+iil + iiM 
(2) 
where / corresponds to link 1 or 2 and the mass (ra) 
and inertia (/) terms correspond to Fig. 6. The joint 
rotations are the relative angles between links. Link 3 
can be considered to consist of a driving end (d), an 
end effector (e), and a load (L). The kinetic energy for 
link 3 can be expressed as 
KE, = Vi(m,dV]d + m,eVl + mLV\) 
(3) 
where 
7-1 
and is the absolute angular velocity of link /". 
Because of the numerous usage ot sine and cosine 
terms, sin (6) is abbreviated as SO, and cos (6) is  
abbreviated as C(0). These types of abbreviations were 
also used for multiple joint angles: e.g., 
sin(0, + 02) = S012. 
The absolute velocity squared of points on any of 
196 Computer-Controlled Planar Manipulator 
the three links is given by 
1/2 = zi2/2 
v p\ ai*pii 
vh = ev\ + ejih + 2exe2ixip2c_e2, 
vh = 0?/? +Jin + e\ii, +jexe2ixi2ce2 ( } 
+ 2exe3ixipice2i + 2M3/2/p3c03. 
Substituting the appropriate Eq. (4) into Eqs. (2) and 
(3) and adding the kinetic energy for each link yields 
the total kinetic energy: 
KE = te AXQ\ + xk A2e\ + l/i AJ5\ 
+ A4exe2 ce2 + A59xe3 C023 (5) 
+ A6e2e,ce„ 
where 
^i = «i//ir + rnXal}a + l\(m2 + m3 + mL) + Ix, 
A2 = m2tl\t + m2al22a + /^(m3 + mL) +12, 
M = ™Jle + ™Jl + h + IL, 
A4 = lx[m2tl2t + m2fl/2a + /2(m3 + mL)], 
^5 = /|K/3e+WL/L], 
A6 = l2[mJie + mLlL], 
and where the following simplifications are used: 
m2 = m2d+ m2t + m2a, 
m3 = m3d+m3e, 
Ii = Iid + Iit + Iia, (for i =1,2) 
^3 = hd + he • 
The values for the generalized torques (Q) at each 
joint of the robot were found by utilizing the virtual 
work expression and are equal to the applied torques 
(T). 
With the kinetic energy expression for the system 
derived, the equation of motion for each joint was 
found by performing the operation given by Eq. (1). 
For all the joints, coefficients were assigned to separate 
out similar terms and make the notation easier to 
understand. The subscripts used for each coefficient 
gave it special meaning and associated it to a particular 
acceleration (Paul 1982). A term of the form D^ was 
assigned to represent a coefficient for the coupling 
inertias on joint n from joint m. A term of the form 
Dnmm was designated as a centripetal coefficient  
relating the effects of joint m onto joint n. Lastly, a  
coefficient of the form Dnmo was assigned to be a Coriolis 
term of joint n from the interaction between joints m 
and o. 
The resulting equations of motion for joints 1, 2, 
and 3 are given by Eqs. (6), (7), and (8), where Tt is the 
output torque from the drive system at joint /'. 
For joint 1: 
tx = Dxxex + DX2e2 + Dl3e3 + Dx22e\ 
+ DX3id] + Dxx2exe2 + Dxx,ex0, (6) 
+ Z)123#203, 
where 
Dlx =AX+A2 + As + 2A4C62 + 145C023 + 2A6C63, 
DX2 = A2 + A3 + A4C62 + A5C02s + 2A6C03, 
z)13 =A, + A5ce2, + A6ce3, 
Dx22 = —AAS62 — A5S62i, 
Z)133 = — ^5S023 — A6S63, 
Dxx2 = 2DX22, 
Z)113 = 2Z)133, 
Z)123 = 2Z)113. 
For joint 2: 
t2 = d2x ex + D22e2 + z)2303 + D2XXe2x 
+ 0233^3 + ^213^1^3 + D2236203, 
where 
J>21 =0.2, 
D22 =A2 + Ai + 2A6Cei, 
Z)23 = A3 + A6C63, 
0211 = — 0122, 
0233 = — ^6^03, 
0213 = 20233, 
0223 = 0213- 
For joint 3: 
r3 = d3a + 0326/2 + 03303 + Dmd\ 
+ D32262 + D3X20X62, 
Nye. LeBlanc. and Cipra 197 
Fig. 7. Schematic of actuator 
system. 
where 
D3l =Dl3, 
D32 = ^23 > 
Z)33 = A$, 
^311 = ~~^133> 
^322 = — ^233 > 
^312 = — ^213- 
With these equations describing the three degrees of 
freedom of the arm, a generic equation was developed 
for the joint servo system. Each joint had the same 
type of drive components, differing only in size and 
rated loads. The following section discusses the model 
formulation for the manipulator actuators. 
3.2. Development of the Servo Equations 
There were several basic components that comprised 
the dynamic elements of the servo drive system. Each 
of these members was included to yield a  
mathematical model that was both a precise and accurate system 
representation (Kuo and Tal 1978; Electro-Craft 
Corp. 1980). The important dynamic components for 
each joint consisted of a DC permanent magnetic 
motor as the prime mover, a harmonic drive speed 
reducer, a torque transducer, a tachometer, a frictional 
drive arrangement for the tachometer, and  
miscellaneous ball bearings and drive shafts. Each joint had the 
same type of drive components, differing only in size 
and rated loads. A system schematic for the joint 
layout is illustrated in Fig. 7 and shows the  
relationships of component locations relative to each other in 
the drive system. 
A generic torque balance equation was written that 
related the torque input from the motor to all the 
torque losses. This allowed the following equation  
relating the servo current input (i) and the driving torque 
(T) to be derived. 
+ — +7}sgn(0M) 
Tach 
n,--i„Q Torque 
Drive Tachometer Transducer 
Harmonic 
Drive 
where: 
Jeff— combined inertia coefficients, 
Nh = harmonic drive ratio, 
Tm = motor torque, 
KT = motor torque sensitivity, 
Tf= combined friction terms for each device, 
Td = combined damping terms for each device, 
Thy = hysteretic damping of the torque transducer, 
dm = rotation of the motor, 
6n = rotation of the joint output. 
3.3. Coupling and Solving the System 
Equations 
The arm and servo equations were modified by  
expressing the output torque in terms of motor rotation 
and joint rotation by means of a torsional spring that 
coupled them together. These torsional spring  
constants effectively simulated the compliance found in 
the harmonic drives and torque transducers. 
The following equation form was used to express 
the torque at the joint for the six-degree-of-freedom 
model: 
T =k I — 
1 • ^"3" \ jy 
fe-4 
(10) 
+ Td+Thy=Tm = KTi, (9) 
where keq = joint equivalent spring constant. The only 
modifications needed to combine the servo and  
mechanism equations were to express the torques in terms 
of angular joint variables by substituting Eq. (10) into 
the mechanism Eqs. (6), (7), and (8) and into the three 
servo equations resulting from Eq. (9). 
198 Computer-Controlled Planar Manipulator 
Fig. 8. Actual and simulated 
responses from a step input 
into joint 2. 
Fig. 9. Actual and simulated 
responses from a sinusoidal 
input into joint 2. 
LEGEND 
X Actual data 
B 6 D.O.F. Model 
LEGEND 
X Actual data , 
H 6 D.O.F. Model 
. . .1 
O) 
QJ 
-a 
QJ 
-a 
¦ y^v 
- 
Time (sec) 
Time (sec) 
The introduction of independent 6m terms in the 
above equations and in the servo equations essentially 
introduced the three additional degrees of freedom to 
the overall model. Thus, the 6m and 6 values for each 
joint were now independent variables but were related 
by a torsional spring that coupled them together. 
To summarize, the total system model contained 
three second-order, nonlinear differential equations 
that described the mechanism dynamics and also  
contained three second-order, nonlinear differential  
equations that described the joint servos. The complete 
model had six equations in total (which simulated the 
six degrees of freedom of the manipulator), three 
motor rotations, and three joint rotations. 
With six coupled, nonlinear differential equations to 
describe the open-loop behavior of the manipulator, a 
FORTRAN program was written to solve the system 
of equations by a numerical integration method. It 
was first necessary to manipulate the mechanism Eqs. 
(6), (7), and (8) so that each equation contained only 
one of the second-order derivatives. The joint servo 
equations each contained only one second-order  
derivative, so there were no modifications necessary for 
their implementation in the computer program. The 
equations were further manipulated via state variables 
to be transformed into a series of twelve first-order 
differential equations. The differential equations were 
then numerically solved using an Adams-Moulton 
multistep method to generate the actual solution. 
4. Comparison of Simulation and 
Experimenta Results 
During the development of the simulation program, 
several variables and physical constants for the  
manipulator were unknown and had to be either measured 
or estimated. Many system variables, such as link 
lengths and masses, were known from the design but 
for system variables such as damping proportional to 
velocity and friction, reliable data values were much 
more difficult to ascertain. The procedure to arrive at 
values for these terms was to begin with estimates for 
Nye, LeBlanc, and Cipra 199 
Fig. 10. Actual and  
simulated responses from a ramp 
input into joint 2. 
X Act ual data 
6 D.O.F. Model 
O) 
QJ 
01 
O 
a. 
I II *—=¦ 
Time (sec) 
dency to vary within a specified range during actual 
robot operation. 
With the dynamics of this simple manipulator being 
well described and understood, a more detailed study 
of the specific parameter effects, such as joint  
compliancy, structural stiffness variations, and inertial 
loading, can be accomplished. This work should help 
to develop a better understanding of the next  
generation of industrial manipulators. 
The planar manipulator system developed as a result 
of this work can now be used to investigate advanced 
concepts for robot design, simulation, and control. 
Some of the current research activities include  
kinematic redundancy investigations, incorporation of 
vision into the planar manipulator system, tracking 
and intercepting moving objects, and experimenting 
with direct drive motors. 
Acknowledgment 
The authors would like to acknowledge Professor Allen 
S. Hall, Jr., for his initial ideas for the planar  
manipulator design. 
friction and damping values, then later experimentally 
measure these data. 
Both the simulation model and actual manipulator 
were evaluated for three types of input functions at 
each joint. First, the effect of a step input, sized to 
induce significant dynamic behavior, was studied.  
Second, a sinusoidal forcing function was used to  
correlate the fundamental frequencies of the model's  
structure and the actual manipulator's structure. Lastly, the 
response to a ramp input was examined. Typical  
results for joint 2 are shown in Figs. 8-10. 
Generally, good correlations were shown to exist 
between the experimental results and the computer 
simulation results. This established the validity of the 
simulation program as an accurate and representative 
dynamic model for the planar manipulator. Dynamic 
behavior resulting from a sinusoidal input appeared to 
be slightly more sluggish for the actual manipulator. 
Small damping discrepancies between the simulated 
and actual systems were also observed for a few of the 
responses, but closer correlations could not be 
achieved because these critical parameters had a ten- 
References 
Bejczy, A. K. 1974 (Feb.). Robot arm dynamics and control. 
Tech. Memo. 33-669. Pasadena, Calif.: Jet Propulsion 
Laboratory. 
Brady, M. 1983. Robot motion: planning and control.  
Cambridge: MIT Press. 
Chung, C. H., and Leininger, G. G. 1984 (March 13-15), 
Atlanta. Adaptive self-tuning control of manipulators in a 
task coordinate system. Int. Conf. Robotics. 
Electro-Craft Corporation. 1980 (July). DC motors, speed 
controls, servo systems. 5th ed. Hopkins, Minn.: Electro- 
Craft Corporation. 
Fitzgerald, A. E., Kingsley, C, and Umans, S. D. 1983. 
Electric machinery. 4th ed. New York: McGraw-Hill. 
Kuo, B. C, and Tal, J. 1978. Incremental motion, DC motors 
and control systems. Champaign, 111.: SRL Publishing Co. 
LeBlanc, D. J. 1985 (Dec). Modeling, trajectory calculation, 
and control of a planar manipulator. Master's thesis, 
Purdue University, Lafayette, Ind. 
Luh, J., et al. (May 1978-July 1981). Advanced industrial 
robot control systems, Reports 1 -8. Tech. Rept. TR-EE. 
Purdue University. 
200 Computer-Controlled Planar Manipulator 
Luh, J. Y. S., Walker, M. W., and Paul, R. P. C. 1980 (June). 
On-line computational scheme for mechanical  
manipulators. ASME Trans. J. Dyn. Sys., Meas. Contr. 102(2). 
Nye, T. W. 1984a. The design of a computer controlled 
planar manipulator. Master's thesis, Purdue University, 
Lafayette, Ind. 
Nye, T. W. 1984£. Planar manipulator hardware  
information. Tech. Memo. 01. Purdue University: Mechanical 
Engineering Robotics Laboratory. 
Nye, T., and Cipra, R. J. 1985 (March). The design of a 
computer controlled planar manipulator. Proc. 1985 IEEE 
Int. Conf. Robotics and Automation, pp. 301-306. 
Paul, R. P. 1972 (Nov.). Modelling, trajectory calculation 
and servoing of a computer controlled arm. AIM-177. 
Stanford, Calif: Stanford Artificial Intelligence Laboratory. 
Paul, R. P. 1982. Robot manipulator: mathematics  
programming and control. Cambridge: MIT Press. 
Nye. LeBlanc. and Cipra 201 
Arthur G. Erdman 
Thomas Thompson 
Donald R. Riley 
Abstract 
Robots are used for many different applications including 
underwater recovery, welding, inspection, pick-and-place 
operations, space exploration, and assembly. Each task  
imparts different functional demands on the robot topology 
including the gripper. An improper choice of the basic  
kinematic chain may demand sophisticated control algorithms to 
undo poor type selection. 
This paper suggests techniques of type synthesis based on 
graph theory and expert systems that will aid in proper  
kinematic topology. This new area of kinematic research has 
high potential for aiding the robot designer. 
1. Introduction 
The past decade has seen a tremendous rise in interest 
in industrial robots. Numerous new companies offer a 
large selection of robot configurations from which the 
user can choose. A great deal of research effort has 
been applied toward workspace evaluation, control  
algorithms, and sensor technology, including vision and 
tactile sensing. Application of theoretical kinematics 
to type selection of robot topology and gripper  
configuration based on functionality seems to have taken a 
back seat to some of these other considerations.  
Unfortunately, a poor selection of basic kinematic  
configurations will haunt a designer who is trying to assure 
good dynamic performance of a robot for a particular 
generic task. 
Funding for this research was from the National Science Foundation 
under grant MEA-8120893. 
202 Robot and Gripper Kinematic Topology 
Type Selection of 
Robot and Gripper 
Kinematic Topology 
Using Expert Systems 
Often, very little time is spent in optimal kinematic 
structural (topology) design in the early stages of a 
design process. Time pressures sometimes force  
engineers to repeat topologies that have worked in similar 
applications in the past, rather than to try to create 
better designs. 
Type synthesis is the first phase of kinematic  
synthesis (design) of mechanisms. Two recent papers 
addressed the application of type synthesis techniques 
to robot gripper design. Chen (1982) presented a  
complete survey of mechanisms used for grippers for  
industrial robots. In this work, he enumerated several 
different types of kinematic chains: (1) those with 
revolute joints only, (2) those with both revolute and 
slider type joints, and (3) those with gear connections. 
In the summary of this paper, Chen referred to  
systematic enumeration dealing with structural analysis 
and synthesis of single- and multiloop chains,  
developed by Hain (1957): He then continued, 
" . . . Volmer (1979) has attempted to apply this 
approach for the enumeration of clamping devices 
with little success. Apparently, there always exists the 
desire to meet the functional requirements of a  
mechanism with as little expenditure as possible of links 
and joints. We seldom consider a gripper containing 
more than necessary links and joints as having a  
desirable design. We also recognize the fact that many  
apparently different inventions, upon careful  
examination, are basically isomorphic, differing only through 
expansion of pairs, inversion of pairs, and inversion of 
the mechanism." 
A more recent work by Datseris and Palm (1985) 
included discussion of kinematic topology of grippers 
and enumeration of closed-loop kinematic chains with 
one or more gear pairs. These two noteworthy works 
begin to illustrate the power of kinematic structural 
analysis, that is, the study of the basic kinematic  
topologies of mechanisms, the relationship between these 
Fig. 1. System organization 
ofTYSES. 
topologies, the joints that connect various links, and 
the degrees of freedom of the resulting mechanism. 
Graph theory has been used for some time by kine- 
maticians to help study and identify kinematic  
structures. A skillfully designed enumeration scheme will 
take us only part way, however, toward optimal  
kinematic type selection, since enumeration usually yields 
an overabundance of potential linkage types. Freuden- 
stein and Maki (1979, 1982) suggested separation of 
mechanism structure and function in order to fully 
utilize both strategies for optimal mechanism selection. 
Application of principles of expert systems will allow 
the type synthesis procedure to include considerations 
of mechanism functionality. 
Expert systems are programs that work under some 
specific problem domain and solve problems on an 
expert level, performing nearly as well as experts, 
sometimes even better. The users describe the details 
of their problem to the system, and this new  
information is stored in its knowledge base. Once this  
information has been provided, the system can help solve 
the user's specific problem, analyzing the data,  
searching for the best solution, etc., depending on the  
system's problem domain. Important characteristics of 
expert systems include the ability to "backtrack," 
showing the user the path taken to arrive at the  
solution, and some facility to explain the results so the 
user can verify what the system says. Some systems 
even have the ability to "learn," becoming more expert 
with use. 
2. Type Synthesis Expert Systems Program 
An expert systems program, TYSES (TYpe Synthesis 
Expert System) has been written as a prototype for 
type selection of mechanisms (Thompson, Riley, and 
Erdman 1985). The topology of a mechanism can be 
defined by a set of parameters: the degrees of freedom, 
the number of links and joints, their connectivity, the 
types of joint, and which links are ground and input. 
Since the dimensions of the links are not included, we 
are still dealing with topologies, not mechanisms. 
Dobrjanskyj and Freudenstein (1967) also suggested 
including the nature of motion (planar or spatial) of 
the mechanism, but in order to keep things simple 
initially, TYSES employs only planar mechanisms. 
Designer 
z\ 
Parser 
Sketchier 
^s I 
Program 
Control 
/ 
Topology 
Generator 
With the separation of topology and function, the 
steps of type synthesis can now be organized into an 
expert system. The components of the system are 
shown in Fig. 1. The rulebase initially contains general 
information about mechanism topology and  
mechanism function. For example, one rule might be, "If 
there are more than two slider joints in any loop, then 
the topology is invalid," which concerns mechanism 
topology; another rule might be, "If there are four 
links, then the topology cannot produce parallel  
motion," which concerns mechanism function. 
The second rule introduces one of the features of 
this and many other expert systems. While the rule is 
generally valid, four-bars can produce parallel motion 
under certain (usually) undesirable conditions. This is 
simply a good rule of thumb, but it isn't always true. 
TYSES handles this situation by allowing the designer 
to assign a weight to each rule, a number from 1 to 10. 
The higher the number, the more sure the designer 
should be of the rule's usefulness. This, of course, also 
Erdman. Thompson, and Riley 203 
applies to the expert rules initially in the rulebase. So, 
rules with lower numbers have less effect on the  
synthesis process. (This "effect" will be explained when 
the Evaluator is discussed below.) 
The designer starts with a set of requirements and 
enters them via the Parser, which will interpret the 
dialogue and convert it into its internal format. These 
rules are then added to the rulebase. 
Once the designer has entered all the requirements, 
the Topology Generator enumerates topologies. As 
each topology is generated, it is assessed by the  
Evaluator, which will incorporate the requirements in the 
rulebase in order to rate each candidate from "good" 
to "bad." When the Topology Generator has  
enumerated a set of topologies satisfying the requirements, it 
sends them to the Sketcher to be graphically displayed 
to the user. 
The designer can then study these topologies,  
discard some on sight, and further synthesize or analyze 
with other software packages. Users may also  
backtrack the expert system to learn what information 
from the rulebase was used and in what sequence. To 
get a better understanding of how TYSES works, the 
main components will be discussed in detail: the 
Parser, the Topology Generator, the Evaluator, and 
the Sketcher (see Fig. 1). This discussion will be  
followed by an example. 
2.1. The Parser 
TYSES begins by asking for the demands to be met. 
The designer enters these as English sentences in a 
restricted form, such as verb-subject, subject-verb- 
object, or IF-subject-verb-object-THEN-subject-verb- 
object. The Parser then tries to "understand" them by 
picking out the key words it has in its vocabulary and 
marking these words as subject, verb, etc. If the  
sentence parses correctly, it is stored in the rulebase, and 
the designer then must assign a weight, which is stored 
along with the rule. 
When the Parser is sent an input sentence, it first 
changes all lowercase characters to uppercase and then 
checks for a command (such as HELP or QUIT). It 
next checks for words that do not apply to type  
synthesis, such as words referring to dimensions, gear 
joints, etc. If there are no inapplicable words, it con- 
Fig. 2. A The six-bar Watt 
linkage. B Graph of the Watt 
linkage, links become  
vertices and joints become 
edges. C The vertex  
adjacency matrix of the linkage. 
D The edge adjacency  
matrix. 
(a) Line Graph 
(b) Graph 
1 
2 
3 
4 
5 
6 
12 3 4 5 6 
0 110 0 0 
10 0 10 0 
10 0 110 
0 1 10 0 1 
0 0 10 0 1 
0 0 0 1 10 
b c 
1 1 
0 0 
0 0 
1 1 
0 1 0 
0 0 1 
d e f 
a e t a 
0 0 0 0 1 
1 0 0 
0 1 0 
1 1 0 
0 0 1 
0 0 1 
0 0 0 0 1 10 
(c)M 
vv 
(d)M 
ee 
tinues by picking out the words of the sentence that 
also exist in its vocabulary and any numbers in the 
sentence. If there are any other words in the sentence, 
the Parser will tell the user it doesn't understand them 
and will ask for another input sentence. 
The next step taken is to convert all key words into 
"generic" key words: degrees of freedom is converted 
into dof pin is converted into revolute, and so on. The 
words are then reorganized into a standard form,  
either verb-subject-object or IF-verb-subject-object- 
THEN-verb-subject-object. The last step is to check 
the sentence semantically by seeing if the subject and 
object agree with the verb. The allowable combinations 
of words are stored in a "semantic tree" in the system. 
2.2. The Topology Generator 
2.2.1. Problem Representation 
The Topology Generator uses a "state-space"  
representation, chosen for its ability to enumerate different 
topologies. This representation consists of "states" and 
"operators." A state is the condition of the topology 
generation process at a certain point, as defined by a 
204 Robot and Gripper Kinematic Topology 
Fig. 3. The five steps in the 
TYSE type synthesis process. 
ZT^ 
^^ 
X 
z 
ZL^ 
z 
- N 
-C 
-G 
- I 
- J 
set of "state variables." The set of operators transforms 
one state into another by modifying the state variables. 
Beginning with a "start state," the continuous  
application of these operators will generate the entire state 
space. 
Before this state space is described further, it is  
necessary to introduce some of the notation from graph 
theory used in the development of TYSES. A six-bar 
Watt chain is shown in Fig. 2A. This representation is 
called the line graph. The graph of this chain is  
derived by representing the links with vertices and the 
joints with edges, and is shown in Fig. 2B. A  
representation useful for computer implementation is the  
vertex-vertex adjacency matrix of the graph, Mvv, shown 
in Fig. 2C. Adjacent vertices are represented with  
nonzero entries in Mvv. An equivalent matrix, the edge- 
 adjacency matrix, Mee, is shown in Fig. 2D.  
Adjacent edges are represented with non-zero entries in 
this matrix. 
The state space TYSES uses is three-dimensional, 
with five two-dimensional planes (see Fig. 3). Each 
plane represents the generation of one step in the type 
synthesis process. For convenience, each of these steps 
can be represented by a character: N while specifying 
the number of links and degrees of freedom; C while 
generating the basic kinematic chains (BKC's); G while 
specifying the ground link; / while specifying the 
inputs; and J while specifying the joint types. The two 
steps N and C must be done first, but the last three (G, 
/, and J) can be done in any order, provided the first 
two have been completed. Thompson, Riley, and Erd- 
man (1985) describe how the matrices are used to sort 
through the process depicted in Fig. 3. 
2.2.2. Heuristic Search 
Because the enumeration of all topologies will result 
in an unlimited number of possibilities (called a  
combinatorial explosion), a search technique is needed 
that uses general knowledge about the state space to 
limit the search. This "heuristic" knowledge is  
information that may not guarantee optimal search but will 
limit the search. A search technique called A* (or 
"best-first") is chosen, allowing the designer's  
requirements to be used as the heuristics. 
2.3. The Evaluator: Knowledge 
Representation 
In order for the Evaluator to use the information in 
the knowledge base, the knowledge must be  
represented in a form that is easy to store, find, extract, and 
possibly modify. TYSES uses a production system 
chosen for its modularity and expandability. This 
knowledge representation consists of a rulehase, &  
context, and an interpreter. The rulebase contains  
productions in the form of situation-action pairs, or if-then 
rules: if the situation occurs, then the action is  
performed. 
The context holds the information about the current 
state. In TYSES, this would contain Mvv, the number 
of links, and the degrees of freedom. Also, the rating 
of the current state is initialized to the maximum  
rating, determined by summing all the ratings assigned to 
each of the rules in the rulebase. 
The interpreter does the evaluating. It searches the 
Erdman, Thompson, and Riley 205 
Table 1. Sample TYSES Session 
How many solutions should I search for? 2 
(TYSES) 
Welcome to TYSES. Are you an expert? No 
Terminal type? Nongraphics 
Do you want to specify the maximum number of inputs? Yes 
Maximum number of inputs: 1 
Any other restrictions on the inputs? Yes 
— THE INPUT MUST BE GROUNDED. 
Weight (1-10)? 7 
— THE INPUT MUST BE A SLIDER. 
Weight (1-10)? 6 
-^OK 
What is the number of outputs? 
one of: 
1 
2 
3 
4 
5 
6 
What is the number of outputs? 1 
Enter the order of the path traced by output 1: 1 
Any other restrictions on the outputs? Yes 
— THE OUTPUT LINK MUST BE CONNECTED TO A 
PRISMATIC JOINT. 
Weight (1-10)? 10 
— THE OUTPUT MUST BE GROUNDED. 
Weight (1-10)? 9 
— OK 
Do you want to specify the maximum number of links? No 
Any restriction on the types of joints? Prismatics and 
revolutes only 
Any other requirements? Yes 
— AT LEAST 6 LINKS. 
Weight (1-10)? 6 
— AT LEAST 2 LOOPS. 
Weight (1-10)? 6 
-» THE LOOP WITH THE INPUT SHOULD NOT 
CONTAIN THE OUTPUT. 
Weight (1-10)? 7 
— END 
206 Robot and Gripper Kinematic Topology 
Do you want ONLY solutions that COMPLETELY fulfill 
your requirements? Yes 
What would you like to see while I'm searching? Dots? 
[confirm] 
Searching... 
rulebase for productions, looking at each production's 
"if" part to see if it is true according to the context. If 
it is true, the production is "fired" by determining if 
the "then" part is true for the given context. If it is 
true, the weight the designer assigned to this rule is 
subtracted from the current rating; otherwise, the 
weight is added. In this way, rules that don't apply 
have no effect, and rules that apply but are not true 
for a given topology have a negative effect. By  
continually firing productions, the interpreter can rate a 
topology from zero (all requirements satisfied) to some 
maximum (no requirements satisfied). 
2.4. The Sketcher 
The Sketcher is a component in the program that 
sketches the topologies on the screen. The Sketcher is 
given the Mvv adjacency matrix and assigns random 
dimensions to the topology. It then places the joints on 
the screen in such a way as to make the mechanism 
look balanced and with no crossed edges. Then the 
joints are connected, and ternary and quaternary links 
are filled in solid. 
Users have the option of redrawing the mechanism 
with different random dimensions or they can move 
the joints around themselves. Further description of 
the complete sketching algorithm can be found in 
Olson etal. (1984). 
3. Type Synthesis of a Gripper Mechanism 
As an example of how expert systems play a role in 
type selection, we will use TYSES to select topologies 
for gripper mechanisms for robots. We will intention- 
Fig. 4. A The graph of the 
Stephenson linkage. B The 
kinematic diagram of the 
linkage. C Its  
implementation in a robot gripper. 
Fig. 5. A The graph of a 
Watt six-bar linkage. B The 
kinematic diagram. C Its 
use in a robot gripper. 
(A) GRAPH 
(B) KINEMATIC DIAGRAM 
(B) KINEMATIC DIAGRAM 
ARM ( | Cj 
GRIPPER 
CONTROL 
(C) MECHANISM 
ARM ( | d\ ) 
CONTROL 
GRIPPER 
(C) MECHANISM 
ally point the search toward a basic solution, since 
TYSES is still a prototype system. 
Requirements 
1. Low-cost design 
2. Easy to manufacture 
3. Reliable design 
4. Symmetric straight line outputs 
5. Adjustable control 
6. Input slider on robot arm 
Requirements 1 -3 suggest use of pin and slider 
joints only. Requirement 4 dictates an output slider 
and only the need to design one side of the  
mechanism. The fifth requirement indicates that both sides 
have two degrees of freedom, as well as suggesting 
more than a single-loop mechanism. Also, the input is 
a slider (linear actuator). 
The statements typed into TYSES based on the 
interpretation of these requirements are shown in 
Table 1. TYSES allows both graphical (Tektronix 4112 
terminal) or teletype terminal interaction. In order to 
get quick hard copy, the nongraphics option is used 
here. The "nonexpert" option is chosen and one input 
prescribed (with more than one loop, an intermediate 
pivot is planned to be used as an adjustable degree of 
freedom). The program interprets the typed request 
"The Input Must Be Grounded" as "Input Adjacent 
Ground." All requests by the user follow the arrows or 
question marks. 
Figures 4 and 5 show two mechanisms that satisfied 
the requirements—a Stephenson and a Watt-type 
six-bar linkage (Sandor and Erdman 1984). The graph, 
kinematic diagram, and an unsealed sketch of the 
mechanism (both sides) are shown for both solutions. 
3.1. Discussion 
The first mechanism (the Stephenson) is felt to be the 
superior mechanism. The output is attached to ternary 
links, giving stronger support to the gripper. If the 
gripper is impacted for some reason, these ternaries 
will take most of the force. The control on the  
Stephenson is further from the output than on the Watt. 
This allows finer control on the Stephenson since the 
control is not directly connected to the link that drives 
the output. It is also felt that better transmission 
angles could be achieved with the Stephenson without 
Erdman, Thompson, and Riley 207 
having awkward dimensions and a clumsy gripper. 
This is because the link driving the output motion is 
not grounded to the arm; there is more freedom when 
determining the best link dimensions. 
4. Summary 
Type selection of mechanisms is a critical part of the 
mechanism design process. Choice of robot or gripper 
topology using an expert system designed not only to 
allow enumeration of possible solutions but also  
functionality can be a powerful tool. A sample set of  
functional requirements for a gripper yielded two possible 
solution linkages that could be optimized dimension- 
ally. The same procedure could also be used on the 
robot itself to customize it for its application. 
Acknowledgments 
The authors gratefully acknowledge the use of the 
facilities of the Productivity Center at the University 
of Minnesota. Thanks to Phyllis Novotny for her skill 
in preparing this manuscript. 
References 
Chase, T. R. 1985 (Oct. 16, Kansas City, Mo.). The WATT 
I parallel and rectilinear motion linkage. Proc. 9th OSU 
Applied Mechanisms Conf. 
Chase, T. R., and Roberts, T. R. 1985 (Aug., Boston, Mass.). 
Computer aided kinematic synthesis of a parallel jaw 
robot gripper. Proc. 1985 ASME Int. Computers in Eng. 
Conf. 1:157-163. 
Chen, F. Y. 1982. Gripping mechanisms for industrial robots 
— an overview. Mechanism and Machine Theory 
17(5):299-311. 
Datseris, P., and Palm, W. 1985 (June). Principles on the 
development of mechanical hands which can manipulate 
objects by means of active control. J. Mechanisms,  
Transmissions, and Automation in Design 107:148- 156. 
Dobrjanskyj, L., and Freudenstein, F. 1967 (Feb.). Some 
applications of graph theory to the structural analysis of 
mechanisms. / of Eng. for Industry 89:153 - 158. 
Freudenstein, F., and Maki, E. R. 1979 (Sept.). The creation 
of mechanisms according to kinematic structure and 
function. General Motors Research Publication GMR-3073. 
Freudenstein, F., and Maki, E. R. 1982 (Sept.). Development 
of an optimum variable-stroke internal-combustion engine 
mechanism from the viewpoint of kinematic structure. 
ASME 82-DET-29. 
Hain, K. 1957 (Purdue Univ.). Trans. 4th Conf.  
Mechanisms, pp. 84-104. 
Hayes-Roth, F., Waterman, D. A., and Lenat, D. B., eds. 
1983. Building expert systems. Vol. I. Reading, Mass.: 
Addison-Wesley. 
Olson, D. G., et al. 1984 (July). An algorithm for automatic 
sketching of planar kinematic chains. J Mechanisms, 
Transmissions, and Automation in Design 107:106- 111. 
Sandor, G. N., and Erdman, A. G. 1984. Advanced  
mechanism design: analysis and synthesis; volume 2. Englewood 
Cliffs, N.J.: Prentice-Hall. 
Thompson, T. R., Riley, D. R., and Erdman, A. G. 1985 
(Aug., Boston, Mass.). An expert systems approach to type 
synthesis of mechanisms. Proc. 1985 ASME Computer 
Engineering Conf 2:7'1 -75. 
Volmer, J. 1979 (Montreal, Canada) Proc. 5th World  
Congress on the Theory oj Machines and Mechanisms. 1:341 - 
346. 
208 Robot and Gripper Kinematic Topology 
Contributors 
Atul Bajpai 
General Motors Technical Center 
Warren, Michigan 
V. Parenti Castelli 
Department of Mechanical Engineering 
University of Bologna 
Bologna, Italy 
Raymond J. Cipra 
School of Mechanical Engineering 
Purdue University 
West Lafayette, Indiana 
Arthur G. Erdman 
Productivity Center 
Department of Mechanical Engineering 
University of Minnesota 
Minneapolis, Minnesota 
Z. C. Lai 
Mechanical, Aerospace and Nuclear Engineering 
University of California 
Los Angeles, California 
David J. LeBlanc 
School of Mechanical Engineering 
Purdue University 
West Lafayette, Indiana 
Chih-Chung Daniel Lin 
Department of Mechanical Engineering 
Columbia University 
New York, New York 
F. L. Litvin 
Department of Mechanical Engineering 
University of Illinois at Chicago 
Chicago, Illinois 
E. F. Fichter 
Industrial Engineering Department 
Oregon State University 
Corvallis, Oregon 
J. M. McCarthy 
Department of Mechanical Engineering 
University of California 
Irvine, California 
Ferdinand Freudenstein 
Department of Mechanical Engineering 
Columbia University 
New York, New York 
G. Naganathan 
Robot Design Center 
Oklahoma State University 
Stillwater, Oklahoma 
K. C. Gupta 
Department of Mechanical Engineering 
University of Illinois at Chicago 
Chicago, Illinois 
Theodore W. Nye 
School of Mechanical Engineering 
Purdue University 
West Lafayette, Indiana 
C. Innocenti 
Department of Mechanical Engineering 
University of Bologna 
Bologna, Italy 
A. Kumar 
A.B. Chance Company 
Centralia, Missouri 
Mayank S. Patel 
Electronic Data Systems 
Goleta, California 
B. Paul 
Department of Mechanical Engineering and Applied 
Mechanics 
University of Pennsylvania 
Philadelphia, Pennsylvania 
209 
Richard P. Paul 
Computer and Information Science Department 
University of Pennsylvania 
Philadelphia, Pennsylvania 
G. R. Pennock 
School of Mechanical Engineering 
Purdue University 
West Lafayette, Indiana 
Donald R. Riley 
Productivity Center 
Department of Mechanical Engineering 
University of Minnesota 
Minneapolis, Minnesota 
J. Rosa 
Department of Mechanical Engineering and Applied 
Mechanics 
University of Pennsylvania 
Philadelphia, Pennsylvania 
Bernard Roth 
Department of Mechanical Engineering 
Stanford University 
Stanford, California 
George N. Sandor 
Department of Mechanical Engineering 
University of Florida 
Gainesville, Florida 
A. H. Soni 
Robot Design Center 
Oklahoma State University 
Stillwater, Oklahoma 
M. M. Stanisic 
Department of Mechanical Engineering 
University of Illinois at Chicago 
Chicago, Illinois 
Thomas Thompson 
Productivity Center 
Department of Mechanical Engineering 
University of Minnesota 
Minneapolis, Minnesota 
M. J. Tsai 
Department of Mechanical Engineering 
The Ohio State University 
Columbus, Ohio 
R. Vijaykumar 
Department of Mechanical Engineering 
The Ohio State University 
Columbus, Ohio 
K. J. Waldron 
Department of Mechanical Engineering 
The Ohio State University 
Columbus, Ohio 
Tzu-Chen Weng 
Department of Mechanical Engineering 
University of Florida 
Gainesville, Florida 
Yongxian Xu 
Department of Mechanical Engineering 
University of Florida 
Gainesville, Florida 
D. C. H. Yang 
Mechanical, Aerospace and Nuclear Engineering 
University of California 
Los Angeles, California 
Zhang Yi 
Department of Mechanical Engineering 
University of Illinois at Chicago 
Chicago, Illinois 
Hong Zhang 
Computer and Information Science Department 
University of Pennsylvania 
Philadelphia, Pennsylvania 
210 Contributors 
