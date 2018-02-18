These IRIS tutorials are collections of m-files and pdf files (created by publishing the m-files). Each tutorial usually includes its own master file: `read_me_first.m` and `read_me_first.pdf`. This is the best place to start.

* [Getting Started](#getting-started)
* [General Modeling Topics](#general-modeling-topics)
* [Model File Language and Preparser](#model-file-language-and-preparser)
* [Time Series Analysis and Forecasting](#time-series-analysis-and-forecasting)
* [Database and Time Series Management](#database-and-time-series-management)
* [Reporting](#reporting)
* [Other Topics](#other-topics)

----
### Getting Started
[Getting Started with the IRIS Macroeconomic Modeling Toolbox]() by Jaromir Benes
> Introduction to IRIS for beginners.

----
### General Modeling Topics

[Simple Sticky Price Business Cycle Model](https://github.com/IRIS-Solutions-Team/Tutorial-Simple-SPBC-Model/archive/master.zip) by Jaromir Benes \[[open repo](https://github.com/IRIS-Solutions-Team/Tutorial-Simple-SPBC-Model)\]
> We use a simple sticky-price business cycle model (SPBC) to illustrate a typical workflow in building and operating a small-scale DSGE for practical policy analysis and forecasting.

[OLG Model](https://github.com/IRIS-Solutions-Team/Tutorial-Optimal-Policy.git) by Jaromir Benes
> Using some of the IRIS preparser language features, we create an overlapping generation model whose number of cohorts can be flexibly changed by a parameter. We analyze its steady-state properties and dynamic simulations.

[Optimal Policy Models under Discretion and Commitment]() by Jaromir Benes
> We describe how to use IRIS to calculate two basic types of optimal policies, discretion and commitment, and run several experiments comparing the performance of both. The experiments include simulating transitory shocks, simulating permanent disinflation, and calculating policy trade-off frontiers.

[Equation-Selective Nonlinear Simulations]() by Jaromir Benes
> We simulate models in an equation-selective nonlinear mode (equivalent to perfect-foresight or stacked-time solution methods) and explain how anticipated and unanticipated shocks need to be treated in such simulations. We run a Kalman filter that uses a nonlinear prediction step based on the same simulate technique.

----

### Model File Language and Preparser

[Model File Language]() by Jaromir Benes
> We create and preparse various model file examples to illustrate the use of the IRIS preparser commands and pseudofunctions. Note that we use the `'saveAs='` option in the `model` function to save the pre-parsed model files for us to be able to look at what the pre-parser commands exactly do.

----

### Time Series Analysis and Forecasting
VAR, SVAR, BVAR, Panel VAR, VARX, FAVAR, X12/X13, HP

[Introduction to VAR Modeling in IRIS](https://github.com/IRIS-Solutions-Team/Tutorial-Introduction-to-VARs/archive/master.zip) by Jaromir Benes \[[open repo](https://github.com/IRIS-Solutions-Team/Tutorial-Introduction-to-VARs)\]
> The tutorial is an introduction into VAR modeling in IRIS. We prepare data, estimate a reduced-form VAR, check its properties, and assess the sampling uncertainty by bootstrapping. We then produce conditional and unconditional forecasts, and show how to identify a structural VAR (SVAR).

[VARs with Sign Restrictions]() by Jaromir Benes
> We show the identification of structural VARs based on sign restrictions, or other, more general, types of underdetermined identifying assumptions.

[Panel VARs]() by Jaromir Benes
> We explain the basics of panel VAR estimation and simulation in IRIS. The tutorial highlights the differences between plain VARs and panel VARs, and methods of comparing the two.

[FAVAR Forecasting]() by Troy Matheson
> We develop a factor-augmented VAR model to forecast a large number of U.S. macroeconomic indicators.

[BVAR Forecasting]() by Troy Matheson
> We develop a VAR model to forecast a number of U.S. macroeconomic indicators, and use prior restrictions (Bayesian VAR) to deal with the overfitting problem.


----

### Time Series and Database Management

----

### Reporting

[Reporting Equations]() by Jaromir Benes
> Reporting equations are an easy option how to evaluate a collection of equations in a non-simultaneous time-recursive way, i.e. equation by equation, period by period. Reporting equations can be created in three different ways: (i) as an `rpteq` object directly in an m-file or command prompt, (ii) as an `rpteq` object created by reading a separate file describing the equations, or (iii) as `!reporting_equations` in model files. This tutorial shows how to create and run reporting equations in all three ways.

[Introduction to Reporting in IRIS]() by Petar Manchev
> This tutorial is an introduction to the reporting system in IRIS. It explains the report object and its basic elements, such as tables and graphs, and shows how to publish reports to PDF. Furthermore, it illustrates somewhat more sophisticated ways how to format, modify and customize the report elements.

----

### Other Topics