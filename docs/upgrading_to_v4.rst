Upgrading to Filters v4
=======================

`Filters v4 <https://github.com/todofixthis/filters/releases/tag/4.0.0b1>`_ makes
every filter generic over its output type, so a type checker can follow a value
all the way through a chain. That part is free — your own filters need no
changes. But four changes can break code that worked in Filters v3, and two of
them can do it silently. A few bug fixes also change results; see
:ref:`upgrade-v4-bug-fixes`. And if you run mypy, it checks your calls into
Filters for the first time, which can report errors in code you haven't
touched; see :ref:`upgrade-v4-type-parameters`.

.. note::

   This guide covers the v4 beta. The typing surface may still shift before
   4.0.0 final.

Installing the beta
-------------------
Pre-release versions aren't selected by default, so ask for this one
explicitly by pinning it::

    pip install 'phx-filters==4.0.0b1'

Or, with `uv <https://docs.astral.sh/uv/>`_::

    uv add 'phx-filters==4.0.0b1'

If the beta bites, going back is just as explicit::

    pip install 'phx-filters<4'

Or, with uv, which records the change in ``pyproject.toml`` and ``uv.lock`` so
the next ``uv sync`` doesn't reinstall the beta::

    uv add 'phx-filters<4'

.. warning::

   **Filters v4 changes its runtime dependencies**

   It raises two of them by a major version:

   * ``python-dateutil>=4,<5``, where Filters v3 requires ``>=2,<3``
   * ``phx-class-registry>=6,<7``, where Filters v3 requires ``>=5,<6``

   If anything else in your project caps either package below these versions,
   Filters v4 conflicts with it. ``uv add`` reports the conflict and installs
   nothing. pip does the same only when the package that sets the cap is named
   in the same command, for example through ``-r requirements.txt``.
   Otherwise pip installs Filters v4, prints ``ERROR: pip's dependency
   resolver does not currently take into account all the packages that are
   installed``, and leaves the other package broken, so run ``pip check``
   afterwards. Upgrade or loosen that
   package first, or stay on Filters v3 until a release of it lifts the cap.
   If your own code uses
   ``python-dateutil``, check its
   `changelog <https://github.com/dateutil/dateutil/releases>`_ for the 3.0
   and 4.0 changes too.

   It also adds ``typing-extensions>=4.15.0``. If you vendor your dependencies
   or install from a private mirror, add it before you upgrade.

The ``phx-filters[django]`` and ``phx-filters[iso]`` extras install
``phx-filters-django`` and ``phx-filters-iso``. The releases of those packages
that are built and tested against Filters v4 are betas too, so the extras
alone leave you on Django Filters 4.0.0 and ISO Filters 3.2.0, which predate
v4. Name the betas as well::

    pip install 'phx-filters[django,iso]==4.0.0b1' 'phx-filters-django==5.0.0b1' 'phx-filters-iso==4.0.0b1'

``uv add`` takes the same arguments. To go back from these, downgrade all
three packages, with either tool::

    pip install 'phx-filters<4' 'phx-filters-django<5' 'phx-filters-iso<4'

Each has breaking changes of its own, mostly in type checking. See
`Upgrading to Django Filters v5 <https://github.com/todofixthis/filters-django/blob/main/docs/upgrading_to_v5.rst>`_
and
`Upgrading to ISO Filters v4 <https://github.com/todofixthis/filters-iso/blob/main/docs/upgrading_to_v4.rst>`_.

At a Glance
-----------
Ordered by how likely each is to affect your code, not by how loud the
failure is — the last one gives no warning at all, but tripping it takes a
subclass check on these specific filters, which most code never does. The one
before it is loud for some custom filters and silent for others:

