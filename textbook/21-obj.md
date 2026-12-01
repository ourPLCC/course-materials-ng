# Language OBJ

`OBJ` is an object-oriented programming language. The following program
is a partial implementation of a type supporting pairs of numbers.

```
define pair =
  class
    field a
    field b
    method init = proc(a0, b0) { set a = a0 ; set b = b0 ; self }
    method plus = proc(o) { .<new pair>init(+(a, <o>a), +(b, <o>b)) }
    method fst = proc() { a }
    method snd = proc() { b }
  end

let
  p1 = .<new pair>init(1, 0)
  p2 = .<new pair>init(1, 3)
in
  .<.<p1>plus(p2)>fst()
```

The body of the `let` expression chains methods `plus` and `fst` to produce the
first part of the sum of two pairs of numbers. The declaration part of the `let`
expression initializes the two pair of numbers with values $(1, 0)$ and
$(1, 3)$, respectively. The entire program evaluates to `2`.

## Classes and objects

A *class* is an expressed value that captures a collection of variables
(*fields* or *attributes*) and functions (*methods*), and that serves as a
template to create expressed values called *instances* of the class.

The instances are called *objects*, to distinguish them from classes. You can
think of a class as a factory that identifies how to churn out an arbitrary
number of instances (objects) of the class.

Compared to most object-oriented programming languages such as Python, Java and
C++, our classes and objects are *first class* — that is, they are values that
can be created at any time and in any environment, they can be bound to
variables, they can be passed as arguments to functions, and they can be
returned as values of function applications.

## A simple example

Consider the class definition below.

```
define c =
  class
    field x
    field y
  end
```

It defines a new class with two fields named `x` and `y`. The definition is then
bound to the name `c`.

We can create a new instance of this class with the `new` keyword:

```
define o = new c
```

The expressions `<o>x` and `<o>y` evaluate to the values bound to `x` and `y`,
respectively, in object `o`. In languages such as Python, C++, and Java, such
expressions would be written instead as `o.x` and `o.y`.

In Language `OBJ`, `<o>` denotes the environment associated with instance `o`.
Then, any expression following that notation will be evaluated in that
environment. For instance, to mutate field `x` in `o`, we can write:

```
<o>set x = 3
```

## Class hierarchy

All classes of an `OBJ` program belong to a *class hierarchy*, which is
structured as a tree with an unnamed class at its root and with program-created
classes at all the other nodes.

In the class hierarchy, a class `X` that occurs as a child node of class `Y` in
the class hierarchy is called a *subclass* of `Y`, and `Y` is called a
*superclass* of `X`. In this case, we also say that `X` *extends* `Y`.

When an object of class `X` is instantiated, instances of each of the classes
that lie on the path from `X` to the root of the tree are created, and the
combination of all those instances is considered as the resulting object.

If `Y` is the superclass of `X`, then an object `x` created from class `X`
"contains" an object `y` created from `Y`. The object `y` is called the *parent*
of `x`, and likewise `x` is called the *child* of `y`.

Consider the following example:

```
define c1 =
  class
    field x
    field y
  end

define c2 =
  class extends c1
    field z
  end

define o2 = new c2

<<o2>super>set x = 3
<o2>x
```

In this example, `c1` extends the unnamed top-level class and `c2` is a subclass
of `c1`. Object `o2` is an instance of `c2` and `<o2>super` corresponds to an
instance of `c1`

## Grammar

We define the syntax of classes and objects as an extension of Language `SET`.
We also add the additional reserved word `nil` to our language, which represents
a separate expressed value not shared by any other data type. When used in
conditional expressions, `nil` is considered false. (The only other such value
is the `IntVal` of zero.)

```
<Exp:NilExp>     ::= NIL
<Exp:ClassExp>   ::= <ClassDecl>
<ClassDecl>      ::= CLASS <Ext> <Statics> <Fields> <Methods> END
<Ext:Ext1>       ::= EXTENDS <Exp>
<Ext:Ext0>       ::=
<Statics>        **= STATIC <SYMBOL> EQUALS <Exp>
<Fields>         **= FIELD <SYMBOL>
<Methods>        **= METHOD <SYMBOL> EQUALS <Proc>
```

Every `Exp` expression evaluates to a `Val` object, and a `ClassExp` is no
exception. So evaluating a `ClassExp` (i.e., calling its `eval` method) returns
a `Val` object. Looking at the syntax, it seems reasonable that such an object
has a superclass (the `ext` part), a set of static identifiers and associated
values, a set of field names, and a set of method names and associated
definitions.

## `ClassVal`

We define a `StdClass` object which extends the `Val` class. (Actually, it
extends `ClassVal` which in turn extends the `Val` class.) Evaluating a
`ClassExp` expression returns an instance of `StdClass`.

**Warning**: In this chapter we implement classes and objects in our source
language (`OBJ`), using classes and objects in our implementation language
(Python). This combination can lead to confusion. For example, `ClassExp`
evaluates to an *object* in Python that represents a *class* in our source
language. Be sure that you have a clear understanding of the context in which
the terms "class" and "object" are being used in the following discussion.

A `StdClass` object has the following attributes:

* `superClass`
* `fields`
* `methods`
* `staticBindings`
* `staticEnv`

The `superClass` attribute is a reference to a `ClassVal` object that is the
superclass of this class. The `staticBindings` attribute is a reference to the
bindings of the static variables to their right-hand side values. These values
are evaluated in the current static environment (more about this later).

The `fields` and `methods` attributes are references to the `Fields` and
`Methods` objects that capture the class attribute names, and method names and
their definitions; these objects are not evaluated yet.

The `staticEnv` attribute is a reference to the static environment of this
class: it starts out extending the static environment of the superclass with an
empty `Bindings` object named `staticBindings`. New bindings are added to the
`staticBindings` list using the attribute definitions in the `static`
parameter of the `StdClass` constructor. Each static left-hand side identifier
is bound to the value of its right-hand side expression, where the right-hand
side expression is evaluated in the current static environment. These bindings
are created in natural order (first to last) as in top-level `define`s.

Two predefined identifiers are inserted initially into the list of static
bindings: one binds the identifier `myclass` to (a reference to) this class
itself, and another binds the identifier `superclass` to (a reference to) the
superclass of this class.

If the class expression does not have an `extends` part, its superclass defaults
to the unnamed "parentless" class (a static `EnvClass` Python object) whose
static environment is the top-level program environment — so top-level variables
that have been `define`d are visible. In this way, all of the right-hand side
expressions in the `static` definitions of such a class have access to the other
static bindings in the class itself as well as the top-level bindings.

A class expression that specifies an explicit superclass (using `extends`) has
an environment that extends the static environment of that superclass, and —
going up the superclass chain — has access to the bindings in all of the
superclass static environments as well as the top-level bindings.

If a class expression has a static definition for a variable that also appears
as a static variable in a superclass, that definition shadows the superclass
variable. We disallow duplicate left-hand side names in a given class
expression's static definitions. We also disallow static redefinitions for
`myclass` or `superclass`.

To illustrate the different components of a `ClassVal`, consider the example
below:

```
define A =
  class
    field p1
    field p2
    method m0 = proc ...
  end

define B =
  class extends A
    static s1 = ...
    static s2 = ...
    field f1
    field f2
    method m1 = proc ...
    method m2 = proc ...
  end
```

The following picture depicts the relationship between the two instances of a
`ClassVal` created as a result of interpreting the previous program.

```plantuml
@startuml
skinparam fileFontName monospaced

'Environments
map "init:EnvNode" as init_EnvNode {
}

map "A_statics:EnvNode" as A_statics_EnvNode {
}

map "B_statics:EnvNode" as B_statics_EnvNode {
}

'Bindings
map "B_statics:Bindings" as B_statics_Bindings {
  myclass =>
  superclass =>
  s1 =>
  s2 =>
}

map "A_statics:Bindings" as A_statics_Bindings {
  myclass =>
  superclass =>
}

'References
map "s1:ValRef" as s1_ValRef {
  val => ...
}

map "s2:ValRef" as s2_ValRef {
  val => ...
}

'Values
map "A:ClassVal" as A_ClassVal {
  superClass =>
  fields =>
  methods =>
  staticBindings =>
  staticEnv =>
}

map "B:ClassVal" as B_ClassVal {
  superClass =>
  fields =>
  methods =>
  staticBindings =>
  staticEnv =>
}

map "A:Fields" as A_Fields {
  p1 =>
  p2 =>
}

map "B:Fields" as B_Fields {
  f1 =>
  f2 =>
}

map "A:Methods" as A_Methods {
  m0 =>
}

map "B:Methods" as B_Methods {
  m1 =>
  m2 =>
}

'Edges: the static chain, upward
init_EnvNode <-- A_statics_EnvNode
A_statics_EnvNode <-- B_statics_EnvNode
B_statics_EnvNode -> B_statics_Bindings

'Edges: the classes, to the right of their static environments
A_statics_EnvNode <- A_ClassVal::staticEnv
B_statics_EnvNode <- B_ClassVal::staticEnv
A_ClassVal <-- B_ClassVal::superClass
A_ClassVal::fields -> A_Fields
B_ClassVal::fields -> B_Fields
A_ClassVal::methods -> A_Methods
B_ClassVal::methods -> B_Methods
A_ClassVal::staticBindings -> A_statics_Bindings
A_statics_EnvNode -[norank]-> A_statics_Bindings
B_ClassVal::staticBindings -[norank]-> B_statics_Bindings

'Edges: static bindings
B_statics_Bindings::myclass -[norank]-> B_ClassVal
B_statics_Bindings::superclass -[norank]-> A_ClassVal
B_statics_Bindings::s1 --> s1_ValRef
B_statics_Bindings::s2 --> s2_ValRef

@enduml
```

