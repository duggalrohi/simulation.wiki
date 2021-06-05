# Waiwera

These problems follow waiwera repository benchmark tests. [benchmark tests](https://pangea.stanford.edu/ERE/pdf/IGAstandard/SGW/2018/Croucher.pdf)

## Boiling column test problem
This is a small 1-D vertical column model (1 km deep, with 10 cells measuring 100 m on each side) which mimics some of the basic behaviour of a geothermal system. Atmospheric conditions (1 bar, 20 °C) are applied at the top and hot water (240 °C) is injected at the bottom at 10 kg/s. When run to steady state, a steam zone develops in the uppermost cells.

The model is run from 20 °C isothermal hydrostatic initial conditions (i.e. the steady-state solution without hot water injection). It uses IFC-67 water thermodynamics, rock permeability 10e−13 m2, porosity 0.1 and linear relative permeability curves. Steady state is considered achieved at time 10e15 s.

![](https://github.com/duggalrohi/simulation/blob/b5c46af89f7b9a018da06621f74a9c35b67a9fd4/images_conceptual_models/benchmark_problems/boiling_column_test_problem.jpg)
[boiling column test problem](https://www.sciencedirect.com/science/article/pii/S0098300419310088?via%3Dihub)

## CO2 column problem
To demonstrate Waiwera’s CO2 modelling capability, we attempted to reproduce the one-dimensional column model. The column is 1 km deep with a caprock zone (permeability 0.5 mD) extending to 300 m depth, below which the reservoir has permeability 20 mD. Atmospheric boundary conditions at 10 °C are applied at the surface. Heat and mass are injected at the bottom (2 kg/s per km, with enthalpy 1300 kJ/kg) and the model is run from isothermal hydrostatic initial conditions (with no CO2) to time, at which point steady state is considered to have been reached.

The original authors ran the model using the MULKOM simulator for five cases with increasing CO2 mass fraction in the injected fluid: 0, 0.1%, 1%, 5% and 20%. Results for three different relative permeability functions were given. The mesh cell size was not stated, but is estimated at 50 m from the resolution of output in the original plots.

![](https://github.com/duggalrohi/simulation/blob/61a5cf5438be1ad3b121513d70bc1a81d8c10841/images_conceptual_models/benchmark_problems/co2_column.jpg)
[co2 column problem](https://www.sciencedirect.com/science/article/pii/S0098300419310088?via%3Dihub)

## 1-D 1 km vertical column
The model domain for the problem is a onedimensional vertical column, 1 km deep, starting from isothermal hydrostatic conditions at a temperature of 20°C. Atmospheric pressure and temperature boundary conditions are applied at the top, and hot water with enthalpy 376.9
kJ/kg (corresponding to approximately 90°C temperature) is injected at 10 kg/s at the bottom. Here we calculate the changing pressure and temperature profiles for this problem on a simple grid of 10 cells, with side length 100 m in each direction

![1-D_1km_vertical_column](https://github.com/duggalrohi/simulation/blob/f7a0c71646cfdb296a7846b0243ff185a9b17b04/images_conceptual_models/benchmark_problems/1-D_1km_vertical_column.png)

[see problem description and results](https://www.geothermal-energy.org/pdf/IGAstandard/NZGW/2015/71_Croucher.pdf)

## MINC column production test
We  created  a  MINC  benchmark  test,  setting  up  a  simple  MINC  production  model  on  a  10-cell  1-D  vertical  column mesh. The model mesh extends from elevation 0 m down to -1000 m. Hot water at 240 °C is injected into the base of the model at  10e-3  kg/m2/s  and  atmospheric  boundary  conditions  are  applied at the top (1 bar, 20°C). The single-porosity rock has permeability  100  mD  and  porosity  0.1.  Linear  relative  permeability  curves  and  a  pure  water  equation  of  state  are  used.   The   steady-state   solution   contains   a   steam   zone   extending over the upper 300 m of the mesh.  For the production run, fluid is extracted at 2.5×10e-3 kg/m2/s from a single well at elevation -350 m. MINC processing is applied  between  elevations  -100  m  down  to  -600  m.  Two levels of matrix rock cells are added with volume fractions of  0.3  and  0.6,  so  the  fracture  volume  fraction  is  0.1. Three  sets  of  fracture  planes  are  used,  with  fracture  spacing  5  m.  The fracture rock has permeability 100 mD and porosity  0.5, while  the  matrix  rock  has  permeability    0.001  mD  and  porosity 0.056. The production simulation is run for 90 days, with the time step set initially to 0.5 days and not allowed to exceed 3 days.

![minc_1-D_1km_vertical_column](https://github.com/duggalrohi/simulation/blob/cf0587eb3b941dc308f34dcc5ed2a7ed6582120f/images_conceptual_models/benchmark_problems/minc_1-D_1km_vertical_column.png)

[MINC column production test](https://www.geothermal-energy.org/pdf/IGAstandard/NZGW/2019/042.pdf)

## Parallel strong scaling test
For good strong scaling behaviour, the problem must be large enough to benefit from parallelisation. This    model    simulates  production  from  a  simplified  3-D  geothermal  reservoir. The original mesh is very coarse, containing only 125  cells.  We  created  a  refined  version  by  decreasing  the  horizontal  cell  size  from  1000  ×  800  m  to  62.5  ×  62.5  m,  increasing the depth of the model from 1.8 km to 3 km, and increasing the number of layers from 5 to 160. This gives a mesh with 819,200 cells.

We also altered the rock structure and boundary conditions of  the  model  to  give  a  steady-state  solution  with  a  single  upflow  near  one  corner.  Atmospheric  boundary  conditions  are retained over the top surface, and at the base of the model inflow   boundary   conditions   are   applied,   with   water   at   enthalpy 1250 kJ/kg injected at 0.04 kg/km2/s in the outfield, 2.4    kg/km2/s  under  the  upflow,  and  0.64    kg/km2/s  in  between.

The original model contained only one production well, but with  a  highly  refined  mesh  it  is  necessary  to  spread  the  production  over  multiple  wells,  otherwise  pressures  will  approach zero as production proceeds.  We used a total of 72 production  wells  evenly  distributed  over  a  production  area  750 m ×  750 m in the horizontal and 100 m thick. The total production   rate   was   24   kg/s   at   the   beginning   of   the   simulation, increasing to 60 kg/s after 2 years, 96 kg/s after 4  years  and  144  kg/s  after  6  years.  10  years  of  production  were simulated with a constant model time step size of 0.05 years (total 200 time steps).

[parallel strong scaling test](https://www.geothermal-energy.org/pdf/IGAstandard/NZGW/2019/042.pdf)

## Problem 1: Avdonin model
This   is   a   one-dimensional   radial   problem   with   steady single-phase  flow  and  unsteady  heat  transport.  Water  at temperature  160°C  is  injected  at  100  kg/s  into  a  170°C reservoir.  An  analytical  solution  (assuming  constant  fluid density,   viscosity   and  heat  capacity)  was  published  by Avdonin (1964).

![problem1](https://github.com/duggalrohi/simulation/blob/79ff9aaad23053e53c6039a459d6ed9028ed505d/images_conceptual_models/benchmark_problems/problem1.png)

[Problem 1](https://www.geothermal-energy.org/pdf/IGAstandard/NZGW/2017/056_Croucher-Final.pdf)

## Problem 2: Radial well test
This   is   again   a   one-dimensional   radial   problem,   but simulates  production.  There  are  three  different  cases:  case (a)  simulates  single-phase  flow,  while  cases  (b)  and (c) simulate   two-phase   flow.   In   case   (c)   a   flashing   front develops and propagates away from the well. For cases  (b) and  (c)  a  semi-analytical  similarity  solution  is  available (O’Sullivan,  1981).  We  simulated  all  three  cases,  but  for the  sake  of  brevity  present  only  the  results  for  the  most demanding case (c) here.

We  used  a  slightly  modified  version  of  the  mesh  specified in   the   original   study.   The   original   mesh   specified   the positions of the “nodes”. However,  it  is not geometrically possible to construct a finite-volume mesh with cell centres at  the  specified  nodal  positions.  The  original  mesh  also used a relatively coarse discretisation near the well (the first cell having 0.5 m radial size). We used a mesh with slightly smaller  innermost  radial  mesh  sizes of  0.3,  0.4  and  0.6  m, and  increasing  logarithmically  after  that,  with  a  total  of  33 cells as opposed to the original 26.

![problem2](https://github.com/duggalrohi/simulation/blob/3fdbdb6fbde98097c9861c9a92123937480d6fcd/images_conceptual_models/benchmark_problems/problem2.png)

[Problem 2](https://www.geothermal-energy.org/pdf/IGAstandard/NZGW/2017/056_Croucher-Final.pdf)

## Problem 4: Expanding two phase zone
This  is  a  one-dimensional  vertical  model,  2  km  deep,  with an initially hydrostatic water column disturbed by constant-rate  mass   withdrawal  from  the  bottom  over  a   40-year period. The upper half of the model has lower permeability, and  the  initial  temperature  profile  is  piecewise  linear  with temperatures  of  310°C  at  the  bottom,  290°C  in  the  middle and  10°C  at  the  top.  This  problem  is  sufficiently  complex that   there   is   no   analytical   or   semi-analytical   solution available. Hence  we  compare  the  Waiwera  results  with those from the S-Cubed and AUTOUGH2 simulators.

![problem4](https://github.com/duggalrohi/simulation/blob/08df09b585972b423c0d67954c7f581858c954de/images_conceptual_models/benchmark_problems/problem4.png)

[Problem 4](https://www.geothermal-energy.org/pdf/IGAstandard/NZGW/2017/056_Croucher-Final.pdf)

## Lumped parameter CO2 problem
This  simple  problem  was  described  by  O’Sullivan  et  al. (1985)   and   effectively   simulates   the   effect   of   CO2 on depletion  from  a  lumped  parameter  model.  It  provides  a simple but useful first benchmark for testing a simulator’s water-CO2mixture thermodynamics.The  single  1  m3cell  is  initially  at  temperature  260°C, vapour saturation 0.2 and CO2 partial pressure 30 bar. Fluid is  produced  at  a  constant  rate  of  5  kg/s.  Two  different  sets of  relative  permeability  curves  were  used  to  show  their effect  on  the  solution;  for  our  benchmarking  purposes  we simulated only the case using the Corey curves.

![one_cell_co2_lumped](https://github.com/duggalrohi/simulation/blob/29d12bfd13d2d11bbc28e876395f941581157ccd/images_conceptual_models/benchmark_problems/one_cell_co2_lumped.png)

[Lumped co2](https://www.geothermal-energy.org/pdf/IGAstandard/NZGW/2017/056_Croucher-Final.pdf)

## CO2 column problem
For  a  more  complex  CO2 test  we  used  the  vertical  column steady-state  model  from  O’Sullivan  et  al.  (1985).  The column is 1 km deep with a caprock zone (permeability 0.5 mD)  extending  to  a  depth  of  300  m,  below  which  is  a reservoir   zone   with   permeability   20   mD.   Atmospheric conditions  at  10°C  are  prescribed  at  the  top,  and  heat  and mass  are  injected  at  the  bottom  (2  kg/s  per  km2,  with enthalpy  1300  kJ/kg).  The  model  is  run  from  isothermal hydrostatic  initial  conditions  (with  no  CO2)  to  a  steady state.

O’Sullivan  et  al.  (1985)  presented  results  from  the MULKOM  simulator  for  five  cases  with  increasing  CO2 content in the injected fluid. However it is not entirely clear how much CO2 was injected  in each case.  Their figures  10 and   11   indicate   that   the   cases   corresponded   to   partial pressures  of  CO2 of  0,  0.1,  1,  5  and  20  bar,  but  the  text suggests  that  these  values  may  have  referred  to  percentage mass   fractions   of   injected   CO2.   The   reported   partial pressures at the bottom of the model are also not consistent with the labelled values of input partial pressure.

![co2_caprock_vap_sat](https://github.com/duggalrohi/simulation/blob/78fedb282d3792c899d285c7ee12204a92aa09cc/images_conceptual_models/benchmark_problems/co2_caprock_vap_sat.png)

[co2 column](https://www.geothermal-energy.org/pdf/IGAstandard/NZGW/2017/056_Croucher-Final.pdf)

## One dimensional infiltration problem
This problem, taken from the TOUGH user’s guide (Pruess, 1987)   is   an   isothermal   air-water   problem   simulating infiltration  into a horizontal tube of partially saturated soil. A semi-analytical solution is available. The  model  mesh  is  only  20  cm  long,  with  0.5  cm  cells. Pressure  and  temperature  boundary  conditions  are applied at  the  left-hand  end,  and  the  initial  vapour  saturation  is specified  as  0.56  inside  the  model  domain.  Linear  relative permeability and capillary pressure functions are used.

[1-D infiltration problem](https://www.geothermal-energy.org/pdf/IGAstandard/NZGW/2017/056_Croucher-Final.pdf)

## Heat pipe problem
This  is the “radial heat pipe” problem from the TOUGH2 user   guide   (Pruess   et   al.,   1999),   which   simulates   a cylindrical  3  kW  heater  in  a  porous  medium  containing  a mixture    of    water,    steam    and    air.    A    120-cell    one-dimensional   radial   mesh   is used,   with   logarithmically increasing  cell sizes, and fluid conditions are held constant at  the  boundary  (r=  10   km).  Van  Genuchten  relative permeability and capillary pressure functions are used.

[heat pipe problem](https://www.geothermal-energy.org/pdf/IGAstandard/NZGW/2017/056_Croucher-Final.pdf)

## Problem 5: Areal flow in 2-D reservoir
Problem   5   in   the   Model   Intercomparison   Study   is   a   horizontal  2-D  flow  model,  with  regions  of  single-phase and   two-phase   flow   (Pritchett,   1981).   Convective   heat   transfer and phase transitions play important roles.The  model  domain  is  rectangular  with  dimensions  300  ×200 m (and 100 m thick). The initial pressure is uniform at 36  bar,  but  the  initial  temperature  varies  according  to  a  specified    distribution    (see    figure    3).    Pressure    and temperature are held constant at the right-hand boundary (x= 300 m), and fluid is withdrawn for 10 years at a rate of 5 kg/s  from  the  production  well  at  (x, y)  =  (62.5,  62.5)  m.  Corey’s curves are used for relative permeability.

[Problem 5](https://www.geothermal-energy.org/pdf/IGAstandard/NZGW/2016/103_Croucher_Final.pdf)

## Problem 6: Flow in 3-D reservoir
Problem   6   in   the   Model   Intercomparison   Study   is   an   idealised  3-D  geothermal  reservoir,  with  single-phase  fluid  at depth, overlain by a two-phase zone and a colder single-phase  zone  near  the  surface  (Pruess,  1981).  Production  occurs  below  the  steam  zone  at  a  stepped  rate,  increasing  every  two  years.  The  model  parameters  are  chosen  so  that  boiling occurs at the well after approximately four years of production,  and  there  is  counter-flow  between  rising  steam  and  the  liquid  water  being  drawn  down  towards  the  well.  After  six  years,  the  increasing  production  rate  causes  the  pressure in the well to approach zero.The model grid, covering an area of 4 × 5 km and extending to  a  depth  of  1.8  km,  is  very  coarse  by  today’s  standards,  containing  only  125  cells.  There  are  two  rock  types,  with  lower  permeabilities  assigned  to  the  top  and  bottom  layers  and  higher  permeabilities  in  between.  Corey’s  curves  are  used  for  relative  permeability.  The  initial  conditions  have  prescribed temperatures in all layers (saturations in the two-phase  zone)  and  pressures  assigned  to  approximate  liquid  hydrostatic  conditions.  Pressure  and  temperature  boundary  conditions  are  applied  at  the  top  and  bottom  of  the  model,  and also along one lateral boundary.

[Problem 6](https://www.geothermal-energy.org/pdf/IGAstandard/NZGW/2016/103_Croucher_Final.pdf)

## Demonstration problem
We present here results from running the new simulator on a  simple  test  problem,  to  demonstrate  some  of  its  current  capabilities.  The  model  domain  for  the  problem  is  a  one-dimensional  vertical  column,  1  km  deep,  starting  from  isothermal hydrostatic conditions at a temperature of 20°C. Atmospheric pressure and temperature boundary conditions are  applied  at  the  top,  and  hot  water  with  enthalpy  376.9 kJ/kg  (corresponding  to  approximately  90°C  temperature)  is injected at 10 kg/s at the bottom.Here  we calculate  the  changing pressure  and  temperature  profiles  for  this  problem  on  a  simple  grid  of  10  cells,  with  side  length  100  m  in  each  direction,  using  both  the  new  code  and  TOUGH2  for  comparison.  For  our  code,  we  selected   the   IFC-67   thermodynamic   formulation   and   backward   Euler   time   stepping,   for   consistency   with   TOUGH2.The  initial  hydrostatic  conditions  for  both  simulators  are  computed  using  TOUGH2,  by  removing  the  source  term  and running to a steady state (time 1014 s). Figures 1 and 2 show  the  modelled  pressures  and  temperatures  for  the  injection  simulation  at  times  107  s,  108  s  and  109  s.  The  results  from  the  two  simulators  are  identical,  within  the  precision  limitations  of  the  fixed-format  TOUGH2  output,  showing the column of initially cold water heating up as the hot  water  is  injected,  and  the  pressure  profile  altering  as  a  result of the lower density of the warmed fluid.

[Demonstration problem](https://www.geothermal-energy.org/pdf/IGAstandard/NZGW/2015/71_Croucher.pdf)