.. list-table::
   :header-rows: 1
   :widths: 30 30 40

   * - Change
     - How it surfaces
     - How to find it
   * - :ref:`upgrade-v4-none`
     - :py:class:`TypeError` when the chain is *built*. For chains defined at
       module scope, that's on import — but only if your test suite imports
       that module.
     - A type checker flags every one immediately; if you don't have one,
       consider adopting one. Otherwise,
       ``rg -U 'f\.\w+(?:\([^)]*\))?\s*\|\s*None'`` catches chains built off
       the conventional ``import filters as f`` alias, though not one
       assembled through an intermediate variable.
   * - :ref:`upgrade-v4-split`
     - :py:class:`ValueError` when the filter is *constructed*. For one
       built at module scope, that's on import.
     - ``rg -U 'Split\([^)]*,'`` — a candidate list to eyeball; check each
       hit for a ``keys`` argument
   * - :ref:`upgrade-v4-run-state`
     - :py:class:`TypeError` or :py:class:`AttributeError` when a custom
       filter is *constructed*, if its ``__init__`` passes ``parent`` or
       ``key`` to ``resolve_filter()`` or assigns either attribute. If its
       ``_apply`` does, every value fails with the code ``exception``. Only
       custom filters that hold other filters do either. **Nothing** where
       a custom filter applies a stored child with ``child.apply()``, or
       where code reads ``parent``, ``key``, ``handler`` or ``_has_errors``
       outside ``apply()``.
     - ``rg 'resolve_filter\('`` — a candidate list; check each hit for a
       second or third argument. ``rg '\._?(parent|key)\s*=[^=]'`` finds
       the assignments. For each filter these find, check how it applies the
       child. ``rg '_apply_item'`` finds a ``FilterMapper`` or
       ``FilterRepeater`` subclass that applies its children itself.
       ``rg '\._has_errors'`` — a hit outside an ``_apply`` method, or one
       that reads another filter's flag, is a silent case. Nothing narrower
       finds a read of ``parent``, ``key`` or ``handler`` outside
       ``apply()``.
   * - :ref:`upgrade-v4-siblings`
     - **Nothing.** No exception, no warning — a check silently returns
       ``False`` and your code takes the other branch.
     - ``rg -U '(?s)(isinstance|issubclass)\(.{0,120}?\b(ByteString|Date|Datetime|Unicode)\b'``

.. _upgrade-v4-none:

Chaining with ``None``
----------------------
.. important::

   In Filters v3, ``some_filter | None`` silently did nothing. In Filters v4 it
   raises :py:class:`TypeError`::

      TypeError: None is not compatible with Int in a filter chain; use NoOp
      instead, or Optional[Int] in a type annotation.

The silent no-op hid a common typo, and it had no sensible type: a chain whose
next link might be absent can't be checked. Use :py:class:`filters.NoOp`
explicitly instead.

The :py:class:`TypeError` fires when the chain is *constructed*, not when it
runs, so a chain built at module scope raises on import.

Filters v3:

.. code-block:: python

   chain = f.Unicode | None | f.Strip

Filters v4:

.. code-block:: python

   chain = f.Unicode | f.NoOp | f.Strip

This most often shows up when a chain is assembled from parts that may
legitimately be absent:

Filters v3:

.. code-block:: python

   def build_chain(extra=None):
       return f.Unicode | extra

Filters v4:

.. code-block:: python

   def build_chain(extra=f.NoOp):
       return f.Unicode | extra

.. note::

   Only the ``|`` operator is affected.
   :py:meth:`filters.BaseFilter.resolve_filter` and ``FilterCompatible`` still
   accept ``None``, so a filter that accepts ``None`` from its own caller keeps
   working.

   ``None`` on the *left* — ``None | f.Int()`` — raised :py:class:`TypeError` in
   Filters v3 as well, and is unchanged.

.. tip::

   The ``Optional`` named in the error message is :py:obj:`typing.Optional`,
   used in a type annotation — not the :py:class:`filters.Optional` filter.

.. _upgrade-v4-split:

Split with an empty ``keys``
----------------------------
.. important::

   ``f.Split(pattern, keys=[])`` — an empty ``keys``, not ``None`` — now
   raises :py:class:`ValueError` immediately::

      ValueError: keys must not be empty; pass None for list output instead.