## `ObjectVal`

Although counter-intuitive, objects are actually simpler than classes, because
an object is essentially a wrapper for an instance of `Env`!

An `ObjectVal` is a Python class that extends the `Val` class. It has a single
attribute:

* `objectEnv`

The `new` operator in our source language takes a class expression and returns
a Python `ObjectVal` instance that essentially couples the `static` bindings of
the class with bindings for the class attributes and methods.

Since our language does not define an explicit initializer in class expressions,
we initially bind object attributes to (a reference to) `nil`.

The method names in the class definition are bound to closures that capture the
environment that includes bindings for the class `static` variables (from the
`staticBindings` attribute), along with bindings for the attributes as described
above. The method closures are created as in `letrec`, so they can refer to
themselves recursively. As with static and field definitions, we disallow
duplicate method names.

## Construction

Before we build an object from a base class, we first build an object that is an
instance of the superclass of the base class. This superclass object has its own
environment, namely `objectEnv`. We then extend this superclass object
environment by adding bindings to the statics, fields, and methods of the class,
and use this extended environment to create the instance of the base class.

Since creating the superclass object may itself involve creating an instance of
*its* superclass, object creation continues up the class hierarchy until the
top-level `EnvClass` class is found, at which point there is no further
superclass object to create.

At the top of the chain of superclass objects, we add the identifier `self` to
the environment of this top-level superclass object, binding it to a reference
to the (original) base class object being created. Since all of the objects
created by going up the superclass chain have environments that ultimately
extend the top-level object, all of these objects can refer to the base class
object being created using the `self` identifier. Methods declared in
superclasses that refer to `self` will "see" the base class object, allowing for
*dynamic* dispatch of method calls, an important feature of object-oriented
languages. We call this binding of `self` a *deep* binding.

As each object is created up the superclass chain, we insert three predefined
fields into its list of field bindings: `this`, `self`, and `super`. We bind the
field identifier `self` to the base object being created, which is the same as
described above. We bind the field identifier `this` to the object being created
at the particular point in the superclass chain (we call this a *shallow*
binding). And we bind the field identifier `super` to the superclass object. The
creation of these bindings appear in the latter part of the method `makeObject`
in class `StdClass`. This code appears later in this chapter.

We disallow duplicate field names in class definitions. We also disallow field
names that duplicate the predefined identifiers `this`, `self`, and `super`.

Notice that an object can see all of the `static` bindings up the superclass
chain, but that if a `static` variable is bound to a function (or some other
value that captures an environment), the function captures only the static
environment of the class and cannot "see" any of the fields or methods —
including the `self` and `this` identifiers — in its environment.

## `EnvClass`

An instance of the Python `EnvClass` class has one attribute

* `staticEnv`

Here is the code for the `EnvClass` initializer:

```python
    def __init__(self, env):
        self.staticEnv = env
```

The `EnvClass` defines a static `envClass` Python object that is a "singleton"
instance of an `EnvClass`. This `envClass` object is the root of the class
hierarchy tree whose `staticEnv` is the top-level environment.

A standard class (an instance of the Python `StdClass` class) has a similar
constructor, except that it builds on the environment of its superclass as
described earlier. A standard class defines bindings for the variables `myclass`
and `superclass`, whose values are self-explanatory. You can find the code for
this constructor in the file `class`.

