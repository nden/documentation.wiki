Modeling
--------

author: Nadia Dencheva, Erik Bray

date-created: 2013 October 14

date-last-revised: 

type: Standard Track

status: Discussion


Abstract
--------

This APE proposes adding a modeling framework to Astropy including multivariate  models and fitting routines. It describes the design goals and current implementation, and lists features which still need
to be implemented.

Detailed description
--------------------

The initial motivation for this work was to create a flexible framework for models and fitting, to serve as the basis for the future generalized World Coordinate System (WCS) package. However, it has been recognized that this framework is potentially useful in a more general way and hence a goal is to provide a design which does not prevent using the package in other ways, e.g. astrophysical model fitting with a variety of data types.

The subsection "Requirements And General Design" lists the design goals and the use case which led to them. The subsection "Class Design" describes the major classes and their relations. "Implementation" points to the current implementation. Features which have not been implemented yet are marked as TBI. User API and examples are given in the last subsection.

Requirements and General Design
-------------------------------

This framework consists of two major subsystems - models and fitting routines (called "fitters") - which work together but are independent. Models are not explicitly tied to fitters and adding new fitters does not require changing existing models. This is achieved by a special ``Parameters`` class which acts as a mediator between models and fitters. Furthermore optimization and statistic algorithms are independent too and fitters are constructed by combining optimization classes (called "optimizers") with statistic functions. This allows adding new models and fitters without making changes to the existing code, simply by writing functions which evaluate a model, compute statistic or provide an optimization algorithm.
Although we intend to provide a rich set of models and fitters, users should be able to easily add one if they need to.

In this framework models can be combined in various ways to create composite models which can be evaluated or fit to data. Composite models are useful for solving astrophysical problems. They are also necessary and in the core of the new generalized WCS package. Because of the complexity of matching data to the input of composite models, there exists a flexible way to map one to the other. The mapping between data and model input is useful for WCS transformations which require a change in dimensionality, for example a transformation from image to cube.

An instance of a model can represent multiple models of the same type by passing multiple sets of parameters to the model initializer ("multi-dimensional model"). An example use case is fitting a polynomial to a pixel row ("up-the-ramp") in a IR ramp observation. Currently fitting of multi-dimensional non-linear models is TBI.

For fitting purposes models support various constraints but it's up to the optimizer whether these constraints can be supported during fitting.

Fitters  provide some estimate (TBD, TBI) of the errors associated with fitting.

Models and fitters accept as parameters and input Quantities but internally work with numbers (TBI).

The framework should support models and fitters implemented in C.

Class Design
------------

There are five modules which implement this functionality:

- `core.py` contains the base classes of all models
- `fitting.py` contains fitters
- `optimizers.py` stores optimization methods
- `statistic.py` is where statistic functions are stores
- `parameters.py` contains `Parameter` and `Parameters` classes

Their role/implementation is described below in some more detail.

1. core.py

Composite Models
----------------

The base class for composite models is `_CompositeModel` which inherits from ParametricModel.

Parameters of composite models are descriptors which point to the parameters of the children models.
The names of the parameters are a concatenation of the child model parameter name, the name of the
model and the index of the model in the list of models. For example the names of the parameters of a composite model consisting of two ``Gaussian1D`` models are:

['amplitude_Gaussian1D_0', 'mean_Gaussian1D_0', 'stddev_Gaussian1D_0', 'amplitude_Gaussian1D_1', 'mean_Gaussian1D_1', 'stddev_Gaussian1D_1']

This scheme works with nested models as well. If I combine the above model with a ``Polynomial1D`` model, the names are:

['amplitude_Gaussian1D_0_SummedCompositeModel_0', 'mean_Gaussian1D_0_SummedCompositeModel_0', 'stddev_Gaussian1D_0_SummedCompositeModel_0', 'amplitude_Gaussian1D_1_SummedCompositeModel_0', 'mean_Gaussian1D_1_SummedCompositeModel_0', 'stddev_Gaussian1D_1_SummedCompositeModel_0', 'c0_Polynomial1D_1', 'c1_Polynomial1D_1']

The following types of composite models will be implemented: `SerialCompositeModel`,
`SumCompositeModel`, `DifferenceCompositeModel`, `ProductCompositeModel`,
`DivisionCompositeModel`, `IntegratorModel`.

