Pydantic Models
===============
`pydantic <https://docs.pydantic.dev/>`_ validates data by declaring it as a
class. Each field has a name and a type, and a valid input becomes an instance
with typed attributes. With Pydantic Filters, the ``phx-filters-pydantic``
package, you declare your data as a pydantic model and give each field a
filter chain to validate it. The model takes the place of a
:py:class:`filters.FilterMapper` and the :py:class:`filters.FilterRunner`
around it.

The package adds two names, both in the ``filters_pydantic`` module:

* ``FilterField`` runs a filter chain as the validation for one field of a
  pydantic model. Most of this page is about ``FilterField``.
* ``PydanticModel`` is a filter that validates a value against a pydantic
  model, for code that keeps its chains and wants a model inside one.

The package's
`API reference <https://phx-filters-pydantic.readthedocs.io/en/latest/api.html>`_
lists every argument.

What Changes When You Use a Model
---------------------------------
Here is one input validated both ways. With Filters alone, a
:py:class:`filters.FilterMapper` holds a chain for each key, and you read
the result from a :py:class:`filters.FilterRunner`:

.. code-block:: python

   import filters as f

   spec = f.FilterMapper(
       {
           "id": f.Required | f.Int | f.Min(1),
           "name": f.Required | f.Unicode | f.Strip,
       }
   )

   runner = f.FilterRunner(spec, {"id": "42", "name": " Phoenix "})
   if runner.is_valid():
       person = runner.cleaned_data
       # {'id': 42, 'name': 'Phoenix'}
   else:
       errors = runner.errors

With a model, each key becomes a field, and pydantic raises an exception
for an invalid input:

.. code-block:: python

   import filters as f
   from filters_pydantic import FilterField
   from pydantic import BaseModel, ValidationError


   class Person(BaseModel):
       id: int = FilterField(f.Required | f.Int | f.Min(1))
       name: str = FilterField(f.Required | f.Unicode | f.Strip)


   try:
       person = Person.model_validate({"id": "42", "name": " Phoenix "})
       # Person(id=42, name='Phoenix')
   except ValidationError as exc:
       errors = exc.errors()

The chains are the same, and they still do the validation. Three things
around them change:

* **The result has types.** ``runner.cleaned_data`` is a dict that a type
  checker types as :py:obj:`~typing.Any`, so the type checker accepts a
  misspelt key such as ``person["idd"]``. ``Person`` is a class, so a type
  checker knows that ``person.id`` is an ``int``, and reports ``person.idd``.
* **The shape lives in one place.** The class is the list of keys, their
  types, and their rules. Other code can name ``Person`` in a type hint, and
  tools that read pydantic models, such as FastAPI, can use it.
* **The calling code changes.** A model has no ``is_valid()``,
  ``cleaned_data``, or ``errors``. You call ``model_validate()`` and catch
  pydantic's ``ValidationError``.

Keep a :py:class:`filters.FilterMapper` where the keys are known only at
runtime, where your code branches on error codes, or where the result must
keep keys that are not in the spec. A model is also stricter than a mapper
in several ways. :ref:`pydantic:Move a FilterMapper Spec to a Model` lists
them.

Installing
----------
Pydantic Filters needs Filters v4. If your project uses Filters v3, read
:doc:`upgrading_to_v4` first.

Install Filters with the ``pydantic`` extra::

    pip install 'phx-filters[pydantic]>=4'

The extra installs ``phx-filters-pydantic``, which installs pydantic. To
combine the extra with the others, separate the names with commas, for
example ``'phx-filters[django,pydantic]>=4'``.

Run a Chain in a Model Field
----------------------------
Wrap a chain in ``FilterField`` and assign the result to a field, where
``pydantic.Field`` would go:

.. code-block:: python

   class Person(BaseModel):
       id: int = FilterField(f.Required | f.Int | f.Min(1))
       name: str = FilterField(f.Required | f.Unicode | f.Strip)

The chain runs first, on the raw input. pydantic then validates the chain's
output against the field's type hint. So use the chain's output type as
the type hint, unless you want pydantic to convert the output;
:ref:`pydantic:Use the Annotated Form` covers that case.

If the chain rejects a value, ``model_validate()`` raises pydantic's
``ValidationError``. The error for a field joins the messages of that
field's filter errors with ``;``:

.. code-block:: python

   Person.model_validate({"id": "0", "name": "Phoenix"})
   # pydantic_core.ValidationError: 1 validation error for Person
   # id
   #   Value error, Value is too small (must be >= 1). [type=value_error, ...]

Build a model from untrusted data with ``model_validate()``, not with keyword
arguments. A type checker compares ``Person(id="42", ...)`` with the type
hints and reports the ``str``, although the chain would convert it.

Give a Field a Default or a Constraint
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
``FilterField`` passes every other keyword argument to ``pydantic.Field``, so
a field can have a default, a description, an alias, or a constraint on the
chain's output:

.. code-block:: python

   class Config(BaseModel):
       retries: int = FilterField(f.Int | f.Min(0), default=3, le=10)

Give the default by keyword. Unlike ``pydantic.Field``, ``FilterField`` does
not accept a positional default.

.. warning::

   **The chain does not run on a default**

   pydantic uses a default as it is, so a chain that ends in
   ``f.Optional("en")`` does not turn a default of ``None`` into ``"en"``.
   Write the value that you want as the default, as in ``default="en"``, or
   set pydantic's ``validate_default`` on the field or the model.

In a pydantic dataclass, a field without a default can't follow a
``FilterField`` field, as with ``pydantic.Field``. List that field first, pass
``kw_only=True`` to the dataclass decorator, or use
:ref:`the Annotated form <pydantic:Use the Annotated Form>`.

Move a FilterMapper Spec to a Model
-----------------------------------
Each key of the spec becomes a field, and the key's chain moves into a
``FilterField`` call. The code that calls the spec changes too, as
:ref:`pydantic:What Changes When You Use a Model` shows.

A model is stricter than the :py:class:`filters.FilterMapper` that it
replaces. Check each row of this table before you move a spec. The table
covers the differences that change a result or an error:

.. list-table::
   :header-rows: 1
   :widths: 22 39 39

   * - Case
     - :py:class:`filters.FilterMapper`
     - Model
   * - The input lacks a key
     - The mapper passes ``None`` to the chain, unless you set
       ``allow_missing_keys=False``. A chain that ends in
       ``f.Optional("en")`` then outputs ``"en"``.
     - pydantic rejects the input with ``Field required`` before the chain
       runs, unless the field has a default. The chain does not run on the
       default.
   * - A value is ``None``
     - Most filters pass ``None`` through, so the result holds ``None``.
     - pydantic rejects ``None`` after the chain, unless the type hint
       allows ``None``, as ``str | None`` does.
   * - The input has a key that is not in the spec
     - The result keeps the key, unless you set ``allow_extra_keys=False``.
     - pydantic drops the key. To reject the key, set ``extra="forbid"`` in
       the model's ``model_config``.
   * - A chain outputs a type that differs from the type hint
     - Does not apply, because a spec has no type hints.
     - pydantic converts the output where it can, and rejects it otherwise.
   * - A value is invalid
     - :py:attr:`filters.FilterRunner.errors` holds a code and a message
       for each filter error.
     - ``ValidationError`` holds one error for each field, which joins the
       messages of that field's filter errors. It does not hold the codes.

For example, this spec accepts an input without ``name`` and gives a missing
``lang`` the value ``"en"``:

.. code-block:: python

   spec = f.FilterMapper(
       {
           "id": f.Required | f.Int | f.Min(1),
           "name": f.Unicode | f.Strip,
           "lang": f.Unicode | f.Optional("en"),
       }
   )

To keep that behaviour in a model, give each of those fields a default, and
allow ``None`` in the type hint of ``name``:

.. code-block:: python

   class Person(BaseModel):
       id: int = FilterField(f.Required | f.Int | f.Min(1))
       name: str | None = FilterField(f.Unicode | f.Strip, default=None)
       lang: str = FilterField(f.Unicode | f.Optional("en"), default="en")


   Person.model_validate({"id": "42"})
   # Person(id=42, name=None, lang='en')

Two kinds of key need more than a new field:

* **A key that is not a valid Python name**, such as ``first-name``. Name the
  field ``first_name`` and pass ``alias="first-name"`` to ``FilterField``.
* **A key whose chain holds a** :py:class:`filters.FilterMapper` **or a**
  :py:class:`filters.FilterRepeater`. Keep the chain in a ``FilterField`` call
  and use the chain's output type as the type hint, as in
  ``tags: list[str] = FilterField(f.FilterRepeater(f.Unicode | f.Strip))``.
  Or move a nested mapper to a model of its own, and use that model as the
  type hint of a field without a ``FilterField`` call.

Check a Chain Against Its Type Hint
-----------------------------------
mypy compares the chain's output type with the field's type hint, and
reports a field whose chain can't output that type:

.. code-block:: python

   class Ticket(BaseModel):
       # error: Incompatible types in assignment (expression has type "str",
       # variable has type "int")  [assignment]
       number: int = FilterField(f.Unicode)

Fix an ``[assignment]`` Error
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Find the cause of the error, then apply the fix for that cause:

* **The chain or the type hint is wrong**, as in ``Ticket``. Change the one
  that is wrong. ``Ticket`` needs ``f.Int`` in its chain or ``str`` as its
  type hint.
* **The type hint doesn't allow the type of the default**, as in
  ``name: str = FilterField(f.Unicode, default=None)``. Widen the type hint
  to ``str | None``.