As described in Section [`ObjectVal`](#objectval), as an object is created, the
`self` identifier is bound to the `objRef` reference that is passed to the
`makeObject` method in `EnvClass`. But how can this binding take place when the
object has not yet been completely created? We do this by creating a Python
`ValRef` object named `objRef`, with a dummy initial value (`nil`, to be
precise), and pass this to the `makeObject` method.

The `objRef` is passed up the superclass chain through successive `makeObject`
calls. When `makeObject` reaches the `EnvClass` Python class, the `self`
identifier is put into the object environment, bound to `objRef`. After the
original object has been completely created — that is, after all of the
`makeObject` calls have returned, `objRef` is rebound to the newly created
object with a call to `setRef`. Here is the complete `eval` code for a `new`
expression in the `NewExp` class:

```python
def eval(self, env):
    # get the class from which this object will be created
    val = self.exp.eval(env)
    # create a reference to a dummy value (nil)
    objRef = ValRef(Val.nil())
    # let the class create the object
    objectVal = val.makeObject(objRef)
    # set the reference to the newly created object
    return objRef.setRef(objectVal)
```

The `makeObject` method is defined for both a `StdClass` and an `EnvClass`. (For
all other `Val` objects, `makeObject` throws an exception.)

In `StdClass`, `makeObject` first creates an instance of the superclass, and
then stitches together an environment that includes the static bindings, the
fields, and the methods. Three fields are created and initialized automatically:
`self` is bound to the base object (a deep binding), `super` is bound to the
instance of the superclass, and `this` is bound to this object (a shallow binding).
The remaining named fields are bound to `nil`, and the methods are bound to
closures as in `letrec`. The code for `makeObject` is reproduced below.

```python
    def makeObject(self, objRef):
        # create the parent object first (recursively)
        parent = self.superClass.makeObject(objRef)

        # this object's environment extends the parent object's environment
        env = parent.objectEnv

        # add this class's static bindings (including myclass, etc)
        env = env.extendEnvRef(self.staticBindings)

        # the fields come next
        fieldBindings = Bindings()
        env = env.extendEnvRef(fieldBindings)
        # bind all of this object's instance fields to nil
        self.fields.addFieldBindings(fieldBindings)

        # bind all this object's methods as in letrec
        env = self.methods.addMethodBindings(env)

        # create the object
        objectVal = ObjectVal(env)

        # bind 'super' field to the parent object
        fieldBindings.add(Binding("super", ValRef(parent)))
        # bind 'self' field to the base object being created
        # (to speed up lookups)
        fieldBindings.add(Binding("self", objRef))  # deep
        # bind 'this' field to this object environment
        fieldBindings.add(Binding("this", ValRef(objectVal)))  # shallow
        return objectVal
```

Observe that this code binds `self` to `objRef` in every set of field bindings
created recursively up to the top-level `EnvClass` class. This is not necessary,
since the top-level `EnvClass` object is guaranteed to have a field binding of
`self` to `objRef`, so any reference to `self` will eventually be found in the
chain of environments. However, by putting the binding in every intermediate
object, any reference to `self` will be found sooner in `applyEnv` lookups.

The `makeObject` method for `EnvClass` is simple, since it's always the last
superclass object that needs to be constructed. It extends the `EnvClass`
environment, namely the top-level environment, with a single field binding of
`self` to (a reference to) the object being created. This binding is "deep", in
the sense that the `objRef` reference may ultimately refer to an object defined
in a deeply nested subclass. As shown in the `NewExp` code for `eval` earlier in
this section, once the objects are created in the chain of superclasses,
`objRef` is finally bound to to the object at the beginning of the chain.

```python
    def makeObject(self, objRef):
        # start with the static environment of this class
        env = self.staticEnv
        # add the field binding 'self' to refer to the base object (deep)
        fieldBindings = Bindings()
        env = env.extendEnvRef(fieldBindings)  # this object's environment
        fieldBindings.add(Binding("self", objRef))  # deep
        return ObjectVal(env)
```

Observe that an `ObjectVal` can access the static environment of the top-level
class, which is the top-level program environment.

## Construction's illustration

In this section, we show step-by-step how an instance of an object is created
using the `new` operator. We assume the same class definitions shown in the
previous example. We reproduce these definitions below.

```
define A =
  class
    field p1
    field p2
    method m0 = proc ...
  end

define B =
  class extends A
    static s1 = ...
    static s2 = ...
    field f1
    field f2
    method m1 = proc ...
    method m2 = proc ...
  end
```

We wish to create an instance of the class illustrated below.

```plantuml
@startuml
skinparam fileFontName monospaced

'Environments (the object's chain, blue in Alain's drawings)
map "root:EnvNode" as root_EnvNode #line:blue {
}

map "A_statics:EnvNode" as A_statics_EnvNode #line:blue {
}

map "A_fields:EnvNode" as A_fields_EnvNode #line:blue {
}

map "A_methods:EnvNode" as A_methods_EnvNode #line:blue {
}

map "B_statics:EnvNode" as B_statics_EnvNode #line:blue {
}

map "B_fields:EnvNode" as B_fields_EnvNode #line:blue {
}

map "B_methods:EnvNode" as B_methods_EnvNode #line:blue {
}

'Bindings
map "root:Bindings" as root_Bindings {
  self =>
}

map "A_statics:Bindings" as A_statics_Bindings {
  myclass =>
  superclass =>
}

map "A_fields:Bindings" as A_fields_Bindings {
  p1 => nil
  p2 => nil
  this =>
  self =>
  super => ...
}

map "A_methods:Bindings" as A_methods_Bindings {
  m0 => ...
}

map "B_statics:Bindings" as B_statics_Bindings {
  myclass =>
  superclass =>
  s1 =>
  s2 =>
}

map "B_fields:Bindings" as B_fields_Bindings {
  f1 => nil
  f2 => nil
}

map "B_methods:Bindings" as B_methods_Bindings {
  m1 => ...
  m2 =>
}

'References
map "objRef:ValRef" as objRef_ValRef {
  val => nil
}

map "A_this:ValRef" as A_this_ValRef {
  val =>
}

map "B_this:ValRef" as B_this_ValRef {
  val =>
}

'Values
map "parent:ObjectVal" as parent_ObjectVal #line:red {
  objectEnv =>
}

map "objectVal:ObjectVal" as objectVal_ObjectVal #line:red {
  objectEnv =>
}

map "m2:ProcVal" as m2_ProcVal {
  formals => ...
  body => ...
  env =>
}

'The class and its static environment
map "B:ClassVal" as B_ClassVal {
  superClass => ...
  fields => ...
  methods => ...
  staticBindings =>
  staticEnv =>
}

map "B_class_statics:EnvNode" as B_class_statics_EnvNode {
}

map "A_class_statics:EnvNode" as A_class_statics_EnvNode {
}

'Edges: the object's chain, upward (these set the rows)
root_EnvNode <-[#blue]- A_statics_EnvNode
A_statics_EnvNode <-[#blue]- A_fields_EnvNode
A_fields_EnvNode <-[#blue]- A_methods_EnvNode
A_methods_EnvNode <-[#blue]- B_statics_EnvNode
B_statics_EnvNode <-[#blue]- B_fields_EnvNode
B_fields_EnvNode <-[#blue]- B_methods_EnvNode
B_methods_EnvNode -[hidden]-> objRef_ValRef

'Edges: each environment's bindings, on the same row to its right
root_EnvNode -[#blue]> root_Bindings
A_statics_EnvNode -[#blue]> A_statics_Bindings
A_fields_EnvNode -[#blue]> A_fields_Bindings
A_methods_EnvNode -[#blue]> A_methods_Bindings
B_statics_EnvNode -[#blue]> B_statics_Bindings
B_fields_EnvNode -[#blue]> B_fields_Bindings
B_methods_EnvNode -[#blue]> B_methods_Bindings

'Edges: objects, on the same row to the left of their environments
parent_ObjectVal::objectEnv -> A_methods_EnvNode
objectVal_ObjectVal::objectEnv -[hidden]-> B_methods_EnvNode

'Edges: this, on the same row to the left
A_this_ValRef <- A_fields_Bindings::this

'Edges: methods
B_methods_Bindings::m2 -> m2_ProcVal
B_methods_EnvNode <-[norank]- m2_ProcVal::env

'Edges: the class, on the right
B_statics_Bindings <- B_class_statics_EnvNode
B_class_statics_EnvNode <- B_ClassVal::staticEnv
B_ClassVal::staticBindings -[norank]-> B_statics_Bindings
A_class_statics_EnvNode <-- B_class_statics_EnvNode

'Edges: no effect on layout
root_Bindings::self -[norank]-> objRef_ValRef
A_fields_Bindings::self -[norank]-> objRef_ValRef
A_this_ValRef::val -[norank]-> parent_ObjectVal
B_this_ValRef::val -[norank]-> objectVal_ObjectVal


hide objRef_ValRef
hide root_EnvNode
hide root_Bindings
hide A_statics_EnvNode
hide A_statics_Bindings
hide A_fields_EnvNode
hide A_fields_Bindings
hide A_methods_EnvNode
hide A_methods_Bindings
hide A_this_ValRef
hide parent_ObjectVal
hide B_statics_EnvNode
hide B_fields_EnvNode
hide B_fields_Bindings
hide B_methods_EnvNode
hide B_methods_Bindings
hide m2_ProcVal
hide objectVal_ObjectVal
hide B_this_ValRef
hide B_class_statics_EnvNode
hide A_class_statics_EnvNode
@enduml
```

In the first step, we create a dummy reference `objRef` to a `NilVal`.

```plantuml
@startuml
skinparam fileFontName monospaced

'Environments (the object's chain, blue in Alain's drawings)
map "root:EnvNode" as root_EnvNode #line:blue {
}

map "A_statics:EnvNode" as A_statics_EnvNode #line:blue {
}

map "A_fields:EnvNode" as A_fields_EnvNode #line:blue {
}

map "A_methods:EnvNode" as A_methods_EnvNode #line:blue {
}

map "B_statics:EnvNode" as B_statics_EnvNode #line:blue {
}

map "B_fields:EnvNode" as B_fields_EnvNode #line:blue {
}

map "B_methods:EnvNode" as B_methods_EnvNode #line:blue {
}

'Bindings
map "root:Bindings" as root_Bindings {
  self =>
}

map "A_statics:Bindings" as A_statics_Bindings {
  myclass =>
  superclass =>
}

map "A_fields:Bindings" as A_fields_Bindings {
  p1 => nil
  p2 => nil
  this =>
  self =>
  super => ...
}

map "A_methods:Bindings" as A_methods_Bindings {
  m0 => ...
}

map "B_statics:Bindings" as B_statics_Bindings {
  myclass =>
  superclass =>
  s1 =>
  s2 =>
}

map "B_fields:Bindings" as B_fields_Bindings {
  f1 => nil
  f2 => nil
}

map "B_methods:Bindings" as B_methods_Bindings {
  m1 => ...
  m2 =>
}

'References
map "objRef:ValRef" as objRef_ValRef {
  val => nil
}

map "A_this:ValRef" as A_this_ValRef {
  val =>
}

map "B_this:ValRef" as B_this_ValRef {
  val =>
}

'Values
map "parent:ObjectVal" as parent_ObjectVal #line:red {
  objectEnv =>
}

map "objectVal:ObjectVal" as objectVal_ObjectVal #line:red {
  objectEnv =>
}

map "m2:ProcVal" as m2_ProcVal {
  formals => ...
  body => ...
  env =>
}

'The class and its static environment
map "B:ClassVal" as B_ClassVal {
  superClass => ...
  fields => ...
  methods => ...
  staticBindings =>
  staticEnv =>
}

map "B_class_statics:EnvNode" as B_class_statics_EnvNode {
}

map "A_class_statics:EnvNode" as A_class_statics_EnvNode {
}

'Edges: the object's chain, upward (these set the rows)
root_EnvNode <-[#blue]- A_statics_EnvNode
A_statics_EnvNode <-[#blue]- A_fields_EnvNode
A_fields_EnvNode <-[#blue]- A_methods_EnvNode
A_methods_EnvNode <-[#blue]- B_statics_EnvNode
B_statics_EnvNode <-[#blue]- B_fields_EnvNode
B_fields_EnvNode <-[#blue]- B_methods_EnvNode
B_methods_EnvNode -[hidden]-> objRef_ValRef

'Edges: each environment's bindings, on the same row to its right
root_EnvNode -[#blue]> root_Bindings
A_statics_EnvNode -[#blue]> A_statics_Bindings
A_fields_EnvNode -[#blue]> A_fields_Bindings
A_methods_EnvNode -[#blue]> A_methods_Bindings
B_statics_EnvNode -[#blue]> B_statics_Bindings
B_fields_EnvNode -[#blue]> B_fields_Bindings
B_methods_EnvNode -[#blue]> B_methods_Bindings

'Edges: objects, on the same row to the left of their environments
parent_ObjectVal::objectEnv -> A_methods_EnvNode
objectVal_ObjectVal::objectEnv -[hidden]-> B_methods_EnvNode

'Edges: this, on the same row to the left
A_this_ValRef <- A_fields_Bindings::this

'Edges: methods
B_methods_Bindings::m2 -> m2_ProcVal
B_methods_EnvNode <-[norank]- m2_ProcVal::env

'Edges: the class, on the right
B_statics_Bindings <- B_class_statics_EnvNode
B_class_statics_EnvNode <- B_ClassVal::staticEnv
B_ClassVal::staticBindings -[norank]-> B_statics_Bindings
A_class_statics_EnvNode <-- B_class_statics_EnvNode

'Edges: no effect on layout
root_Bindings::self -[norank]-> objRef_ValRef
A_fields_Bindings::self -[norank]-> objRef_ValRef
A_this_ValRef::val -[norank]-> parent_ObjectVal
B_this_ValRef::val -[norank]-> objectVal_ObjectVal


hide A_statics_EnvNode
hide A_statics_Bindings
hide A_fields_EnvNode
hide A_fields_Bindings
hide A_methods_EnvNode
hide A_methods_Bindings
hide A_this_ValRef
hide parent_ObjectVal
hide B_statics_EnvNode
hide B_fields_EnvNode
hide B_fields_Bindings
hide B_methods_EnvNode
hide B_methods_Bindings
hide m2_ProcVal
hide objectVal_ObjectVal
hide B_this_ValRef
hide B_class_statics_EnvNode
hide A_class_statics_EnvNode
@enduml
```

In the second step, we make a parent object (recursively), binding `self` to the
object reference.

```plantuml
@startuml
skinparam fileFontName monospaced

'Environments (the object's chain, blue in Alain's drawings)
map "root:EnvNode" as root_EnvNode #line:blue {
}

map "A_statics:EnvNode" as A_statics_EnvNode #line:blue {
}

map "A_fields:EnvNode" as A_fields_EnvNode #line:blue {
}

map "A_methods:EnvNode" as A_methods_EnvNode #line:blue {
}

map "B_statics:EnvNode" as B_statics_EnvNode #line:blue {
}

map "B_fields:EnvNode" as B_fields_EnvNode #line:blue {
}

map "B_methods:EnvNode" as B_methods_EnvNode #line:blue {
}

'Bindings
map "root:Bindings" as root_Bindings {
  self =>
}

map "A_statics:Bindings" as A_statics_Bindings {
  myclass =>
  superclass =>
}

map "A_fields:Bindings" as A_fields_Bindings {
  p1 => nil
  p2 => nil
  this =>
  self =>
  super => ...
}

map "A_methods:Bindings" as A_methods_Bindings {
  m0 => ...
}

map "B_statics:Bindings" as B_statics_Bindings {
  myclass =>
  superclass =>
  s1 =>
  s2 =>
}

map "B_fields:Bindings" as B_fields_Bindings {
  f1 => nil
  f2 => nil
}

map "B_methods:Bindings" as B_methods_Bindings {
  m1 => ...
  m2 =>
}

'References
map "objRef:ValRef" as objRef_ValRef {
  val => nil
}

map "A_this:ValRef" as A_this_ValRef {
  val =>
}

map "B_this:ValRef" as B_this_ValRef {
  val =>
}

'Values
map "parent:ObjectVal" as parent_ObjectVal #line:red {
  objectEnv =>
}

map "objectVal:ObjectVal" as objectVal_ObjectVal #line:red {
  objectEnv =>
}

map "m2:ProcVal" as m2_ProcVal {
  formals => ...
  body => ...
  env =>
}

'The class and its static environment
map "B:ClassVal" as B_ClassVal {
  superClass => ...
  fields => ...
  methods => ...
  staticBindings =>
  staticEnv =>
}

map "B_class_statics:EnvNode" as B_class_statics_EnvNode {
}

map "A_class_statics:EnvNode" as A_class_statics_EnvNode {
}

'Edges: the object's chain, upward (these set the rows)
root_EnvNode <-[#blue]- A_statics_EnvNode
A_statics_EnvNode <-[#blue]- A_fields_EnvNode
A_fields_EnvNode <-[#blue]- A_methods_EnvNode
A_methods_EnvNode <-[#blue]- B_statics_EnvNode
B_statics_EnvNode <-[#blue]- B_fields_EnvNode
B_fields_EnvNode <-[#blue]- B_methods_EnvNode
B_methods_EnvNode -[hidden]-> objRef_ValRef

'Edges: each environment's bindings, on the same row to its right
root_EnvNode -[#blue]> root_Bindings
A_statics_EnvNode -[#blue]> A_statics_Bindings
A_fields_EnvNode -[#blue]> A_fields_Bindings
A_methods_EnvNode -[#blue]> A_methods_Bindings
B_statics_EnvNode -[#blue]> B_statics_Bindings
B_fields_EnvNode -[#blue]> B_fields_Bindings
B_methods_EnvNode -[#blue]> B_methods_Bindings

'Edges: objects, on the same row to the left of their environments
parent_ObjectVal::objectEnv -> A_methods_EnvNode
objectVal_ObjectVal::objectEnv -[hidden]-> B_methods_EnvNode

'Edges: this, on the same row to the left
A_this_ValRef <- A_fields_Bindings::this

'Edges: methods
B_methods_Bindings::m2 -> m2_ProcVal
B_methods_EnvNode <-[norank]- m2_ProcVal::env

'Edges: the class, on the right
B_statics_Bindings <- B_class_statics_EnvNode
B_class_statics_EnvNode <- B_ClassVal::staticEnv
B_ClassVal::staticBindings -[norank]-> B_statics_Bindings
A_class_statics_EnvNode <-- B_class_statics_EnvNode

'Edges: no effect on layout
root_Bindings::self -[norank]-> objRef_ValRef
A_fields_Bindings::self -[norank]-> objRef_ValRef
A_this_ValRef::val -[norank]-> parent_ObjectVal
B_this_ValRef::val -[norank]-> objectVal_ObjectVal


hide B_statics_EnvNode
hide B_fields_EnvNode
hide B_fields_Bindings
hide B_methods_EnvNode
hide B_methods_Bindings
hide m2_ProcVal
hide objectVal_ObjectVal
hide B_this_ValRef
hide B_class_statics_EnvNode
hide A_class_statics_EnvNode
@enduml
```

In the third step, we extend the parent object environment by the static
bindings of the class.

```plantuml
@startuml
skinparam fileFontName monospaced

'Environments (the object's chain, blue in Alain's drawings)
map "root:EnvNode" as root_EnvNode #line:blue {
}

map "A_statics:EnvNode" as A_statics_EnvNode #line:blue {
}

map "A_fields:EnvNode" as A_fields_EnvNode #line:blue {
}

map "A_methods:EnvNode" as A_methods_EnvNode #line:blue {
}

map "B_statics:EnvNode" as B_statics_EnvNode #line:blue {
}

map "B_fields:EnvNode" as B_fields_EnvNode #line:blue {
}

map "B_methods:EnvNode" as B_methods_EnvNode #line:blue {
}

'Bindings
map "root:Bindings" as root_Bindings {
  self =>
}

map "A_statics:Bindings" as A_statics_Bindings {
  myclass =>
  superclass =>
}

map "A_fields:Bindings" as A_fields_Bindings {
  p1 => nil
  p2 => nil
  this =>
  self =>
  super => ...
}

map "A_methods:Bindings" as A_methods_Bindings {
  m0 => ...
}

map "B_statics:Bindings" as B_statics_Bindings {
  myclass =>
  superclass =>
  s1 =>
  s2 =>
}

map "B_fields:Bindings" as B_fields_Bindings {
  f1 => nil
  f2 => nil
}

map "B_methods:Bindings" as B_methods_Bindings {
  m1 => ...
  m2 =>
}

'References
map "objRef:ValRef" as objRef_ValRef {
  val => nil
}

map "A_this:ValRef" as A_this_ValRef {
  val =>
}

map "B_this:ValRef" as B_this_ValRef {
  val =>
}

'Values
map "parent:ObjectVal" as parent_ObjectVal #line:red {
  objectEnv =>
}

map "objectVal:ObjectVal" as objectVal_ObjectVal #line:red {
  objectEnv =>
}

map "m2:ProcVal" as m2_ProcVal {
  formals => ...
  body => ...
  env =>
}

'The class and its static environment
map "B:ClassVal" as B_ClassVal {
  superClass => ...
  fields => ...
  methods => ...
  staticBindings =>
  staticEnv =>
}

map "B_class_statics:EnvNode" as B_class_statics_EnvNode {
}

map "A_class_statics:EnvNode" as A_class_statics_EnvNode {
}

'Edges: the object's chain, upward (these set the rows)
root_EnvNode <-[#blue]- A_statics_EnvNode
A_statics_EnvNode <-[#blue]- A_fields_EnvNode
A_fields_EnvNode <-[#blue]- A_methods_EnvNode
A_methods_EnvNode <-[#blue]- B_statics_EnvNode
B_statics_EnvNode <-[#blue]- B_fields_EnvNode
B_fields_EnvNode <-[#blue]- B_methods_EnvNode
B_methods_EnvNode -[hidden]-> objRef_ValRef

'Edges: each environment's bindings, on the same row to its right
root_EnvNode -[#blue]> root_Bindings
A_statics_EnvNode -[#blue]> A_statics_Bindings
A_fields_EnvNode -[#blue]> A_fields_Bindings
A_methods_EnvNode -[#blue]> A_methods_Bindings
B_statics_EnvNode -[#blue]> B_statics_Bindings
B_fields_EnvNode -[#blue]> B_fields_Bindings
B_methods_EnvNode -[#blue]> B_methods_Bindings

'Edges: objects, on the same row to the left of their environments
parent_ObjectVal::objectEnv -> A_methods_EnvNode
objectVal_ObjectVal::objectEnv -[hidden]-> B_methods_EnvNode

'Edges: this, on the same row to the left
A_this_ValRef <- A_fields_Bindings::this

'Edges: methods
B_methods_Bindings::m2 -> m2_ProcVal
B_methods_EnvNode <-[norank]- m2_ProcVal::env

'Edges: the class, on the right
B_statics_Bindings <- B_class_statics_EnvNode
B_class_statics_EnvNode <- B_ClassVal::staticEnv
B_ClassVal::staticBindings -[norank]-> B_statics_Bindings
A_class_statics_EnvNode <-- B_class_statics_EnvNode

'Edges: no effect on layout
root_Bindings::self -[norank]-> objRef_ValRef
A_fields_Bindings::self -[norank]-> objRef_ValRef
A_this_ValRef::val -[norank]-> parent_ObjectVal
B_this_ValRef::val -[norank]-> objectVal_ObjectVal


hide B_fields_EnvNode
hide B_fields_Bindings
hide B_methods_EnvNode
hide B_methods_Bindings
hide m2_ProcVal
hide objectVal_ObjectVal
hide B_this_ValRef
hide B_class_statics_EnvNode
hide A_class_statics_EnvNode
@enduml
```

In the fourth step, we extend the environment of the previous step with new
field bindings. Fields are initialized to `nil`.

```plantuml
@startuml
skinparam fileFontName monospaced

'Environments (the object's chain, blue in Alain's drawings)
map "root:EnvNode" as root_EnvNode #line:blue {
}

map "A_statics:EnvNode" as A_statics_EnvNode #line:blue {
}

map "A_fields:EnvNode" as A_fields_EnvNode #line:blue {
}

map "A_methods:EnvNode" as A_methods_EnvNode #line:blue {
}

map "B_statics:EnvNode" as B_statics_EnvNode #line:blue {
}

map "B_fields:EnvNode" as B_fields_EnvNode #line:blue {
}

map "B_methods:EnvNode" as B_methods_EnvNode #line:blue {
}

'Bindings
map "root:Bindings" as root_Bindings {
  self =>
}

map "A_statics:Bindings" as A_statics_Bindings {
  myclass =>
  superclass =>
}

map "A_fields:Bindings" as A_fields_Bindings {
  p1 => nil
  p2 => nil
  this =>
  self =>
  super => ...
}

map "A_methods:Bindings" as A_methods_Bindings {
  m0 => ...
}

map "B_statics:Bindings" as B_statics_Bindings {
  myclass =>
  superclass =>
  s1 =>
  s2 =>
}

map "B_fields:Bindings" as B_fields_Bindings {
  f1 => nil
  f2 => nil
}

map "B_methods:Bindings" as B_methods_Bindings {
  m1 => ...
  m2 =>
}

'References
map "objRef:ValRef" as objRef_ValRef {
  val => nil
}

map "A_this:ValRef" as A_this_ValRef {
  val =>
}

map "B_this:ValRef" as B_this_ValRef {
  val =>
}

'Values
map "parent:ObjectVal" as parent_ObjectVal #line:red {
  objectEnv =>
}

map "objectVal:ObjectVal" as objectVal_ObjectVal #line:red {
  objectEnv =>
}

map "m2:ProcVal" as m2_ProcVal {
  formals => ...
  body => ...
  env =>
}

'The class and its static environment
map "B:ClassVal" as B_ClassVal {
  superClass => ...
  fields => ...
  methods => ...
  staticBindings =>
  staticEnv =>
}

map "B_class_statics:EnvNode" as B_class_statics_EnvNode {
}

map "A_class_statics:EnvNode" as A_class_statics_EnvNode {
}

'Edges: the object's chain, upward (these set the rows)
root_EnvNode <-[#blue]- A_statics_EnvNode
A_statics_EnvNode <-[#blue]- A_fields_EnvNode
A_fields_EnvNode <-[#blue]- A_methods_EnvNode
A_methods_EnvNode <-[#blue]- B_statics_EnvNode
B_statics_EnvNode <-[#blue]- B_fields_EnvNode
B_fields_EnvNode <-[#blue]- B_methods_EnvNode
B_methods_EnvNode -[hidden]-> objRef_ValRef

'Edges: each environment's bindings, on the same row to its right
root_EnvNode -[#blue]> root_Bindings
A_statics_EnvNode -[#blue]> A_statics_Bindings
A_fields_EnvNode -[#blue]> A_fields_Bindings
A_methods_EnvNode -[#blue]> A_methods_Bindings
B_statics_EnvNode -[#blue]> B_statics_Bindings
B_fields_EnvNode -[#blue]> B_fields_Bindings
B_methods_EnvNode -[#blue]> B_methods_Bindings

'Edges: objects, on the same row to the left of their environments
parent_ObjectVal::objectEnv -> A_methods_EnvNode
objectVal_ObjectVal::objectEnv -[hidden]-> B_methods_EnvNode

'Edges: this, on the same row to the left
A_this_ValRef <- A_fields_Bindings::this

'Edges: methods
B_methods_Bindings::m2 -> m2_ProcVal
B_methods_EnvNode <-[norank]- m2_ProcVal::env

'Edges: the class, on the right
B_statics_Bindings <- B_class_statics_EnvNode
B_class_statics_EnvNode <- B_ClassVal::staticEnv
B_ClassVal::staticBindings -[norank]-> B_statics_Bindings
A_class_statics_EnvNode <-- B_class_statics_EnvNode

'Edges: no effect on layout
root_Bindings::self -[norank]-> objRef_ValRef
A_fields_Bindings::self -[norank]-> objRef_ValRef
A_this_ValRef::val -[norank]-> parent_ObjectVal
B_this_ValRef::val -[norank]-> objectVal_ObjectVal


hide B_methods_EnvNode
hide B_methods_Bindings
hide m2_ProcVal
hide objectVal_ObjectVal
hide B_this_ValRef
hide B_class_statics_EnvNode
hide A_class_statics_EnvNode
@enduml
```

In the fifth step, we extend the object environment with method bindings, as was
done when processing the declarations of a `letrec` expression.

```plantuml
@startuml
skinparam fileFontName monospaced

'Environments (the object's chain, blue in Alain's drawings)
map "root:EnvNode" as root_EnvNode #line:blue {
}

map "A_statics:EnvNode" as A_statics_EnvNode #line:blue {
}

map "A_fields:EnvNode" as A_fields_EnvNode #line:blue {
}

map "A_methods:EnvNode" as A_methods_EnvNode #line:blue {
}

map "B_statics:EnvNode" as B_statics_EnvNode #line:blue {
}

map "B_fields:EnvNode" as B_fields_EnvNode #line:blue {
}

map "B_methods:EnvNode" as B_methods_EnvNode #line:blue {
}

'Bindings
map "root:Bindings" as root_Bindings {
  self =>
}

map "A_statics:Bindings" as A_statics_Bindings {
  myclass =>
  superclass =>
}

map "A_fields:Bindings" as A_fields_Bindings {
  p1 => nil
  p2 => nil
  this =>
  self =>
  super => ...
}

map "A_methods:Bindings" as A_methods_Bindings {
  m0 => ...
}

map "B_statics:Bindings" as B_statics_Bindings {
  myclass =>
  superclass =>
  s1 =>
  s2 =>
}

map "B_fields:Bindings" as B_fields_Bindings {
  f1 => nil
  f2 => nil
}

map "B_methods:Bindings" as B_methods_Bindings {
  m1 => ...
  m2 =>
}

'References
map "objRef:ValRef" as objRef_ValRef {
  val => nil
}

map "A_this:ValRef" as A_this_ValRef {
  val =>
}

map "B_this:ValRef" as B_this_ValRef {
  val =>
}

'Values
map "parent:ObjectVal" as parent_ObjectVal #line:red {
  objectEnv =>
}

map "objectVal:ObjectVal" as objectVal_ObjectVal #line:red {
  objectEnv =>
}

map "m2:ProcVal" as m2_ProcVal {
  formals => ...
  body => ...
  env =>
}

'The class and its static environment
map "B:ClassVal" as B_ClassVal {
  superClass => ...
  fields => ...
  methods => ...
  staticBindings =>
  staticEnv =>
}

map "B_class_statics:EnvNode" as B_class_statics_EnvNode {
}

map "A_class_statics:EnvNode" as A_class_statics_EnvNode {
}

'Edges: the object's chain, upward (these set the rows)
root_EnvNode <-[#blue]- A_statics_EnvNode
A_statics_EnvNode <-[#blue]- A_fields_EnvNode
A_fields_EnvNode <-[#blue]- A_methods_EnvNode
A_methods_EnvNode <-[#blue]- B_statics_EnvNode
B_statics_EnvNode <-[#blue]- B_fields_EnvNode
B_fields_EnvNode <-[#blue]- B_methods_EnvNode
B_methods_EnvNode -[hidden]-> objRef_ValRef

'Edges: each environment's bindings, on the same row to its right
root_EnvNode -[#blue]> root_Bindings
A_statics_EnvNode -[#blue]> A_statics_Bindings
A_fields_EnvNode -[#blue]> A_fields_Bindings
A_methods_EnvNode -[#blue]> A_methods_Bindings
B_statics_EnvNode -[#blue]> B_statics_Bindings
B_fields_EnvNode -[#blue]> B_fields_Bindings
B_methods_EnvNode -[#blue]> B_methods_Bindings

'Edges: objects, on the same row to the left of their environments
parent_ObjectVal::objectEnv -> A_methods_EnvNode
objectVal_ObjectVal::objectEnv -[hidden]-> B_methods_EnvNode

'Edges: this, on the same row to the left
A_this_ValRef <- A_fields_Bindings::this

'Edges: methods
B_methods_Bindings::m2 -> m2_ProcVal
B_methods_EnvNode <-[norank]- m2_ProcVal::env

'Edges: the class, on the right
B_statics_Bindings <- B_class_statics_EnvNode
B_class_statics_EnvNode <- B_ClassVal::staticEnv
B_ClassVal::staticBindings -[norank]-> B_statics_Bindings
A_class_statics_EnvNode <-- B_class_statics_EnvNode

'Edges: no effect on layout
root_Bindings::self -[norank]-> objRef_ValRef
A_fields_Bindings::self -[norank]-> objRef_ValRef
A_this_ValRef::val -[norank]-> parent_ObjectVal
B_this_ValRef::val -[norank]-> objectVal_ObjectVal


hide objectVal_ObjectVal
hide B_this_ValRef
hide B_class_statics_EnvNode
hide A_class_statics_EnvNode
@enduml
```

In the sixth step, we create the `ObjectVal` instance, whose environment is the
one built in the previous step. Now that the object exists, we add the bindings
for `this`, `self`, and `super` to the field bindings of the fourth step: `this`
refers to the new object, `self` to `objRef`, and `super` to the parent object.

```plantuml
@startuml
skinparam fileFontName monospaced

'Environments (the object's chain, blue in Alain's drawings)
map "root:EnvNode" as root_EnvNode #line:blue {
}

map "A_statics:EnvNode" as A_statics_EnvNode #line:blue {
}

map "A_fields:EnvNode" as A_fields_EnvNode #line:blue {
}

map "A_methods:EnvNode" as A_methods_EnvNode #line:blue {
}

map "B_statics:EnvNode" as B_statics_EnvNode #line:blue {
}

map "B_fields:EnvNode" as B_fields_EnvNode #line:blue {
}

map "B_methods:EnvNode" as B_methods_EnvNode #line:blue {
}

'Bindings
map "root:Bindings" as root_Bindings {
  self =>
}

map "A_statics:Bindings" as A_statics_Bindings {
  myclass =>
  superclass =>
}

map "A_fields:Bindings" as A_fields_Bindings {
  p1 => nil
  p2 => nil
  this =>
  self =>
  super => ...
}

map "A_methods:Bindings" as A_methods_Bindings {
  m0 => ...
}

map "B_statics:Bindings" as B_statics_Bindings {
  myclass =>
  superclass =>
  s1 =>
  s2 =>
}

map "B_fields:Bindings" as B_fields_Bindings {
  f1 => nil
  f2 => nil
  this =>
  self =>
  super =>
}

map "B_methods:Bindings" as B_methods_Bindings {
  m1 => ...
  m2 =>
}

'References
map "objRef:ValRef" as objRef_ValRef {
  val => nil
}

map "A_this:ValRef" as A_this_ValRef {
  val =>
}

map "B_this:ValRef" as B_this_ValRef {
  val =>
}

'Values
map "parent:ObjectVal" as parent_ObjectVal #line:red {
  objectEnv =>
}

map "objectVal:ObjectVal" as objectVal_ObjectVal #line:red {
  objectEnv =>
}

map "m2:ProcVal" as m2_ProcVal {
  formals => ...
  body => ...
  env =>
}

'The class and its static environment
map "B:ClassVal" as B_ClassVal {
  superClass => ...
  fields => ...
  methods => ...
  staticBindings =>
  staticEnv =>
}

map "B_class_statics:EnvNode" as B_class_statics_EnvNode {
}

map "A_class_statics:EnvNode" as A_class_statics_EnvNode {
}

'Edges: the object's chain, upward (these set the rows)
root_EnvNode <-[#blue]- A_statics_EnvNode
A_statics_EnvNode <-[#blue]- A_fields_EnvNode
A_fields_EnvNode <-[#blue]- A_methods_EnvNode
A_methods_EnvNode <-[#blue]- B_statics_EnvNode
B_statics_EnvNode <-[#blue]- B_fields_EnvNode
B_fields_EnvNode <-[#blue]- B_methods_EnvNode
B_methods_EnvNode -[hidden]-> objRef_ValRef

'Edges: each environment's bindings, on the same row to its right
root_EnvNode -[#blue]> root_Bindings
A_statics_EnvNode -[#blue]> A_statics_Bindings
A_fields_EnvNode -[#blue]> A_fields_Bindings
A_methods_EnvNode -[#blue]> A_methods_Bindings
B_statics_EnvNode -[#blue]> B_statics_Bindings
B_fields_EnvNode -[#blue]> B_fields_Bindings
B_methods_EnvNode -[#blue]> B_methods_Bindings

'Edges: objects, on the same row to the left of their environments
parent_ObjectVal::objectEnv -> A_methods_EnvNode
objectVal_ObjectVal::objectEnv -> B_methods_EnvNode

'Edges: this, on the same row to the left
A_this_ValRef <- A_fields_Bindings::this
B_this_ValRef <- B_fields_Bindings::this

'Edges: methods
B_methods_Bindings::m2 -> m2_ProcVal
B_methods_EnvNode <-[norank]- m2_ProcVal::env

'Edges: the class, on the right
B_statics_Bindings <- B_class_statics_EnvNode
B_class_statics_EnvNode <- B_ClassVal::staticEnv
B_ClassVal::staticBindings -[norank]-> B_statics_Bindings
A_class_statics_EnvNode <-- B_class_statics_EnvNode

'Edges: no effect on layout
root_Bindings::self -[norank]-> objRef_ValRef
A_fields_Bindings::self -[norank]-> objRef_ValRef
B_fields_Bindings::self -[norank]-> objRef_ValRef
B_fields_Bindings::super -[norank]-> A_this_ValRef
A_this_ValRef::val -[norank]-> parent_ObjectVal
B_this_ValRef::val -[norank]-> objectVal_ObjectVal


hide B_class_statics_EnvNode
hide A_class_statics_EnvNode
@enduml
```

In the seventh step, we set `objRef` to refer to the newly created object. The
`ObjectVal` instance is the value returned by the `new` operator.

```plantuml
@startuml
skinparam fileFontName monospaced

'Environments (the object's chain, blue in Alain's drawings)
map "root:EnvNode" as root_EnvNode #line:blue {
}

map "A_statics:EnvNode" as A_statics_EnvNode #line:blue {
}

map "A_fields:EnvNode" as A_fields_EnvNode #line:blue {
}

map "A_methods:EnvNode" as A_methods_EnvNode #line:blue {
}

map "B_statics:EnvNode" as B_statics_EnvNode #line:blue {
}

map "B_fields:EnvNode" as B_fields_EnvNode #line:blue {
}

map "B_methods:EnvNode" as B_methods_EnvNode #line:blue {
}

'Bindings
map "root:Bindings" as root_Bindings {
  self =>
}

map "A_statics:Bindings" as A_statics_Bindings {
  myclass =>
  superclass =>
}

map "A_fields:Bindings" as A_fields_Bindings {
  p1 => nil
  p2 => nil
  this =>
  self =>
  super => ...
}

map "A_methods:Bindings" as A_methods_Bindings {
  m0 => ...
}

map "B_statics:Bindings" as B_statics_Bindings {
  myclass =>
  superclass =>
  s1 =>
  s2 =>
}

map "B_fields:Bindings" as B_fields_Bindings {
  f1 => nil
  f2 => nil
  this =>
  self =>
  super =>
}

map "B_methods:Bindings" as B_methods_Bindings {
  m1 => ...
  m2 =>
}

'References
map "objRef:ValRef" as objRef_ValRef {
  val =>
}

map "A_this:ValRef" as A_this_ValRef {
  val =>
}

map "B_this:ValRef" as B_this_ValRef {
  val =>
}

'Values
map "parent:ObjectVal" as parent_ObjectVal #line:red {
  objectEnv =>
}

map "objectVal:ObjectVal" as objectVal_ObjectVal #line:red {
  objectEnv =>
}

map "m2:ProcVal" as m2_ProcVal {
  formals => ...
  body => ...
  env =>
}

'The class and its static environment
map "B:ClassVal" as B_ClassVal {
  superClass => ...
  fields => ...
  methods => ...
  staticBindings =>
  staticEnv =>
}

map "B_class_statics:EnvNode" as B_class_statics_EnvNode {
}

map "A_class_statics:EnvNode" as A_class_statics_EnvNode {
}

'Edges: the object's chain, upward (these set the rows)
root_EnvNode <-[#blue]- A_statics_EnvNode
A_statics_EnvNode <-[#blue]- A_fields_EnvNode
A_fields_EnvNode <-[#blue]- A_methods_EnvNode
A_methods_EnvNode <-[#blue]- B_statics_EnvNode
B_statics_EnvNode <-[#blue]- B_fields_EnvNode
B_fields_EnvNode <-[#blue]- B_methods_EnvNode
B_methods_EnvNode -[hidden]-> objRef_ValRef

'Edges: each environment's bindings, on the same row to its right
root_EnvNode -[#blue]> root_Bindings
A_statics_EnvNode -[#blue]> A_statics_Bindings
A_fields_EnvNode -[#blue]> A_fields_Bindings
A_methods_EnvNode -[#blue]> A_methods_Bindings
B_statics_EnvNode -[#blue]> B_statics_Bindings
B_fields_EnvNode -[#blue]> B_fields_Bindings
B_methods_EnvNode -[#blue]> B_methods_Bindings

'Edges: objects, on the same row to the left of their environments
parent_ObjectVal::objectEnv -> A_methods_EnvNode
objectVal_ObjectVal::objectEnv -> B_methods_EnvNode

'Edges: this, on the same row to the left
A_this_ValRef <- A_fields_Bindings::this
B_this_ValRef <- B_fields_Bindings::this

'Edges: methods
B_methods_Bindings::m2 -> m2_ProcVal
B_methods_EnvNode <-[norank]- m2_ProcVal::env

'Edges: the class, on the right
B_statics_Bindings <- B_class_statics_EnvNode
B_class_statics_EnvNode <- B_ClassVal::staticEnv
B_ClassVal::staticBindings -[norank]-> B_statics_Bindings
A_class_statics_EnvNode <-- B_class_statics_EnvNode

'Edges: no effect on layout
root_Bindings::self -[norank]-> objRef_ValRef
A_fields_Bindings::self -[norank]-> objRef_ValRef
B_fields_Bindings::self -[norank]-> objRef_ValRef
B_fields_Bindings::super -[norank]-> A_this_ValRef
objRef_ValRef::val -[norank]-> objectVal_ObjectVal
A_this_ValRef::val -[norank]-> parent_ObjectVal
B_this_ValRef::val -[norank]-> objectVal_ObjectVal


hide B_class_statics_EnvNode
hide A_class_statics_EnvNode
@enduml
```

The diagram below shows both the object environments (with the chain shown in
blue and on the left) and static environments (with the chain shown in black and
on the right).

```plantuml
@startuml
skinparam fileFontName monospaced

'Environments (the object's chain, blue in Alain's drawings)
map "root:EnvNode" as root_EnvNode #line:blue {
}

map "A_statics:EnvNode" as A_statics_EnvNode #line:blue {
}

map "A_fields:EnvNode" as A_fields_EnvNode #line:blue {
}

map "A_methods:EnvNode" as A_methods_EnvNode #line:blue {
}

map "B_statics:EnvNode" as B_statics_EnvNode #line:blue {
}

map "B_fields:EnvNode" as B_fields_EnvNode #line:blue {
}

map "B_methods:EnvNode" as B_methods_EnvNode #line:blue {
}

'Bindings
map "root:Bindings" as root_Bindings {
  self =>
}

map "A_statics:Bindings" as A_statics_Bindings {
  myclass =>
  superclass =>
}

map "A_fields:Bindings" as A_fields_Bindings {
  p1 => nil
  p2 => nil
  this =>
  self =>
  super => ...
}

map "A_methods:Bindings" as A_methods_Bindings {
  m0 => ...
}

map "B_statics:Bindings" as B_statics_Bindings {
  myclass =>
  superclass =>
  s1 =>
  s2 =>
}

map "B_fields:Bindings" as B_fields_Bindings {
  f1 => nil
  f2 => nil
  this =>
  self =>
  super =>
}

map "B_methods:Bindings" as B_methods_Bindings {
  m1 => ...
  m2 =>
}

'References
map "objRef:ValRef" as objRef_ValRef {
  val =>
}

map "A_this:ValRef" as A_this_ValRef {
  val =>
}

map "B_this:ValRef" as B_this_ValRef {
  val =>
}

'Values
map "parent:ObjectVal" as parent_ObjectVal #line:red {
  objectEnv =>
}

map "objectVal:ObjectVal" as objectVal_ObjectVal #line:red {
  objectEnv =>
}

map "m2:ProcVal" as m2_ProcVal {
  formals => ...
  body => ...
  env =>
}

'The class and its static environment
map "B:ClassVal" as B_ClassVal {
  superClass => ...
  fields => ...
  methods => ...
  staticBindings =>
  staticEnv =>
}

map "B_class_statics:EnvNode" as B_class_statics_EnvNode {
}

map "A_class_statics:EnvNode" as A_class_statics_EnvNode {
}

'Edges: the object's chain, upward (these set the rows)
root_EnvNode <-[#blue]- A_statics_EnvNode
A_statics_EnvNode <-[#blue]- A_fields_EnvNode
A_fields_EnvNode <-[#blue]- A_methods_EnvNode
A_methods_EnvNode <-[#blue]- B_statics_EnvNode
B_statics_EnvNode <-[#blue]- B_fields_EnvNode
B_fields_EnvNode <-[#blue]- B_methods_EnvNode
B_methods_EnvNode -[hidden]-> objRef_ValRef

'Edges: each environment's bindings, on the same row to its right
root_EnvNode -[#blue]> root_Bindings
A_statics_EnvNode -[#blue]> A_statics_Bindings
A_fields_EnvNode -[#blue]> A_fields_Bindings
A_methods_EnvNode -[#blue]> A_methods_Bindings
B_statics_EnvNode -[#blue]> B_statics_Bindings
B_fields_EnvNode -[#blue]> B_fields_Bindings
B_methods_EnvNode -[#blue]> B_methods_Bindings

'Edges: objects, on the same row to the left of their environments
parent_ObjectVal::objectEnv -> A_methods_EnvNode
objectVal_ObjectVal::objectEnv -> B_methods_EnvNode

'Edges: this, on the same row to the left
A_this_ValRef <- A_fields_Bindings::this
B_this_ValRef <- B_fields_Bindings::this

'Edges: methods
B_methods_Bindings::m2 -> m2_ProcVal
B_methods_EnvNode <-[norank]- m2_ProcVal::env

'Edges: the class, on the right
B_statics_Bindings <- B_class_statics_EnvNode
B_class_statics_EnvNode <- B_ClassVal::staticEnv
B_ClassVal::staticBindings -[norank]-> B_statics_Bindings
A_class_statics_EnvNode <-- B_class_statics_EnvNode

'Edges: no effect on layout
root_Bindings::self -[norank]-> objRef_ValRef
A_fields_Bindings::self -[norank]-> objRef_ValRef
B_fields_Bindings::self -[norank]-> objRef_ValRef
B_fields_Bindings::super -[norank]-> A_this_ValRef
objRef_ValRef::val -[norank]-> objectVal_ObjectVal
A_this_ValRef::val -[norank]-> parent_ObjectVal
B_this_ValRef::val -[norank]-> objectVal_ObjectVal

@enduml
```

## Static definitions

The right-hand side expressions in static definitions are evaluated in the
static environment of the class, which extends the static environment of its
superclass (and so on...). For example, consider the following definitions and
expression:

```
define c = class static x = 5 end
define x = 3
<class extends c static y = x end>y
```

In the class that extends `c`, the value of `x` on the right-hand side of the
`static y = x` expression can be found in the static environment of the
superclass `c`, where `x` is bound to `5`. Thus the variable `y` is bound to
`5`, not `3`, so the expression evaluates to `5`.

Now consider a variant of the expression:

```
define c = class static xx = 5 end
define x = 3
<class extends c static y = x end>y
```

In the class that extends `c`, the value of `x` on the right-hand side of the
`static y = x` expression can be found in the static environment of superclass
`c`. But `c` does not define a variable `x`, so the value of `x` must be found
in the static environment of *its* superclass, the singleton `EnvClass` that
captures the top-level environment. Since `x` in the top-level environment is
bound to `3`, the variable `y` is bound to `3` as well, so this expression
evaluates to `3`.

The `<...>` operator, when applied to a class, extracts the static environment
of the class. When used in an expression of the form:

```
<...>exp
```

The expression `exp` is evaluated in the static environment of the given class.
This can be used to evaluate an expression that refers to any static variable in
the class.

Consider a class `c`, for example. For a static variable `x` in the class `c`,
the expression `<c>x` evaluates to the value of the variable. For a static
function `f` in the class `c`, the expression `.<c>f(...)` evaluates to the
application of `f` to its actual parameters.

When making a function application such as `.<c>f(...)`, it is important to know

* the environment in which `f` is evaluated, and
* the environment in which the actual parameters to `f` are evaluated.

To evaluate the expression `.<c>f(...)`, we evaluate the function `f` in the
environment determined by `<c>`, whereas we evaluate the the actual parameter
expressions in the environment in which the application `.<c>f(...)` is made.
For example, in

```
define f = proc(t) *(2, t)
define c =
  class
    static x = 3
    static f = proc(t) t
  end
let
  x = 5
in
  .<c>f(x)
```

the expression `.<c>f(x)` evaluates to `5`, because `f` is bound to the function
given in the static definition of `c`, but its actual parameter `x` evaluates to
`5`, since the actual parameter expression is evaluated in the local `let`
environment. **In other words**, `.<c>f(x)` is the same as `.{<c>f}(x)`.

In particular, observe that the following two expressions are not equivalent:

```
.<c>f(...)
<c>.f(...)
```

In the first expression, `f` is evaluated in the static environment of `c`. Then
the function bound to `f` is applied to the actual parameters `(...)` which are
evaluated in the current environment, *not* in the static environment of `c`.

In the second expression, the entire expression `.f(...)` is evaluated in the
static environment of `c`, which means that the actual parameters `(...)` are
also evaluated in this static environment.

In the previous full example above, if the final expression was `<c>.f(x)`
instead of `.<c>f(x)`, it would evaluate to `3`, since `x` is bound to `3` in
the static environment of `c`.

To clarify, the above two expressions can be rewritten as follows:

```
.{<c>f}(...)
<c>{.f(...)}
```

The static environment of a class ultimately ends up extending the top-level
program environment, not the environment in which the class is defined. Consider
the following code:

```
define x = 3
let
  x = 5
in
  <class end>x
```

In this example, the class is defined in the `let` environment, but its static
environment extends the top-level environment, not the `let` environment, so the
value of this expression is `3`, not `5`.

## Bang-at

There are situations in which we may want to retrieve the value of a variable in
the "local" environment in which the class is defined and not in the static
environment of the class. To do so, we predefine a static "variable'' `!@`
(called "bang-at") in every class and bind it to an object that captures the
(local) environment in which the class is defined. This binding becomes part of
the static environment of the class. The token "`!@`" is not really a variable,
so it cannot appear in the left-hand side of an assignment. Its principal use is
in expressions of the form

```
<!@>exp
```

which evaluates to the value of the expression `exp` in the local environment.

For example, consider again the expression

```
define x = 3
let
  x = 5
in
  <class end>x
```

where we observed that this expression evaluates to `3`. If we replace

```
<class end>x
```

in the above expression with

```
<class end><!@>x
```

then this expression evaluates to `5` because the `class` expression is defined
in the `let` environment, and so the environment captured by `!@` has `x` bound
to 5. The above expression can also be written as follows:

```
<<class end>!@>x
```

Observe that the "variable" `!@` is only defined in the static environment of a
class and is bound to an object that captures the environment in which the class
is defined. If used anywhere else, it will throw an "unbound variable"
exception.

## At

The special operator `@` returns an object that captures the *current*
environment, whatever that may be. This operator may be used to pass a captured
environment as an argument to a function application or to assign it to a
variable for later reference.

```
AtExp
%%%
def eval(self, env):
    return ObjectVal(env)
%%%
```

The special operator `@@` does the same thing, except that it also displays the
current environment in a human-readable way.

Notice that `@` is meaningful in *any* expression context — because every
expression is evaluated in *some* environment — but that `!@` is only meaningful
in an expression that appears in the context of a class, and its value
represents an environment entirely separate from the static environment of the
class.

Assuming the following definitions:

```
define x = 11
define y = 42
define z = 666
define xyenv =
  let
    x = 3
    y = 5
  in
    @
```

Then each of the following expressions returns the indicated results as show in
the table below:

Expression | Result
-|-
`<@>x`     | `11`
`<@>y`     | `42`
`<@>z`     | `666`
`<xyenv>x` | `3`
`<xyenv>y` | `5`
`<xyenv>z` | `666`

Observe that for any expression exp, the following two expressions evaluate to
the same values:

```
<@>exp
exp
```

Unlike the `new` operator in Java or C++, our `new` operator does not take any
arguments, and all of the fields are initialized to `nil`. We can, of course,
initialize fields by calling a method. For instance, this example

```
let
  c = class
        field x
        field y
        method init = proc(a, b) { set x = a ; set y = b ; self }
      end
  in
    let
      o = .<new c>init(3, 4)
    in
      <o>+(x, y)
```

returns `7`.

Since the `init` method returns `self`, the value of the expression
`.<new c>init(3, 4)` is the *same* object as the one created by the expression
`new c`, except that its fields `x` and `y` are set to values 3 and 4,
respectively.

You might be inclined to think that `.<new c>init(a, b)` is the same as
`<new c>{ set x = a ; set y = b ; self}`, but the bindings for `a` and `b` may
be different in these two expressions.

In the previous example, the `init` method is invoked separately, after the
object is created using `new`, and not as part of the object creation itself.
Naming this function "`init`" is not a requirement. A class can have several
methods that initialize its fields, much as a Java class can have several
constructors. Unlike Java, the `OBJ` language can apply its methods — even the
ones intended to initialize the fields — at any time.

Consider the following definitions:

```
define c =
    class
        field x
        method init = proc() {set x = 5 ; self}
        method foo = proc() {set x = add1(x) ; self}
    end

define o = .<new c>init()
```

Then each of the following expressions returns the indicated results as show in
the table below:

Expression          | Result
-|-
`<o>x`              | `5`
`<o>{.foo() ; x}`   | `6`
`<o>{.init() ; x }` | `5`

## Display

The `OBJ` language has three additional expressions, with the following grammar
rules:

```
<Exp:DisplayExp> ::= DISPLAY <Exp>
<Exp:Display1Exp> ::= DISPLAY1 <Exp>
<Exp:NewlineExp> ::= NEWLINE
```

The `DISPLAY`, `DISPLAY1`, and `NEWLINE` tokens are defined by

```
token DISPLAY 'display'
token DISPLAY1 'display#'
token NEWLINE 'newline'
```

Evaluating a `DisplayExp` expression results in evaluation of its `<exp>` part
in the current environment; this value's `str` representation is then displayed
on standard output, and the value is returned as the value of the `DisplayExp`
expression. `Display1Exp` is like `DisplayExp` except that the displayed value
is followed by a single space. The value of a `NewlineExp` expression is `nil`,
and a newline is displayed on standard output.

Here are examples of how to use `display`, `display#`, and `newline`:

```
let
  x = 3
  y = 5
  z = 8
in
  { display x ; newline
  ; display y ; newline
  ; display z ; newline
  ; nil
  }
```

Evaluating this expression results in displaying the following to standard
output (omitting the final `nil`):

```
3
5
8
```

If the `newline` expressions are removed, the output appears as follows
(omitting the final `nil`):

```
358
```

If `display` is then replaced by `display#`, the output appears as follows:

```
3 5 8
```

Consider the following `OBJ` program:

```
define summer =
  class
    field acc
    method init = proc() {set acc = 0 ; self}
    method sum = proc(t) {set acc = +(acc, t) ; self}
    method show = proc() {display acc ; newline ; self}
  end
```

Here's an example of how this class might be used to find and display the sum of
the integers `1`, `3`, `5`, and `7`:

```
define o = .<new summer>init()
.<o>sum(1)
.<o>sum(3)
.<o>sum(5)
.<o>sum(7)
.<o>show()
```

Since `init` and `sum` both return `self`, the following "one-liner" would
accomplish the same thing:

```
.<.<.<.<.<.<new summer>init()>sum(1)>sum(3)>sum(5)>sum(7)>show()
```

## Mangle

Since we often find ourselves encountering expressions like the following:

```
.<.<.<.<.<.<new summer>init()>sum(1)>sum(3)>sum(5)>sum(7)>show()
```

we introduce a short-hand way of writing this:

```
!<new summer>init()>sum(1)>sum(3)>sum(5)>sum(7)>show()!>
```

The token `LLANGLE`, defined as the string `!<`, introduces an expression —
which must evaluate to an environment (class or object) — followed by a sequence
of zero or more function applications, each preceded by `>`. Each function is
evaluated in the environment of the previous class or object, and the function
application itself must return another object, whose environment is then used to
evaluate the next function, and so on. The entire expression is terminated by a
`RRANGLE` token, defined as `!>`. Note that the actual parameter expressions are
evaluated in the environment in which the entire expression appears.

Here are the associated grammar rules:

```
<Exp:EenvExp>    ::= LLANGLE <Exp> <Mangle> RRANGLE
<Mangle>         **= RANGLE <Exp> LPAREN <Rands> RPAREN
```

The BNF symbol `mangle` should suggest "multiple angle (brackets)", but it also
could also appropriately be interpreted as a twisted mess.

Here is the implementation of how to evaluate an `EenvExp`` expression.

```
EenvExp
%%%
def eval(self, env):
    v = self.exp.eval(env)  # the environment object
    return self.mangle.eval(v, env)
%%%
```

The expression `exp` is evaluated in the current environment. Its value `v`,
along with the current environment, is passed to the `mangle` object, which then
evaluates the subsequent function applications.

A `mangle` object consists of a list of `Exp` objects and a list of `Rands`
objects.

Here is the code for `eval` in the `Mangle` class:

```
def eval(self, v, env):
    # The message expression is evaluated in the *receiver's* environment,
    # while its operands are evaluated in the *caller's* environment. The
    # asymmetry is deliberate.
    for e, rands in zip(self.expList, self.randsList):
        p = e.eval(v.env())
	      args = rands.evalRands(env)
        v = p.apply(args, env)
    return v
```

Each `Exp` is evaluated in the environment defined by the value `v` (which must,
perforce, be a class or object), and this must evaluate to a `ProcVal` (named
`p` in this code). The arguments to `p` are evaluated in the outside environment
`env` (*not* in the environment defined by `v`) from the corresponding `Rands` object. The function `p` is then applied to these arguments, and the resulting
application becomes the new `v`. This is repeated until all of the `Mangle`
applications are performed. The final value `v` is returned as the result of the
`EenvExp` expression.

## Dynamic dispatch

In method application, `self` always refers to the base object, even if `self`
appears in the definition of a superclass method. This is what makes dynamic
dispatch work!

Consider these definitions:

```
define c1 =
  class
    method m1 = proc() 1
    method m2 = proc() <self>m1()
  end
define c2 =
  class extends c1
    method m1 = proc() 2
  end
define o1 = new c1
define o2 = new c2
```

Then each of the following expressions returns the indicated results as show in
the table below. Note in the particular the third entry.

Expression  | Result
-|-
`.<o1>m1()` | `1`
`.<o2>m1()` | `2`
`.<o2>m2()` | `2`

The following program gives another example of dynamic dispatch.

```
define shape =
  class
    method area = proc() 0 % shapeless
  end

define rectangle =
  class extends shape
    field l % length
    field w % width
    method init = proc(l, w) {set <this>l = l ; set <this>w = w ; self}
    method area = proc() *(l, w)
  end

define circle =
  class extends shape
    field r % radius
    method init = proc(r) {set <this>r = r ; self}
    method area = proc() *(3, *(r, r)) % a bit of an underestimate
  end

define r = .<new rectangle>init(4, 5) % a rectangle with length 4 and width 5
define c = .<new circle>init(2)       % a circle with radius 2
define s = new shape
```
