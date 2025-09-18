# Mass-Spring Pendulum Simulation  

## 📌 Project Overview  
This project investigates the mass-spring pendulum system using analytical derivation, MATLAB simulation, and ADAMS software modeling.  
The system consists of two masses, a spring, and a pendulum linkage, leading to a two degrees of freedom (DOF) nonlinear dynamic system.  

The study includes:  
1. Derivation of governing motion equations using Newton’s second law.  
2. MATLAB implementation of the equations with numerical solvers.  
3. Analysis of displacement, angular motion, and velocities over time.  
4. Verification of results using ADAMS multibody simulation software.  

---

## 🎯 Objectives  
- Derive equations of motion for a mass-spring pendulum with 2 DOF.  
- Implement MATLAB codes for numerical simulation.  
- Compare results between different sets of initial conditions.  
- Validate system dynamics using ADAMS.  
- Plot variations of displacement, velocity, and angular motion over time.  

---

## 🛠 Tools & Software  
- MATLAB – Numerical solution of ODEs and plotting results.  
- ADAMS – Multibody dynamics simulation for validation.  
- Analytical Modeling – Derivation of motion equations.  

---

## 📐 Methodology  

### 1. Analytical Modeling  
- Defined positions, velocities, and accelerations in Cartesian coordinates.  
- Applied Newton’s second law to derive governing differential equations.  
- Reduced equations to a 2 DOF system (x and θ).  

### 2. MATLAB Simulation  
- Implemented equations using odeToVectorField and ode45.  
- Simulated system response for two sets of initial conditions.  
- Plotted displacement, angular variation, and velocities.  

### 3. ADAMS Simulation  
- Built the pendulum and spring system using rigid bodies and joints.  
- Added spring force and simulated system dynamics.  
- Compared results with MATLAB outputs for verification.  

---

## 📊 Results  
- Motion equations successfully simulated in MATLAB.  
- System response varied significantly with different initial conditions.  
- ADAMS simulation confirmed MATLAB results.  
- Observed nonlinear coupling between pendulum motion and spring extension.  

### Simulation Outputs
- ![Angular Motion θ vs. Time](Plots%20And%20Graphs/MatLab/Theta%20For%20First%20Conditions.jpg)
- ![Angular Velocity dθ/dt vs. Time](Plots%20And%20Graphs/MatLab/Theta%20Dot%20For%20First%20Conditions.jpg)
- ![Spring Displacement x vs. Time](Plots%20And%20Graphs/MatLab/X%20For%20First%20Conditions.jpg)
- ![Spring Velocity dx/dt vs. Time](Plots%20And%20Graphs/MatLab/X%20Dot%20For%20First%20Conditions.jpg)

---

## 📂 Repository Structure


├── ADAMS # ADAMS files

├── Matlab/ # MATLAB codes for mass-spring pendulum

├── Plots And Graphs/ # Simulation plots (θ, θ_dot, x, x_dot)

└── README.md # This file

---

## 🔬 Applications  
- Educational use in vibration and dynamics courses.  
- Demonstrating coupled DOF systems in mechanics.  
- Multibody dynamics validation with MATLAB & ADAMS.  
- Useful in robotics and mechanical system design.  

---

## 👨‍🎓 Authors  
- Mohammad Mahdi Khademi  
- Negar Naghavian 
- Supervised by: Dr. Majid Rajabi  

Course: Engineering Dynamics

---

## 📖 References  
- Standard textbooks on dynamics and vibrations.  
- MATLAB and ADAMS documentation.  
- Derived equations from course project.