* **The field works, because pydantic converts the chain's output.** mypy
  reports ``when: datetime = FilterField(f.Unicode | f.Strip)``, although
  pydantic converts the chain's ``str`` to a ``datetime``. mypy also reports
  a chain that is typed wider than its field, such as a custom
  :py:class:`filters.BaseFilter`\ ``[object]`` on an ``int`` field. For both,
  :ref:`pydantic:Use the Annotated Form`.

Know the Limits of the Check
~~~~~~~~~~~~~~~~~~~~~~~~~~~~
mypy does not report these mistakes:

* **A missing required field.** mypy reads ``FilterField(...)`` as a default
  value, so it treats the field as optional and accepts ``Person()``. pydantic
  still rejects the missing value at runtime.
* **A chain typed** ``Any``. :py:class:`filters.FilterMapper`,
  :py:class:`filters.FilterRepeater`, and :py:class:`filters.Required` alone
  are typed :py:obj:`~typing.Any`, so mypy accepts them for any type hint.
* **A chain that declares a type but passes** ``None`` **through.** mypy
  trusts the declared type. :py:class:`filters.Unicode` declares ``str`` but
  passes ``None`` through. So ``name: str = FilterField(f.Unicode)`` passes
  mypy, but pydantic rejects ``None`` at runtime. To reject ``None`` in the
  chain, start the chain with :py:class:`filters.Required`.
* **A misspelt option.** mypy doesn't check the keyword arguments that
  ``FilterField`` passes to ``pydantic.Field``. It accepts
  ``FilterField(f.Int, defualt=3)``, and the field is then required at
  runtime.

Use the Annotated Form
~~~~~~~~~~~~~~~~~~~~~~
``FilterField`` also works as :py:data:`typing.Annotated` metadata. In this
form, mypy doesn't compare the chain with the type hint:

.. code-block:: python

   from datetime import datetime
   from typing import Annotated


   class Event(BaseModel):
       when: Annotated[datetime, FilterField(f.Unicode | f.Strip)]

Use this form for a field that relies on pydantic's conversion, as ``when``
does. Use it too for a model that your code builds by keyword, such as
``Event(when=...)``, because mypy reports a missing field in this form.

In this form, put a default after the type hint, not in the ``FilterField``
call. mypy doesn't see a ``default`` inside the metadata, so it reports the
field as missing:

.. code-block:: python

   class Profile(BaseModel):
       nickname: Annotated[str | None, FilterField(f.Unicode)] = None

The two forms order validators differently, which matters only if a field
also has one of pydantic's ``BeforeValidator`` objects in its type hint. In
the ``Annotated`` form, position decides the order. pydantic runs
before-validators from right to left, so a ``BeforeValidator`` listed before
``FilterField`` runs after the chain. Where ``FilterField`` is assigned to
the field, a ``BeforeValidator`` in the type hint always runs before the
chain. For a ``BeforeValidator`` that must run after the chain, use the
``Annotated`` form and list the ``BeforeValidator`` before ``FilterField``.

Use a Model as a Filter
-----------------------
``PydanticModel`` works in the other direction. It is a filter that validates
its input against a pydantic model, so a model can sit anywhere that a filter
can, for example inside a :py:class:`filters.FilterMapper` or a
:py:class:`filters.FilterRepeater`:

.. code-block:: python

   import filters as f
   from filters_pydantic import PydanticModel
   from pydantic import BaseModel


   class Address(BaseModel):
       postcode: str


   schema = f.FilterMapper({"address": f.Required | PydanticModel(Address)})

   runner = f.FilterRunner(schema, {"address": {"postcode": "6011"}})
   runner.cleaned_data
   # {'address': Address(postcode='6011')}

A valid input becomes an instance of the model.

.. warning::

   ``PydanticModel`` **passes** ``None`` **through, as most filters do**

   Without :py:class:`filters.Required` before it, the schema above accepts
   ``{}`` and ``{"address": None}``, and the result is ``{'address': None}``.
   :py:class:`filters.Required` also rejects an empty value, so
   ``{"address": {}}`` fails with ``This value is required.`` before the
   model sees it, even if every field of the model has a default.

``PydanticModel`` reports each pydantic validation error as a filter error of
its own, with the dotted path of the field in the key and the code
``invalid``:

.. code-block:: python

   runner = f.FilterRunner(schema, {"address": {"city": "Wellington"}})
   runner.is_valid()
   # False
   runner.errors
   # {'address.postcode': [{'code': 'invalid', 'message': 'Field required'}]}

``PydanticModel`` is registered as an :doc:`extension </extensions>`, so
``f.ext.PydanticModel`` reaches it without an import of ``filters_pydantic``:

.. code-block:: python

   schema = f.FilterMapper({"address": f.Required | f.ext.PydanticModel(Address)})