Filters v3 branched on whether ``keys`` was *truthy*, so an empty ``keys`` fell
through to the list branch and returned a list. Filters v4 branches on
``keys is not None``, which is what the documented behaviour always described:
an empty ``keys`` caps the split at zero items, and nothing fits — so rather
than let every ``apply()`` call fail on that, it's rejected up front, where the
mistake was actually made.

.. note::

   Why not just fall back to a list, the way Filters v3 did? The two
   constructor overloads dispatch on the *type* of ``keys`` — ``None``
   versus ``Sequence[str]`` — not its value, and there is no way to type
   "a non-empty sequence" separately from "a sequence." For a *computed*
   ``keys``, a type checker can't know whether it will be empty at
   runtime, so it infers ``Split[dict[str, str]]`` for any non-``None``
   ``keys`` regardless. Falling back to a list on empty input would make
   that inference silently wrong: code trusting the dict type would only
   fail later, at whatever call site used the result — further from the
   mistake, and with no exception pointing back to it.

The :py:class:`ValueError` fires when the filter is *constructed*, not when it
runs, so a filter built at module scope raises on import.

If you were relying on the old behaviour, pass ``None`` — the default:

Filters v3:

.. code-block:: python

   >>> f.Split(":", keys=[]).apply("a:b")
   ['a', 'b']

Filters v4:

.. code-block:: python

   >>> f.Split(":").apply("a:b")
   ['a', 'b']

.. tip::

   This is most likely to bite where ``keys`` is computed rather than written
   out — ``keys=[k for k in fields if ...]`` that happens to select nothing. In
   Filters v3 that quietly returned a list; it now raises as soon as that
   ``Split`` is built, which is the point.

.. _upgrade-v4-siblings:

ByteString and Date are no longer subclasses
--------------------------------------------
.. important::

   :py:class:`filters.ByteString` no longer subclasses
   :py:class:`filters.Unicode`, and :py:class:`filters.Date` no longer
   subclasses :py:class:`filters.Datetime`. Each pair is now two siblings
   sharing a private base class:

   .. code-block:: python

      >>> issubclass(f.ByteString, f.Unicode)
      False
      >>> isinstance(f.ByteString(), f.Unicode)
      False

**Nothing will tell you about this change.** There is no exception
and no warning: a check that used to be ``True`` is now ``False``, and whatever
branch depended on it quietly stops running. Search for ``ByteString`` and
``Date`` wherever you use ``isinstance()`` or ``issubclass()`` — both are
affected, so searching for only one of them will miss cases.

The subclass relationship was never meaningful — a
:py:class:`filters.ByteString` emits :py:class:`bytes` where a
:py:class:`filters.Unicode` emits :py:class:`str`, so it could not stand in for
its parent. Once each filter declared an output type, a type checker could see
the violation.

If you were testing for the concrete filter, name it directly:

.. code-block:: python

   # Unchanged, and now means what it says.
   isinstance(some_filter, f.ByteString)

If you were testing for "any decoder" or "any date-like filter", there is no
public replacement — the shared base classes are private. Test against the pair:

.. code-block:: python

   isinstance(some_filter, (f.Unicode, f.ByteString))
   isinstance(some_filter, (f.Datetime, f.Date))

.. note::

   Only the class hierarchy changed. Both filters accept the same input and
   produce the same output as they did in Filters v3, so code that simply *uses*
   them needs no changes.

.. _upgrade-v4-run-state:

Filters keep nothing from a run
-------------------------------
In Filters v3, a filter instance remembered which filter last applied it, the
key it was applied under, and whether it had found an error. Filters that share
an instance could therefore swap errors; :ref:`upgrade-v4-bug-fixes` lists what
that caused. Sharing is common: after ``Text = f.Unicode | f.Strip``,
``Text | f.MaxLength(50)`` and ``Text | f.MaxLength(2000)`` hold the same
``Unicode`` and ``Strip`` instances.