Similarly to atomic? models, composite models have a ``parameters`` attribute which is implemented
as a descriptor and acts as a property on the composite model class. The getter property returns a
stack of all `model.parameters` attribute. The setter property reasign the `parameters`
attribute of every child model. The `parameters` attribute is what fitters change when a composite
model is fitted.

Composite models can be fitted if their `fittable` attribute is ``True``. The ``fitable`` attribute
is set to ``True`` if for all children model `model.fittable` is ``True``.
Fitting composite models with constraints is supported as well. 

##link to PR 


The base class of all models is ``Model``.

Model
-----

Class Variables
- Parameters (type ``~astropy.modeling.parameters.Parameter``) which define the model.

Instance Variables
- Models are initialized by passing parameter values to the initializer 
  These are used to evaluate the model or as initial guess if the model is fit to data.
- `parameters` atribute which is a flat array of the parameter values used in the approximation by fitters
- `liner` : boolean indicates if a model is linear in a regression sense
- `n_inputs1 : int
     specifies the number of inputs the model `eval` method takes.
- `n_outputs` : int
     specifies the nunmber of outputs the model's `eval` method returns
- `fittable` : boolean
     indicates if a model is fittable or not
-`param_dim` : int
     Number of models of the same type a particular model instance represent
- param_sets: array of shape (len(model.parameters), model.param_dim)

Methods

Fitter
------

Instance Variables

Methods

Parameters
----------

Optimizers
----------

Statistics
----------


Implementation
--------------
This section describes the current implementation in master.

Design
******

There are three core modules which implement this functionality:

- core.py contains the base classes of all models
- fitting.py contains the base class for all fitters
- parameters.py contains `Parameter` and `Parameters` classes

Their role/implementation is described below. 

The base class of all models is ``Model``.

https://github.com/astropy/astropy/blob/master/astropy/modeling/core.py#L167

It is an abstract base class which takes as
arguments a list of parameter names, number of inputs, number of outputs and the
number of parameter sets in the model. Models which are not fittable should subclass
``Model``. For each parameter in the parameter list ``Model`` attaches a property to the subclass.
Model also defines a ``param_sets`` property which returns an array of the current
values of all parameters with each set in a column.

Fittable models subclass ``ParametricModel`` or one of its derivative classes
``Parametric1DModel``

https://github.com/astropy/astropy/blob/master/astropy/modeling/core.py#L912

or ``Parametric2DModel``.

https://github.com/astropy/astropy/blob/master/astropy/modeling/core.py#L957

There is also a helper class ``Custom1DModel``

https://github.com/astropy/astropy/blob/master/astropy/modeling/functional_models.py#L1096

which is meant to facilitate creating models from user defined functions.

The ``Parameters`` class is what makes the link between models and fitters. 

https://github.com/astropy/astropy/blob/master/astropy/modeling/parameters.py#L310

It is a flat list of a model's fit parameters. A fitter takes a model as input and modifies the
list of parameters.

User API
********
The examples here assume this import statement was executed::

    >>> from astropy.modeling import models, fitting

Create a serial composite model which shifts the input in x and then applies a 2D polynomial::

    >>> offx = models.ShiftModel(-3.2)
    >>> poly2 = models.Poly2DModel(2)
    >>> serial_composite_model = SerialCompositeModel((offx, poly2), inmap=(('x'), ('x', 'y')), 
    ...                                               outmap=(('x'), ('z')))

Define and fit a model which is a sum of two gaussians::

    >>> def sum_of_gaussians(x, amplitude1=1., mean1=0., sigma1=1.,
    ...                      amplitude2=1., mean2=1., sigma2=1.):
    >>>     return (1. / (sigma1 * np.sqrt(2. * np.pi)) * np.exp(-0.5 * ((x - mean1) / sigma1)**2) +
    ...             1. / (sigma2 * np.sqrt(2. * np.pi)) * np.exp(-0.5 * ((x - mean2) / sigma2)**2))
    >>> model = models.Custom1DModel(sum_of_gaussians)
    >>> fitter = fitting.NonLinearLSQFitter(model)
    >>> new_model = fitter(x, y)


Integration with other packages in Astropy
------------------------------------------


Alternatives
------------

This section describes an alternative API and implementation.

Branches and Pull Requests for Alternatives
-------------------------------------------

https://github.com/astropy/astropy/pull/1086


Backward compatibility
----------------------

N/A

Decision Rationale
------------------

