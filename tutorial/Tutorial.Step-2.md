# Step 2: Building a simple forward simulation

## Summary
In this tutorial we will build a simple forward simulation having one component.
The complete code is saved in [examples/forward/singleComponentLangmuir.m](https://github.com/modsim/CADET/blob/master/src/cadet-mi/examples/forward/singleComponentLangmuir.m).

## Step by step

Performing a forward simulation comprises several steps:
* Setting up the model including all parameters
* Setting up the discretization
* Setting up the simulator
* Running the simulation

### Setting up the model

It is convenient to use functions instead of scripts for several reasons (e.g., you do not have to worry about your workspace).
We, therefore, start by declaring a function `singleComponentLangmuir` and place a small explaining comment under the declaration.
```matlab
function singleComponentLangmuir()
%SINGLECOMPONENTLANGMUIR Simple single component Langmuir simulation
```
We need to create the model and specify its parameters.
Since we want to use the General Rate Model, an object of class `ModelGRM` is created and saved in the variable `model`.
```matlab
    model = ModelGRM();
```
Although the order of the parameter specification does not matter, it is reasonable to first specify the number of chemical components in the system.
```matlab    
    % General
    model.nComponents = 1;
```
In this case we only have one component.
Next, we are going to specify the initial conditions (concentration of the components in the mobile and stationary phases).
These concentrations are entered as vectors where each entry gives the concentration for the corresponding component.
```matlab
    % Initial conditions
	model.initialMobileConcentration = [0.0];  % mol / m^3 (interstitial volume)
    model.initialSolidConcentration = [0.0];   % mol / m^3 (solid phase)
```
The units for the different fields and quantities are given in the manual, which resides in your cadet directory.

We now set the parameters related with transport and column geometry.
Again, the units are given in the manual and only repeated here for convenience.
```matlab    
    % Transport
    model.dispersionColumn          = 5.75e-8;     % m^2 / s (interstitial volume)
    model.filmDiffusion             = [6.9e-6];    % m / s
    model.diffusionParticle         = [6.07e-11];  % m^2 / s (mobile phase)
    model.diffusionParticleSurface  = [0.0];       % m^2 / s (solid phase)
    model.interstitialVelocity      = 5.75e-4;     % m / s

    % Geometry
    model.columnLength        = 0.014;   % m
    model.particleRadius      = 4.5e-5;  % m
    model.porosityColumn      = 0.37;
    model.porosityParticle    = 0.75;
```
Note that film, particle, and surface diffusion are all component-specific, i.e., they are vectors of length `model.nComponents`.
Setting the binding model requires some more typing.
```matlab
    % Adsorption
    model.kineticBindingModel = true;
    model.bindingModel = MultiComponentLangmuirBinding();
    model.bindingParameters.MCL_KA         = [1.14];    % m^3 / (mol * s)   (mobile phase)
    model.bindingParameters.MCL_KD         = [0.002];   % 1 / s 
    model.bindingParameters.MCL_QMAX       = [4.88];    % mol / m^3   (solid phase)
```
First, we decide if we want to use the rapid-equilibrium assumption in the binding model (`model.kineticBindingModel = true`), which is not the case here (dynamic binding).
Second, the binding model itself is selected by assigning an object of the `MultiComponentLangmuirBinding` class to `model.bindingModel`.
The available binding models are listed (as files) in the bindings directory of your cadet folder.
Last, the parameters for the binding models are set (`MCL_KA`, `MCL_KD`, and `MCL_QMAX`).
The parameters of a binding model are described in the manual.
For the Langmuir model, the KA, KD, and QMAX parameters have to be set for each component (they are vectors of length `model.nComponents`).

At this point we have the initial conditions, the geometry, the transport parameters, and binding model in place.
The only thing left is the inlet specification.
Let us have a look, before discussing it in detail.
```matlab
    % Inlet
    model.nInletSections = 1;
    model.sectionTimes = [0.0 10000];  % s
    model.sectionContinuity = false(model.nInletSections-1,1);
    
    model.sectionConstant       = zeros(model.nComponents, model.nInletSections);
    model.sectionLinear         = zeros(model.nComponents, model.nInletSections);
    model.sectionQuadratic      = zeros(model.nComponents, model.nInletSections);
    model.sectionCubic          = zeros(model.nComponents, model.nInletSections);

    % Sec 1
    model.sectionConstant(1,1)  = 7.14e-3;  % mol / m^3  (interstitial)
```
First, the number of inlet sections is set.
A section typically corresponds to an operating step (load, wash, elute etc.), but is also used to indicate changes or discontinuities in parameters.
The start and end times of a section are given in the `model.sectionTimes` vector.
It should always start at `0` and contains `model.nInletSections + 1` values, i.e., the `i`th section goes from `sectionTimes(i)` to `sectionTimes(i+1)`.

The `sectionContinuity` indicates whether a transition from one section to the next is continuous in both the inlet and the parameters.
It has `nInletSections - 1` number of values, since there is one less transition than there are sections.
If you are unsure about the continuity, just leave it at false.
The continuity is used in CADET's time integrator which needs to decide whether to restart on entering a new section.
If the transition is continuous, the time integrator can try to step over the transition without restarting, thus saving some computation time (since the restart is costly).

In the next part of the code, the inlet coefficients are initialized to zero.
CADET uses a third degree piecewise polynomial (spline in the continuous case) for each component, where the pieces are given by the sections.
On each section `[ t_i,  t_{i+1} ]` a cubic polynomial `p_i` is defined:
```
p_i( t ) = d * (t - t_i)^3 + c * (t - t_i)^2 + b * (t - t_i) + a,
```
where the coefficients of the polynomial are `model.sectionConstant` (a), `sectionLinear` (b), `sectionQuadratic` (c), and `sectionCubic` (d).
Note that the constant coefficient `sectionConstant` determines the starting concentration on each section. 
The stopping concentration is given by `p_i( t_{i+1} )` or `p_{i+1}( t_{i+1} )` in case of a continuous profile.
In this example, which has only one section, the column is constantly fed with `7.14e-3 mol / m^3` all the time.

The model is now completely specified and we can go on and look at the discretization.

### Setting up the discretization

There are not many options for adapting the discretization.
The two most common ones are the number of grid cells in the column and the particles, which are also set in this examples.
There is a dedicated class for the discretization of the General Rate Model called `DiscretizationGRM`.
We create an object of this class and store it in the `disc` variable.
```matlab
    % Discretization
    disc = DiscretizationGRM();
    disc.nCellsColumn = 16;
    disc.nCellsParticle = 4;
```
After creating the `DiscretizationGRM` object, the number of grid cells in the column is set to `16` and the number of cells in the particle to `4`.
These are rather low values to make the examples run faster, since they are only for educational purposes.
In practice, much higher values are expected (say 100-200 column cells and 16-32 particle cells).
Note that the used WENO method reduces the required amount of cells drastically compared to an upwind scheme.

### Setting up the simulator and running the simulation

As we have seen before with model and discretization, the simulator is also a class which has to be instantiated.
It takes the model and discretization stored in the variables `model` and `disc`, respectively.
```matlab
    % Simulator
    sim = Simulator(model, disc);
```
The simulator is now setup completely and we could go ahead and run the simulation.
However, we have not set the time points at which we want to evaluate the solution.
This is done in the following line:
```matlab
    sim.solutionTimes = linspace(0, 10000, 1001);
```
Note that the end time must not exceed the last inlet time specified in the model.
If the time points are not set explicitly, the time integrator outputs the solution at arbitrary time points between `0` and `sectionTimes(end)`.

The last remaining step is to actually run the simulation, which is only a call to the `Simulator`'s `simulate()` function.
```matlab
    % Run
    result = sim.simulate();
```
The results of the simulation (which are by default the time points the solution is evaluated at and the outlet concentrations) are saved in the `result` variable.
The rest of the code is concerned with plotting the simulated chromatogram.
```matlab            
    plot(result.solution.time, result.solution.outlet);
    legend('Comp 1', 'Location', 'NorthWest');
    xlabel('Time [s]');
    ylabel('Outlet concentration [mol/m^3]');
    grid on;
end
```

[[tutorial-step2-scl.png]]

## Exercises

* Add a second inlet section from `10000s` to `40000s` in which no sample is fed into the column.
* Increase the length of the column and the flow rate
* Increase the desorption coefficient `MCL_KD`

## What's next?

In [[Step 3|Tutorial.Step 3]] we will demonstrate how to setup a forward simulation having two components and inlet sections.