In Filters v4, a filter instance holds its configuration and nothing else.
Everything that belongs to a run lives with the run, so any number of threads
can apply the same filter at the same time.

Most custom filters need no changes. ``_apply()``, ``self._filter()``,
``self._invalid_value()`` and ``self._has_errors`` work as before. These do
change:

* ``resolve_filter()`` no longer takes ``parent`` or ``key``, and passing
  either raises :py:class:`TypeError`. Delete the argument: ``self._filter()``
  supplies both each time it applies the filter. In ``__init__``, the
  exception stops the filter from being constructed. In ``_apply()``, Filters
  catches it like any other exception, so the filter rejects every value with
  the code ``exception``. If you passed ``key``, pass it to ``self._filter()``
  as ``sub_key`` instead, or the child's errors lose that part of their key.

  .. code-block:: python

     # Filters v3, in __init__
     self._child = self.resolve_filter(child, parent=self, key='name')

     # Filters v4, in __init__
     self._child = self.resolve_filter(child)

     # Filters v4, in _apply
     result = self._filter(value, self._child, sub_key='name')

* ``parent`` and ``key`` are read-only, and assigning either raises
  :py:class:`AttributeError`. Assigning the private ``_parent`` or ``_key``
  raises nothing and does nothing. To file a child filter's errors under a key,
  pass it when you apply the child: ``self._filter(value, child, sub_key='name')``.
* Apply a child filter with ``self._filter(value, child)``, not
  ``child.apply(value)``. In Filters v3, a child stored with
  ``resolve_filter(child, parent=self)`` reported under its parent's key and
  handler however it was applied. In Filters v4, ``child.apply()`` starts a run
  of its own, which knows nothing of the filter that started it. Nothing
  raises under a :py:class:`filters.FilterRunner`, and the value is still
  rejected, but ``_apply()`` stops at the child's first error and the error
  loses its whole key: ``{'m.name': [...]}`` becomes ``{'': [...]}``. A filter
  that calls its own ``self.apply()`` on the items of a nested value keeps its
  key and handler. Its ``self._has_errors`` now covers the whole call, where
  each ``self.apply()`` reset it, so it no longer says whether the last item
  failed. The same holds for an ``apply()`` override that calls
  ``super().apply()`` more than once: an error from an earlier call stays on
  the flag, so a chain stops after the filter.
* A subclass of :py:class:`filters.FilterMapper`,
  :py:class:`filters.FilterRepeater` or :py:class:`filters.FilterChain` that
  applies a stored child itself follows the same rule. In Filters v3 the
  constructor gave each child its key, so an ``_apply_item()`` override that
  called ``self._filter(value, filter_chain)`` still reported under the right
  key. Pass ``sub_key`` in the override, as the base method does, or every
  child reports under the mapper's own key.
* Call another filter's ``apply()``, never its ``_apply()``. A filter whose
  ``_apply()`` is called directly has no part in the run, so its
  ``self._has_errors`` checks never trip.
* ``parent``, ``key`` and ``handler`` describe the run in progress. Inside
  ``_apply()``, for a filter applied through ``self._filter()``, they hold what
  they held in Filters v3. Outside ``apply()``,
  ``parent`` is ``None``, ``key`` is an empty string, and ``handler`` is the
  handler set on that filter, or an :py:class:`filters.ExceptionHandler` if
  none is set. They no longer reflect the chain or mapper that holds the
  filter, so a filter applied on its own no longer reports to the handler of a
  chain that also holds it.
* ``self._has_errors`` is ``False`` outside ``apply()``, where Filters v3
  kept the result of the last call. Read it inside ``_apply()``. Code that
  reads ``some_filter._has_errors`` after ``some_filter.apply()`` now treats
  every value as valid: use a :py:class:`filters.FilterRunner` and its
  ``is_valid()`` instead. A filter that reads a child's flag after
  ``self._filter(value, child)`` gets ``False`` too. Read its own
  ``self._has_errors``, which ``_filter()`` sets when the child fails.
