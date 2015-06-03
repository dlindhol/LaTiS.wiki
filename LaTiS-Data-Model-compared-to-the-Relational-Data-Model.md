In [relational database theory](http://en.wikipedia.org/wiki/Relational_model), the main construct is the _relation_ which is more commonly know as a _table_. A relation consists of _attributes_ (columns). A set of attributes is a _tuple_ (row).

time | temperature | humidity
-----|-------------|--------
1 | 70.4 | 60.2
2 | 74.6 | 52.7
3 | 75.2 | 47.9

Relating this to the LaTiS data model, an _attribute_ (column) is a _Scalar_ and a _tuple_ (row) is a _Tuple_. The _relation_ (table) is just a sequence of _Tuples_. A sequence (like an array) can be thought of as a function of an index (just a number - we're not talking about a database index here). In LaTiS we can represent a sequence as a Function of a Scalar subtype _Index_:

    index -> (time, temperature, humidity)

Note that the relational data model does not have a way to express that two of the attributes (temperature, humidity) are a function of another (time). (However, the presence of a database table index might be a good clue about which column(s) would represent the domain of a LaTiS Function.)

Since we know that we have a time series of measurements, we know that "time" is the independent variable in this functional relationship. With the LaTiS algebra, we can "factor out" the time to get a dataset that has these added semantics built in:

    time -> (temperature, humidity)

