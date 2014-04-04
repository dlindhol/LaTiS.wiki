LaTiS is first and foremost a [data model]. It is the simplicity of the data model that allows LaTiS to enable [data integration] and provide a unified interface to data via a [web service] or directly by any programming language in the [Java ecosystem]. The unifying data model also enables [data manipulation].

The [Scala] implementation of the LaTiS data model is evolving towards being a domain specific language ([DSL]) for [data analysis]. The initial emphasis is on [scientific datasets], which tend to represent many samples of measured or computed *dependent* variables as a function of *independent* variables. It's the ability of the LaTiS data model to represent these [Functional Relationships] that distinguishes it from most data models.

The LaTiS data model was largely inspired by, and borrows the syntax from, the [VisAD data model]. The model is designed to represent arbitrarily complex variables/parameters/datasets in terms of only three basic constructs:

* **Scalar:** A single *Variable*
* **Tuple:** A collection of *Variable*s
* **Function:** A mapping from an independent *Variable* to a dependent *Variable*

Because a *Variable* can be any one of those types, they can be composed in any way to represent/model any dataset.