* A handler assigned to ``self.handler`` inside ``_apply()`` no longer takes a
  child's errors where the filter is the one a
  :py:class:`filters.FilterRunner` runs: the runner's handler replaces the
  filter's own for the whole run. To try a child without reporting its
  errors, use ``child.apply_with_handler(value, f.MemoryHandler())`` and read
  that handler's ``messages``.
* Don't store anything about the current value on ``self`` in ``_apply()``.
  Another run can be part-way through the same instance.
* A filter that calls ``self._filter()`` from a thread or a thread pool it
  starts must hand the run to that thread. A run belongs to the thread it
  started on, so the other thread can't see it: the child's error raises in
  that thread, and unless ``_apply()`` collects that exception, the run accepts
  an invalid value. Wrap the call with ``self._bind_to_run()`` in
  ``_apply()``, and hand over the wrapped call.

  .. code-block:: python

     # Filters v3, in _apply
     futures = [pool.submit(self._filter, item, child) for item in value]

     # Filters v4, in _apply
     bound = self._bind_to_run(self._filter)
     futures = [pool.submit(bound, item, child) for item in value]

  The wrapped call is part of the run until it returns, so it must do its
  work before then. A generator method such as ``self.iter`` returns before
  its body runs: wrap ``lambda: list(self.iter(value))`` instead.

  Wait for the threads before ``_apply()`` returns. A wrapped call that starts
  after ``_apply()`` has returned has no run to report to, so its error raises
  in the thread, and one still running then reports to a run that has already
  given its result.

What you set on a filter is still shared by every run that uses the filter. A
handler set with ``set_handler()`` receives the errors of all of them, so a
:py:class:`filters.MemoryHandler` set on a shared filter mixes their messages.
To collect one run's errors, use a :py:class:`filters.FilterRunner`, or
``apply_with_handler()``; see :ref:`upgrade-v4-while-youre-here`. A
``FilterRunner`` object itself holds one result, so give each thread its own.

.. _upgrade-v4-bug-fixes:

Bug Fixes That Change Results
-----------------------------
These bugs are present in Filters v3 too, so they don't break code that relied
on documented behaviour. But fixing them changes what some code observes, so
check your code if any of these apply:

* :py:class:`filters.Item` with a key that isn't a :py:class:`str`, such as an
  :py:class:`int` or a :py:class:`tuple`, missing from a mapping reported
  ``exception`` instead of ``missing``. A falsy key such as ``0`` reported
  ``missing`` but dropped out of the error's key. Every such key now reports
  ``missing`` under ``str(key)``: ``f.Item(42)`` on ``{'a': 1}`` gives
  ``{'42': ['missing']}`` where it gave ``{'': ['exception']}``.
* ``FilterRunner(None)`` failed with :py:class:`AttributeError` on first use.
  It now raises :py:class:`TypeError` as soon as it's constructed, even if the
  runner is never used. Use :py:class:`filters.NoOp` instead.
* A custom filter passing ``template_vars`` to ``_invalid_value()`` had that
  mapping mutated with the error context, and a read-only mapping made the
  filter report ``exception`` instead of its own error code. The mapping is
  now left untouched.
* With ``capture_exc_info=True``, ``exc_info`` on
  :py:class:`filters.MemoryHandler` and
  :py:class:`filters.FilterRunner` recorded ``sys.exc_info()``, which is
  ``(None, None, None)`` outside an ``except`` block. It now records the
  exception the filter reported. Where a custom filter catches one exception
  and reports another, it holds the reported one, whose traceback is ``None``
  unless it was raised.
* Two threads that ran filters sharing an instance could swap errors: one run
  accepted an invalid value, and the other rejected a valid one. Filters share
  an instance whenever one chain is extended twice with ``|``, nested in two
  filters, or run by two :py:class:`filters.FilterRunner` objects. Each run now
  gets its own errors, under its own keys. See :ref:`upgrade-v4-run-state`.