A type checker types every name in ``f.ext`` as a plain
:py:class:`filters.BaseFilter`, so mypy reports the argument in
``f.ext.PydanticModel(Address)``. If you run a type checker, import
``PydanticModel`` from ``filters_pydantic``.

``FilterField`` is a function, not a filter, so it is not in ``f.ext``.
Import it from ``filters_pydantic``.

Share a Chain Between Fields
----------------------------
Filters keeps the state of a run on the filter instances, so two threads
that run one instance at the same time can swap errors.
:ref:`getting_started:Using Filters From Several Threads` describes the
limitation. If your program validates on one thread only, skip to
:ref:`pydantic:Keep a Field's Filters Out of a FilterMapper`.

A chain built inline, such as ``f.Required | f.Unicode | f.Strip``, is shared
by every validation of its field. Each ``FilterField(...)`` call therefore
makes a lock, and only one thread at a time runs that call's chain.

Reusing the result of one call is safe, because every use shares that one
lock. Fields that share a result also share its default and its other
``pydantic.Field`` options:

.. code-block:: python

   title_field = FilterField(f.Required | f.Unicode | f.MaxLength(50))


   class Article(BaseModel):
       # Safe: one FilterField call, so one lock covers both fields
       title: str = title_field
       subtitle: str = title_field

.. caution::

   **A filter instance that is used outside its** ``FilterField`` **call can
   accept an invalid value**

   The call's lock does not cover the other uses, so two threads can run the
   instance at the same time. One validation can then accept an invalid
   value, and another can reject a valid one. A filter instance is used
   outside its call in each of these cases:

   * Two ``FilterField`` calls receive the same chain.
   * Code outside pydantic runs the chain.
   * A shared chain is combined into two others with ``|``, on either side.
   * A shared chain is nested in a :py:class:`filters.FilterMapper` or a
     :py:class:`filters.FilterRepeater`.

   Each of these reuses the shared chain's filter instances, because Filters
   does not copy them:

   .. code-block:: python

      text_chain: f.FilterChain[str] = f.Unicode | f.Strip


      class Article(BaseModel):
          # Unsafe: both chains hold text_chain's own Unicode and Strip filters
          title: str = FilterField(text_chain | f.MaxLength(50))
          body: str = FilterField(text_chain | f.MaxLength(2000))

``text_chain`` needs its type hint. Without the type hint, mypy reads two
filter classes joined by ``|`` and assigned to a variable as a union of two
types, not as a chain. mypy then rejects the variable wherever a chain is
expected.

There are two fixes. The first is to make the shared chain a
:ref:`filter macro <writing_filters:Macros>`. A macro builds new filters each
time a chain uses it, so each field gets filter instances of its own:

.. code-block:: python

   @f.filter_macro
   def CleanText() -> f.FilterChain[str]:
       return f.Unicode | f.Strip


   class Article(BaseModel):
       title: str = FilterField(CleanText | f.MaxLength(50))
       body: str = FilterField(CleanText | f.MaxLength(2000))
       summary: str = FilterField(CleanText)

The second fix covers every case in the list above. Pass ``FilterField`` a
callable that takes no arguments and builds every filter each time it runs.
Each validation then gets a chain of its own and skips the lock, so this is
also the fix for a slow chain, such as one that reads a database, where the
lock makes concurrent validations of the field wait for each other:

.. code-block:: python

   class Article(BaseModel):
       title: str = FilterField(lambda: f.Unicode | f.Strip | f.MaxLength(50))

A filter class counts as such a callable, as in ``FilterField(f.Unicode)``.
The callable may use filter classes and filter macros, as in
``lambda: CleanText | f.MaxLength(50)``, because each call builds new
instances from them. The callable must not use a filter instance that
already exists. ``lambda: text_chain | f.MaxLength(50)`` and
``lambda: f.Required | text_chain`` are both unsafe, because every call
reuses the filter instances of ``text_chain``.

Keep a Field's Filters Out of a FilterMapper
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
A filter instance that a :py:class:`filters.FilterMapper` or a
:py:class:`filters.FilterRepeater` also holds mislabels its errors, even on
one thread. Once a :py:class:`filters.FilterMapper` holds a filter, that
filter's errors carry the mapper's key wherever else the filter runs. If a
``title`` field uses a chain that a :py:class:`filters.FilterMapper` also
holds under ``name``, the field's error message starts with ``name:``. A
:py:class:`filters.FilterRepeater` does the same once it has run, with the
last list index that it processed, such as ``1:``.

To avoid the wrong label, give the field filter instances of its own. Build
the field's chain from a :ref:`filter macro <writing_filters:Macros>`, or
pass ``FilterField`` a callable that builds every filter, as
:ref:`pydantic:Share a Chain Between Fields` shows. See
`issue #175 <https://github.com/todofixthis/filters/issues/175>`_.