* A filter that a :py:class:`filters.FilterMapper` held filed its errors under
  the mapper's key wherever else it ran, even on one thread:
  after ``f.FilterMapper({'a': chain})``, ``f.FilterRunner(chain, '')`` gave
  ``{'a': [...]}``. It now gives ``{'': [...]}``.
* A :py:class:`filters.FilterRunner` left an
  :py:class:`filters.ExceptionHandler` set on its filter after the first run.
  Two runners that overlapped could leave the filter reporting to a finished
  run, so a later ``apply()`` returned ``None`` for an invalid value instead of
  raising. A runner now leaves its filter as it found it.

.. _upgrade-v4-type-parameters:

Type Parameters
---------------
Now for the good news 😺

Chains and :py:class:`filters.FilterRunner` infer real types instead of
:py:obj:`~typing.Any`:

.. code-block:: python

   import filters as f

   # Inferred as ``int``, not ``Any``.
   f.FilterRunner(f.Int).cleaned_data

   # Inferred as ``str``.
   f.FilterRunner(f.Unicode | f.Strip | f.NotEmpty).cleaned_data

The library ships a ``py.typed`` marker, so you get this without installing a
separate stubs package.

.. warning::

   The marker also makes mypy check your own calls into Filters for the first
   time. Filters v3 had no marker, so mypy treated everything you imported from
   it as :py:obj:`~typing.Any`. A project that type-checked cleanly against
   Filters v3 can report new errors after you upgrade, without any change to
   its code. A common one is a :py:class:`filters.FilterMapper` spec held
   in a variable. Unless every value in the spec is a bare filter class, mypy
   infers ``dict[str, object]`` for the variable, then reports ``arg-type``
   where you pass it:

   .. code-block:: python

      spec = {"id": f.Int, "name": f.Unicode | f.Strip}

      # error: Argument 1 to "FilterMapper" has incompatible type
      # "dict[str, object]"
      f.FilterMapper(spec)

   Annotate the variable as ``dict[str, f.FilterCompatible]`` to clear the
   error, or pass the spec inline. pyright infers a usable type either way.

   These errors change nothing at runtime, where the code behaves as it did
   under Filters v3.

   If a ``# type: ignore`` comment on your ``import filters`` line silenced the
   missing marker, mypy's ``warn_unused_ignores`` reports that comment as
   unused, so remove it.

.. tip::

   To give each key a type of its own, try
   `phx-filters-pydantic <https://phx-filters-pydantic.readthedocs.io/>`_. A
   :py:class:`filters.FilterMapper` yields :py:obj:`~typing.Any`, so a type
   checker learns nothing about the values in its output. With
   ``phx-filters-pydantic``, you declare each key as a field of a
   `pydantic <https://docs.pydantic.dev/>`_ model and attach its chain to the
   field, so the checker knows the type of every field, and reports a chain
   whose output doesn't match its field's type:

   .. code-block:: python

      import filters as f
      from filters_pydantic import FilterField
      from pydantic import BaseModel

      class Person(BaseModel):
          id: int = FilterField(f.Int)
          name: str = FilterField(f.Unicode | f.Strip)

      person = Person.model_validate({"id": "42", "name": " Phoenix "})

      # Inferred as ``int``.
      person.id

   A model is stricter than the mapper it replaces, so check these before you
   port a spec. A model rejects a missing key or a ``None`` value unless you
   declare the field as optional with a default, where a mapper passes
   ``None`` through. A model drops keys that it doesn't declare, where a mapper
   keeps them by default. And a model raises pydantic's ``ValidationError``,
   which carries each filter's message but not its error code.

   Its v1 is in beta alongside Filters v4, so ask for the pre-release
   explicitly by pinning it::

       pip install 'phx-filters-pydantic==1.0.0b1'

.. note::

   Not every filter can declare an output type. A validator that passes its
   input through — :py:class:`filters.NotEmpty`, :py:class:`filters.Required`,
   :py:class:`filters.Min` — leaves the chain's type alone, and
   :py:class:`filters.Optional` widens it to include its default's type. But a
   filter whose output shape is only known at runtime still yields
   :py:obj:`~typing.Any`, so a chain ending in one infers nothing:
   :py:class:`filters.JsonDecode`, :py:class:`filters.FilterMapper`,
   :py:class:`filters.FilterRepeater`, :py:class:`filters.FilterSwitch`,
   :py:class:`filters.Array`, :py:class:`filters.Item`,
   :py:class:`filters.Pick` and :py:class:`filters.Omit`.

   :py:class:`filters.Type`, :py:class:`filters.NamedTuple`,
   :py:class:`filters.Choice`, :py:class:`filters.Round` and
   :py:class:`filters.Call` take their output type from their constructor
   arguments, so they infer only when you instantiate them.

**Your own filters need no changes.** The type parameter defaults to
:py:obj:`~typing.Any`, so a bare subclass keeps working exactly as before:

.. code-block:: python

   # Still valid; behaves as it did in Filters v3.
   class Pkcs7Pad(f.BaseFilter):
       ...

To opt into inference, declare what your filter emits:

.. code-block:: python

   # A chain ending in ``Pkcs7Pad`` now infers ``bytes``.
   class Pkcs7Pad(f.BaseFilter[bytes]):
       ...

.. tip::

   Some filters shouldn't declare a concrete output type — a validator that
   passes its input through unchanged, for example. See :doc:`writing_filters`
   for the base class to pick in each case.

Macros work differently. A :py:func:`filters.filter_macro` decorates a
*function*, so there is no base class to parameterise — annotate its return
type instead:

.. code-block:: python

   # mypy infers ``Any`` from this macro.
   @f.filter_macro
   def String():
       return f.Unicode | f.Strip

   # mypy infers ``str``.
   @f.filter_macro
   def String() -> f.BaseFilter[str]:
       return f.Unicode | f.Strip

.. note::

   pyright reads the function body and infers ``str`` either way; mypy reads
   only the annotation. Adding it costs nothing and satisfies both.

.. important::

   Assigning a chain of **bare classes** to a variable defeats inference under
   mypy, which reads ``Unicode | Strip`` as a :pep:`604` type alias rather than
   a chain:

   .. code-block:: python

      # mypy infers ``types.UnionType``, so passing ``chain`` to a filter or
      # ``FilterRunner`` reports ``arg-type`` (``dict-item`` in a
      # ``FilterMapper``'s map), and the output is ``Any``.
      chain = f.Unicode | f.Strip | f.NotEmpty

   Passing a chain straight into a filter, as in the examples above, is
   unaffected. Where you do want to name it, either annotate the variable or
   instantiate any one of the filters:

   .. code-block:: python

      chain: f.FilterChain[str] = f.Unicode | f.Strip | f.NotEmpty

      # Or, equivalently:
      chain = f.Unicode() | f.Strip | f.NotEmpty

   pyright infers ``FilterChain[str]`` in every one of these forms, and runtime
   behaviour is identical throughout.

.. _upgrade-v4-while-youre-here:

While You're Here
-----------------
``apply_with_handler()`` applies a filter with an invalid value handler for
that one call. Unlike ``set_handler()``, it leaves the filter unchanged, so it
is the one to use on a filter that other threads apply too:

.. code-block:: python

   >>> handler = f.MemoryHandler()
   >>> (f.Unicode | f.NotEmpty).apply_with_handler("", handler)
   >>> [message.code for message in handler.messages[""]]
   ['empty']

:py:class:`filters.FilterMapper` now accepts sequence input. Where every key in
``filter_map`` is a non-``bool`` :py:class:`int`, a :py:class:`list` or
:py:class:`tuple` is filtered by position and returned as a :py:class:`list`:

.. code-block:: python

   >>> runner = f.FilterRunner(
   ...     f.Split(":") | f.FilterMapper({0: f.Unicode | f.Strip, 1: f.Int})
   ... )
   >>> runner.apply("  name  :42")
   >>> runner.cleaned_data
   ['name', 42]

This lets :py:class:`filters.Split` chain straight into per-position validation,
with no list-to-dict filter in between. Such a mapper still accepts
:py:class:`~collections.abc.Mapping` input as well, and one with any other key —
a :py:class:`str`, ``bool`` keys, or an empty ``filter_map`` — is unchanged.

.. note::

   A :py:class:`filters.FilterMapper` picks its output shape from the runtime
   value, so it can't declare an output type: ``cleaned_data`` is
   :py:obj:`~typing.Any` here, whichever checker you run. The per-key chains
   inside it are still checked.

Known Limitations
-----------------
* Two threads must not apply the same filter instance at the same time, or
  one run can accept an invalid value. Filters v3 has the same limitation: it
  is not new in v4, but it came to light during the v4 work, so it may be news
  to you. :ref:`getting_started:Using Filters From Several Threads` says when
  filters share an instance and what to do about it.
* Filters checks its own code with mypy and pyright in strict mode, except for
  three rules: mypy's ``return-value`` and ``no-any-return``, and pyright's
  ``reportReturnType``. All three report the way a filter rejects a value,
  which the next item covers.
* A filter rejects a value by returning ``None``, which your ``_apply``'s return
  annotation doesn't include: subclass ``BaseFilter[str]``, annotate ``_apply``
  as returning :py:class:`str`, and ``return None`` reports ``return-value``
  under mypy and ``reportReturnType`` under pyright. Widening ``_apply`` to
  ``Optional[str]`` swaps that for an ``override`` error, so suppress the two
  rules on those lines, or disable them as Filters does for its own code.
  Leaving ``_apply`` without annotations doesn't avoid it under pyright, which
  infers the return type and reports ``reportIncompatibleMethodOverride`` on
  the ``def`` line at its default rules. Suppress it there, with
  ``# pyright: ignore[reportIncompatibleMethodOverride]``. mypy doesn't check
  an unannotated ``_apply`` at its default rules. In strict mode both checkers
  ask for the annotations first: mypy reports ``no-untyped-def``, and pyright
  reports ``reportMissingParameterType``.
  ``return self._invalid_value(...)`` reports neither, because
  ``_invalid_value()`` returns :py:obj:`~typing.Any`. Under ``mypy --strict``
  it reports ``no-any-return`` instead; pyright has no matching rule. Suppress
  ``no-any-return`` on those lines, or disable it for the modules that hold
  your filters, as Filters does.
  ``mypy --strict`` reports ``no-any-return`` on ``return value`` after
  ``value = self._filter(value, ...)`` too, because ``value`` is still the
  :py:obj:`~typing.Any` parameter. To clear that one, assign the result of
  ``_filter()`` to a new name. That result is an :py:obj:`~typing.Optional`,
  so check ``if self._has_errors or result is None:`` after it to narrow the
  result.
  Filters will stop returning ``None`` to reject in
  `issue #121 <https://github.com/todofixthis/filters/issues/121>`_.
* There is no narrowing filter category yet, so :py:class:`filters.Required` and
  ``NotEmpty(allow_none=False)`` do not narrow ``T | None`` to ``T``. Tracked in
  `issue #122 <https://github.com/todofixthis/filters/issues/122>`_.
* The two checkers infer different types in three places, all covered above:
  an unannotated macro, a chain of bare classes assigned to a variable, and a
  :py:class:`filters.FilterMapper` spec assigned to a variable. pyright infers
  a usable type in each; mypy needs the annotation.

If you hit something this guide doesn't cover,
`post in the Filters issue tracker <https://github.com/todofixthis/filters/issues>`_
and I'll have a look 🙂
