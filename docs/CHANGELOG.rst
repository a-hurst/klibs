Changelog
=========
This is a log of the latest changes and improvements to KLibs.


0.7.9b1
-------

(Unreleased)


Runtime Changes:

* KLibs now ensures that the participant has been initialized in the database
  prior to the start of the first block, and likewise ensures that demographics
  collection is not performed more than once.
* Demographics collection has been changed so that queries in
  ``user_queries.json`` are skipped if they do not correspond to a column in the
  `participants` table of the database. Additionally, the query for the
  participant's unique identifer is now always collected first.
* Demographics collection now fails immediately with an informative message if
  a required column in the `participants` table does not have a corresponding
  query.
* Custom EVAL statements in ``user_queries.json`` files are no longer supported.
* EyeLink EDF files collected while in development mode are now saved in the
  subfolder ``EDF/devmode/`` to separate them from actual participant data.
* ``klibs export`` no longer exports data collected in development mode unless
  specifically requested. Development mode data can still be exported manually
  using ``klibs export -d``.
* Changes made to task stimuli or code during data collection are now tracked
  by the klibs runtime, with each unique revision of the task being hashed and
  saved for later reporting and comparison. Revisions of the task can be listed,
  compared, and extracted for further inspection using the new
  ``klibs revisions`` command line tool.
* ``klibs create`` now adds a ``pyproject.toml`` file to the project root for
  environment management utilities such as uv and Poetry. Any packages required
  by a project beyond klibs itself should be added to the 'dependencies' section
  of this file.
* If ``P.block_number`` and ``P.trial_number`` are set manually prior to the
  first block, the runtime will skip ahead to the specified block/trial of the
  task. Note that the random seed from the previous session will still need to
  be loaded and set manually in order for the same sequence of trials to be
  generated.
* Added a new parameter ``P.dm_click_to_blink``, which enables simulation of
  blinks for eye tracking tasks when in mouse simulation mode by clicking a
  mouse button. A blink start event is generated when the mouse is first
  clicked, and a blink end event is generated when the button is released.
  Must be enabled manually for new projects.
* EyeLink eye trackers are now identified properly by model name (e.g.
  "EyeLink 1000 Plus") in the collected klibs runtime info.
* :func:`~klibs.KLUserInterface.ui_request` no longer tries to initiate
  eye tracker calibration if Ctrl/Cmd + C is pressed. Mid-trial calibration
  is generally a bad idea, and should be implemented on a case-by-case basis
  with care to properly end the trial and log any desired trial data before
  starting calibration.
* The :meth:`~klibs.KLEyeTracking.EyeTracker.get_event_queue` method for the
  ``EyeTracker`` class now returns :obj:`~klibs.KLEyeTracking.EyeEvent`
  objects instead of tracker-specific event types.
* EyeLink EDF files are now saved with the full project name instead of always
  being truncated to 8 characters.
* Increased the sample rate of generated :obj:`~klibs.KLAudio.Tone` and 
  :obj:`~klibs.KLAudio.Noise` objects from 22050 Hz to 44100 Hz.
* The default EyeLink saccade velocity threshold and saccade acceleration
  threshold for new projects have been changed from 20 and 5000 to 30 and 9500
  (respectively) to match the recommended values for cognitive research in the
  EyeLink programmer's guide. This should make saccade detection for new
  projects less sensitive to microsaccades. Old projects will not be affected
  unless these values are manually updated in the project's `params.py` file.
* Added support for performing a drift correct by pressing the 'A' button on
  a connected game controller (provided the controller is supported by SDL2
  and has been initialized).


API Changes:

* Added a new module :mod:`~klibs.KLQueries` which provides a set of classes
  for prompting participants for input and collecting/validating responses.
* The :func:`~klibs.KLCommunication.query` function has been deprecated in
  favour of the :mod:`~klibs.KLQueries` module and should be not be used for
  new projects.
* Added a new attribute :attr:`~klibs.Experiment.participant_info` to the
  Experiment class that provides a dictionary for easy access to participant
  information collected during demographics (e.g. handedness).
* The :class:`TextManager` class and corresponding ``self.txtm`` environment
  attribute have been fully deprecated and should not be used in new code.
* All code relating to audio input (e.g. ``AudioManager``, ``AudioStream``) has
  been removed from klibs. This means that any tasks that access the
  ``self.audio`` attribute of the Experiment class or collect audio responses
  using the legacy ResponseCollector module will no longer work. Reworked
  audio input handling may be re-added at a later date.
* Removed the unused and unnecessary ``auto_draw`` parameter from all shapes
  in KLDraw. All shapes are now automatically pre-rendered internally when
  created.
* The ``fill`` attribute of KLDraw shapes now returns the fill colour (if any)
  of the shape instead of the internal aggdraw Brush. This attribute should be
  used instead of ``fill_colour`` for any new projects.
* Added a new class :class:`~klibs.KLGraphics.KLDraw.Stroke` for defining the
  outline properties of shapes.
* Removed the ``pts`` argument from :class:`~klibs.KLGraphics.KLDraw.Line`.
* Added a new property :attr:`~klibs.KLEyeTracking.EyeTracker.eyelink` to the
  EyeTracker class allowing code to access methods of the internal
  ``pylink.EyeLink`` object in a clear and documented way, while also allowing
  for properly-written code to still work seamlessly with mouse simulation or
  other trackers.
* Added new alias constants for identifying eye events: ``GAZE_SAMPLE``,
  ``BLINK_START``, ``BLINK_END``, ``SACCADE_START``, ``SACCADE_END``,
  ``FIXATION_START``, ``FIXATION_END``, and ``FIXATION_UPDATE``. These replace
  the earlier ``EL_`` prefixed eye event constants and should be used for all
  future projects.
* Removed the ``report`` and ``inspect`` arguments from all boundary testing
  methods in :class:`~klibs.KLEyeTracking.EyeTracker`, as they have never been
  used and complicated the API considerably.
* Removed the unused ``unit`` parameter from the ``now()`` method in the
  :class:`~klibs.KLEyeTracking.EyeTracker` class.
* Added a new API :mod:`klibs.KLEyeTracking.events`, defining a clean and
  tracker-agnostic way of parsing and extracting information from eye events
  from the :class:`~klibs.KLEyeTracking.EyeTracker` event queue.
* Added a new method :meth:`~klibs.KLEyeTracking.EyeTracker.get_sample` to
  retrieve the most recent :obj:`~klibs.KLEyeTracking.GazeSample` event from
  the tracker.
* Changed :meth:`~klibs.KLEyeTracking.EyeTracker.drift_correct` to remove the
  `draw_target` option (which never worked correctly) and replace it with
  a `bg_callback` parameter that takes a callback to draw background stimuli
  for drift correct screens. This is needed because if the tracker is
  recalibrated during drift correct, the stimuli need to be drawn to the screen
  again afterwards (requiring the callback).


Fixed Bugs:

* Fixed an issue where klibs would fail to run on Windows if the Python
  interpreter defaulted to CP-1252 encoding.
* Fixed a number of SyntaxWarnings with newer versions of Python.
* Fixed a bug where rendering an empty message would crash the runtime.
* Fixed single-word wrapping in :func:`~klibs.KLCommunication.message`.
* Fixed a bug causing multi-line text to have extra padding at the bottom of
  the rendered surface. Note that this may change the alignment of rendered
  multi-line text slightly in existing tasks.
* Multiline text no longer clips the bottoms of characters when lines of text
  are spaced too closely together.
* Fixed a minor anti-aliasing issue with ``KLDraw.Rectangle`` when drawn
  without a stroke.
* Fixed a bug where some shapes (Arrows, Triangles, Asterisks with odd numbers
  of spokes) could be clipped during rendering if rotated.
* Fixed a bug where the corners of Arrows and Triangles were clipped if rendered
  with a stroke.
* Fixed the duration of generated tones, which were previously half the reported
  duration (e.g. a 100 ms tone would only last 50 ms).
* klibs will no longer try (and fail) to transfer the EDF from an EyeLink eye
  tracker on exit if the task is quit before the EDF is created in the first
  place (e.g. during demographics collection).


0.7.8b2
-------

Released on 2026-03-15

Fixed Bugs:

* The independent_variables.py file for a project is now only loaded once (was
  previously loaded twice, causing issues when using randomization functions
  in the file).
* Fixed bug generating tones or noise with recent versions of numpy.


0.7.8b1
-------

Released on 2026-02-12


Runtime Changes:

* KLibs now requires Python 3.7 or newer to run, dropping support for 2.7.
* Trial recycling behaviour has been changed, such that recycled trials are
  now re-inserted at a random position in the list of remaining trials, avoiding
  re-insertion as the next trial (to avoid an immediate repeat) unless it is the
  only trial remaining. Previously recycling a trial would shuffle the order of
  *all* remaining trials, which could unexpectedly affect the even distribution
  of trial factors within blocks.
* Practice blocks are no longer added when `P.run_practice_blocks` is False.
* During runtime, `P.trials_per_block` is now updated at the start of each
  block to reflect the actual number of trials in the current block.
* Added new parameter `P.max_trials_per_block` for temporarily limiting the
  number of trials to run per block for testing and development purposes.
* :func:`~klibs.KLUserInterface.key_pressed` now defaults to ignoring repeated
  'key down' events when a key is being held.
* The Windows sub-version (e.g. 22H2) is now appended the OS version in the
  runtime info for Windows 10 and up.

API Changes:

* The :class:`~klibs.KLTrialFactory.TrialFactory` class has been removed from
  the public API and should no longer be used directly by new projects.
* Added a new class :class:`~klibs.KLTrialFactory.TrialSet` to allow for
  defining custom block types and block structures as well as setting labels
  for blocks (accessible during blocks through the `self.block_label` attribute
  in the experiment runtime).
* Removed the :class:`~klibs.KLTrialFactory.BlockIterator` class.
  The `self.blocks` attribute of the Experiment class is now a list of
  :class:`~klibs.KLTrialFactory.TrialSet` objects.
* Experiment factor names and levels are now accessible directly through the
  :attr:`~klibs.KLExperiment.exp_factors` attribute during the Experiment
  runtime (e.g. `self.exp_factors`).
* Added a new method :method:`~klibs.KLExperiment.write_trials_txt` for
  exporting the full sequence of generated trials and blocks to a human
  readable text file.
* Added a new flexible API for specifying custom block structures using the new
  :class:`~klibs.KLStructure.Block` class. If a variable named `structure`
  exists in a project's `_independent_variables.py` file and is defined as a
  list of :class:`~klibs.KLStructure.Block` objects, the KLibs runtime will
  use the specified structure to define the block/trial sequence for the
  experiment.
* Added a new exception type :class:`~klibs.KLExceptions.TerminateBlock` that
  can be raised to end a block early, allowing for blocks with flexible lengths
  based on participant performance (e.g. practice blocks that continue until a
  minimum performance threshold is met).
* Added a new option `held` to :func:`~klibs.KLUserInterface.key_pressed` to
  toggle whether 'key still down' events generated by holding a key should be
  checked in addition to initial keypress events.


Fixed Bugs:

* KLibs no longer crashes on launch with Python 3.12.
* KLibs no longer briefly shows a blank screen when a trial is recycled.
* When eye tracking, KLibs now starts the trial clock (`self.evm`) *after*
  setting up the eye tracker to record. Previously tracker setup was run after
  the clock was started, meaning that if the tracker took unexpectedly long to
  initialize the trial could (on rare occasions) start with anywhere between 50
  and 1000 ms already elapsed on the clock, making stimuli appear sooner than
  expected.
* Fixed crash when performing a drift correct without a custom target stimulus.
* Fixed :func:`~klibs.KLUserInterface.any_key` so that it doesn't return
  immediately if a key was already being held prior to being called.


0.7.7b1
-------

Released on 2023-09-28


New Features:

* Added a new module, :mod:`~klibs.KLResponseListeners`, to replace the
  ``ResponseCollector`` API for a much simpler and more Pythonic way of
  collecting common response types. The ``KLResponseCollector`` module is now
  deprecated and should not be used for future projects.
* Added :obj:`~klibs.KLText.TextStyle` to the public API, allowing easy
  on-the-fly definitions of new custom text styles as objects.
* Added a new function :func:`~klibs.KLText.add_text_style` for defining new
  font rendering styles without needing to deal with ``self.txtm`` or
  ``KLEnvironment``.
* Automatic loading of custom fonts: all valid ``.ttf`` and ``.otf`` font files
  in a project's ``ExpAssets/Resources/font`` folder are now automatically
  loaded and ready-to-use on experiment launch, removing the need to manually
  add fonts with ``txtm.add_font``. For example, if ``ComicSans.ttf`` is present
  in the experiment's font folder, you can now create a custom font style with
  ``font = "ComicSans"`` without manually loading the font.
* Added a new dict-based API, :obj:`~klibs.KLStructure.FactorSet`, for defining
  the per-trial categorical factors and their levels for the experiment.
* Added a ``released`` argument to :func:`~klibs.KLUserInterface.key_pressed`
  to optionally check for 'key released' events instead of 'key pressed' events.
* Added a new method :meth:`~klibs.KLEventInterface.EventManager.add_event` for
  a friendlier, more readable way of adding events to the trial sequencer.
* Added a convenience function :func:`~klibs.KLTime.time_msec` for getting
  timestamps in milliseconds.
* The :meth:`~klibs.KLDatabase.Database.insert` method for the
  :class:`~klibs.KLDatabase.Database` class now supports inserting multiple rows
  at once via a list of dicts (one for each row). When inserting many rows of
  data, this can offer substatial speedup over calling ``insert`` on each row
  individually.


Runtime Changes:

* The way that trials are internally generated and randomized has been changed,
  breaking random seed compatibility with older releases.
* Previously, it was possible (albeit unlikely) for a block with more than
  enough trials for a complete factor set (e.g. trial count of 24 for a factor
  set of 16) to be missing one or more possible factor combinations. This has
  now been fixed, as each block of trials is now generated individually (instead
  of being generated all at once and then split into blocks).
* The TryLink mouse-simulated eye tracker now supports performing drift correct
  by pressing the space bar in addition to clicking.
* The EyeLink camera setup image is now always scaled to a height of 480 pixels
  for a larger view and easier setup.
* Changed :func:`~klibs.KLUserInterface.any_key` to flush existing input before
  starting and require that the mouse be both clicked `and` released before
  returning to avoid registering spurious input.
* KLibs will now raise an error on launch if any required tables or columns are
  missing from the database.


API Changes:

* :func:`~klibs.KLCommunication.message` now returns the rendered text surface
  regardless of whether ``blit_txt`` is True.
* Removed legacy arguments ``flip_screen`` and ``clear_screen`` from the
  :func:`~klibs.KLCommunication.message` function.
* The default value of the ``blit_txt`` argument for
  :func:`~klibs.KLCommunication.message` has been changed from True to False,
  and has been deprecated. From now own, any message provided with a blit
  location will be blit there regardless of whether ``blit_txt`` is True.
* The :meth:`~klibs.KLEyeTracking.KLEyeTracker.drift_correct` method now
  returns the magnitude of measured drift error (in degrees).
* Added a new parameter ``P.default_line_space`` for setting a custom
  default line spacing for text rendering (defaults to ``2.0``).
* The ``register_ticket`` and ``register_tickets`` methods of
  :class:`~klibs.KLEventInterface.EventManager` are now deprecated in favour of
  ``add_event``.
* Deprecated the ``pump_events`` options for ``before`` and ``after`` in
  :class:`~klibs.KLEventInferface.EventManger`.
* Renamed :class:`~klibs.KLEventInferface.EventManger`'s ``start_clock`` and
  ``stop_clock`` methods to ``start`` and ``reset``, respectively.
* Deprecated the ``trial_time`` and ``trial_time_ms`` attributes for
  :class:`~klibs.KLEventInferface.EventManger`. Measuring durations within a
  trial should be done with :mod:`~klibs.KLTime` functions/classes instead.
* Removed the :class:`~klibs.KLEventInferface.EventManger` instance from
  KLEnvironment and :class:`~klibs.KLEnvironment.EnvAgent`. The global
  ``EventManager`` instance for the Experiment object (``self.evm``) is now a
  regular attribute.
* Removed the Slack messaging system and its functions, which should be in its
  own self-contained .py file instead of KLibs itself.
* Changed :func:`~klibs.KLEventQueue.pump()` to always return the contents of
  the input event queue, deprecating the ``return_events`` argument.
* The ``KLDatabase.EntryTemplate`` class has been deprecated in favour of
  the :meth:`~klibs.KLDatabase.insert` method, which now handles null columns
  correctly.


Fixed Bugs:

* Fixed ``klibs export`` with older databases (regression in 0.7.6a1).
* Updated EyeLink camera setup code to work correctly with latest Pylink.
* Fixed detection of Windows 11 in KLRuntimeInfo.
* Fixed a bug that prevented repeated identical lines of text from being
  rendered within the same message.


0.7.6b1
-------

Released on 2022-12-01.


New Features:

* Greatly improved runtime info detection for Linux, adding proper distro
  and release number detection. Overall OS name and version detection cleaned
  up and improved across platforms.
* :class:`~klibs.KLGraphics.NumpySurface` objects now support blitting with
  alpha blending, which is enabled by default. To use the old (and slightly
  faster) method of overwriting existing alpha during blit, you can set the new
  `blend` argument to `False`.
* :class:`~klibs.KLGraphics.NumpySurface` objects now support clipping during
  blit, which is enabled by default. This allows for blitting images that
  exceed the bounds of the surface, which would previously result in an error.
* Blank :class:`~klibs.KLGraphics.NumpySurface` objects can now be created by
  specifying a given height, width, and fill color.
* Greatly expanded the :meth:`~klibs.KLGraphics.NumpySurface.mask` method for
  NumpySurface objects, allowing mask inversion, the use of greyscale masks,
  specifying a registration for the mask location, and more.
* The :meth:`~klibs.KLGraphics.NumpySurface.blit` and
  :meth:`~klibs.KLGraphics.NumpySurface.mask` methods of the NumpySurface class
  now support the same wide array of source formats as the NumpySurface class
  itself.
* Added a new :meth:`klibs.KLGraphics.NumpySurface.copy` method that allows
  creating a copy of a NumpySurface that won't be modified by future changes to
  the original.
* Added a new :meth:`klibs.KLGraphics.NumpySurface.trim` method that allows
  automatic trimming of any transparent pixels surrounding the surface content.
* Added new :meth:`~klibs.KLGraphics.NumpySurface.flip_left`,
  :meth:`~klibs.KLGraphics.NumpySurface.flip_right`,
  :meth:`~klibs.KLGraphics.NumpySurface.flip_x`, and
  :meth:`~klibs.KLGraphics.NumpySurface.flip_y` method to the NumpySurface class
  for fast 90-degree rotation and mirroring along the axes, respectively.
* Added new :attr:`~klibs.KLGraphics.NumpySurface.dimensions` and
  :attr:`~klibs.KLGraphics.NumpySurface.surface_c` attributes to the
  NumpySurface class for retrieving the current dimensions and midpoint of a
  surface, respectively.
* Significantly improved the speed of the ``klibs`` command line interface.
* Added proper print methods for all built-in :obj:`~klibs.KLBoundary.Boundary`
  types.
* Added a new argument ``ignore`` to the
  :meth:`~klibs.KLBoundary.BoundarySet.which_boundary` method of the
  ``BoundarySet`` class, allowing easy exclusion of specific boundaries
  from the search and replacing the functionality of the now-removed
  ``disable_boundaries`` and ``enable_boundaries`` methods.
* Added a new ``boundaries`` argument to the
  :obj:`~klibs.KLBoundary.BoundarySet` class to allow initializing a boundary
  set with a given set of boundaries.
* Added a new :attr:`~klibs.KLBoundary.BoundarySet.labels` attribute to
  the ``BoundarySet`` class to easily retrieve the names of all
  boundaries currently within the set.
* Added support for using Python's ``in`` operator with
  :obj:`~klibs.KLBoundary.Boundary` objects (e.g. ``if point in circle``
  instead of ``if circle.within(point)``).
* :obj:`~klibs.KLBoundary.Boundary` objects can now be relocated by setting
  their ``center`` attribute to a set of pixel coordinates.
* :obj:`~klibs.KLBoundary.RectangleBoundary` objects now have ``height`` and
  ``width`` attributes.
* Replaced an unnecessary runtime warning about PyAudio on launch (regardless of
  whether the project required audio input) with a ``RuntimeError`` if trying to
  collect an :class:`~klibs.KLResponseCollectors.AudioResponse` without PyAudio.
* Raise an error instead of entering the missing database prompt when trying to
  export data or rebuild the database for a project without a database file.
* ``klibs update`` now installs the latest GitHub release of KLibs instead of
  the latest commit from the default branch.
* ``EDF`` folder is no longer created by default for new projects. It is now
  created only if needed when saving data from an eye tracking experiment.
* Added a new function :func:`~klibs.KLUserInferface.mouse_clicked` to easily
  check a given input event queue for clicks and releases of mouse buttons,
  similar to :func:`~klibs.KLUserInferface.key_pressed` for the keyboard. 
* Added a new function :func:`~klibs.KLUserInferface.get_clicks` to easily
  fetch the (x, y) coordinates of any mouse clicks in a given input event queue.
* Added :meth:`~klibs.KLDatabase.Database.select` and
  :meth:`~klibs.KLDatabase.Database.delete` methods to the 
  :class:`~klibs.KLDatabase.Database` class.
* Added optional Retina support for macOS, which is now enabled by default for
  new projects. It can be enabled or disabled using the ``allow_hidpi`` flag in
  an experiment's ``params.py`` file.
* Enabled HiDPI support on Windows 10, allowing experiments to run at the true
  desktop resolution (e.g. 1920x1080) instead of the scaled desktop resolution
  (e.g. 1600x900).
* Added export logging to prevent re-exporting identical data files when
  repeatedly calling ``klibs export`` for a project. With this change,
  duplicate data files (e.g. ``p1.2022-11-19_1.txt`` and
  ``p1.2022-11-19_2.txt``) will only occur if the database is rebuilt,
  and new data is collected and exported that results in an identical file name
  to an existing data file from before the rebuild. These changes do not affect
  single-file (``klibs export -c``) exporting.


API Changes:

* The initalization arguments for the :class:`~klibs.KLGraphics.NumpySurface`
  class have been heavily revised, removing all arguments related to foreground
  and background layers and adding a new argument specifying a default surface
  fill.
* Removed the `rendered`, `foreground`, and `background` attributes from
  the :class:`~klibs.KLGraphics.NumpySurface` class, as NumpySurface objects
  no longer require rendering or have any concept of layers. To access the
  contents of a surface's underlying Numpy array, use the new `content`
  attribute instead.
* All :class:`~klibs.KLGraphics.NumpySurface` arguments related to layers have
  been removed.
* The :meth:`~klibs.KLGraphics.NumpySurface.scale` method for NumpySurface
  objects now accepts height and width as separate arguments instead of a tuple,
  allowing users to specify a single dimension and scale preserving the aspect
  ratio of the surface.
* The :attr:`~klibs.KLGraphics.NumpySurface.average_color` of a NumpySurface is
  now an attribute instead of a method.
* The ``rgb`` and ``const_lum`` colorspaces have been renamed to
  ``COLORSPACE_RGB`` and ``COLORSPACE_CONST``, respectively. They can still be
  accessed by their original names for backwards compatibility.
* The :mod:`~klibs.KLGraphics` module now exports the names of its submodules'
  most common functions and classes. This means you typically no longer need to
  specify a submodule when importing from :mod:`~klibs.KLGraphics` (e.g.
  ``from klibs.KLGraphics import NumpySurface`` instead of
  ``from klibs.KLGraphics.KLNumpySurface import NumpySurface``).
* Removed the broken and problematic ``rotate`` method from the
  :class:`~klibs.KLGraphics.NumpySurface` class. For rotating images at anything
  other than 90-degree angles, please use the ``Image`` class from the Pillow
  library instead.
* :class:`~klibs.KLJSON_Object.KLJSON_Object` has been deprecated in favour of a
  new JSON import function, :func:`~klibs.KLJSON_Object.import_json`.
* Standardized built-in :obj:`~klibs.KLBoundary.Boundary` types to always use
  tuples for storing/returning (x, y) pixel coordinates.
* Removed the legacy ``shape`` attribute from :obj:`~klibs.KLBoundary.Boundary`
  (use ``isinstance`` to check boundary types instead).
* Renamed ``BoundaryInspector`` to :obj:`~klibs.KLBoundary.BoundarySet` to
  better represent its purpose.
* :obj:`~klibs.KLBoundary.BoundarySet` methods now raise ``KeyError``
  exceptions instead of ``BoundaryError`` exceptions when given a boundary label
  that does not exist within the set.
* Removed the ``enable_boundaries`` and ``disable_boundaries`` methods as well
  as the ``active_boundaries`` attribute from the 
  :obj:`~klibs.KLBoundary.BoundarySet` class.
* Removed the convoluted ``bounds`` getter/setter attribute from all
  :obj:`~klibs.KLBoundary.Boundary` subclasses.
* :obj:`~klibs.KLBoundary.RectangleBoundary` objects no longer raise an error
  if ``p2`` is above or to the left of ``p1`` and instead swaps the x and y
  values such that ``p1`` is always the top-leftmost coordinate.
* Moved the :func:`~klibs.KLEventQueue.pump` and
  :func:`~klibs.KLEventQueue.flush` to a new module :mod:`klibs.KLEventQueue`.
  For legacy code, these functions can still be imported from
  :mod:`klibs.KLUtilities`.
* Renamed the :func:`show_mouse_cursor` and :func:`hide_mouse_cursor` functions
  to :func:`~klibs.KLUserInterface.show_cursor` and
  :func:`~klibs.KLUserInterface.hide_cursor`, respectively, and moved them to
  the :mod:`klibs.KLUserInterface` module. For legacy code, both functions can
  still be imported by their old names from :mod:`klibs.KLUtilities`.
* Moved the :func:`~klibs.KLUserInterface.mouse_pos` and
  :func:`~klibs.KLUserInterface.smart_sleep` functions to the 
  :mod:`klibs.KLUserInterface` module. For legacy code, these functions can
  still be imported from :mod:`klibs.KLUtilities`.
* Removed deprecated legacy functions :func:`arg_error_str`,
  :func:`bool_to_int`, :func:`camel_to_snake`, :func:`indices_of`,
  :func:`list_dimensions`, :func:`mouse_angle`, :func:`sdl_key_code_to_str`,
  :func:`snake_to_camel`, :func:`snake_to_title`, :func:`str_pad`, :func:`log`,
  and :func:`type_str` from the :mod:`klibs.KLUtilities` module.
* ``P.trial_id`` now starts at 1 and increments for every trial, regardless of
  whether it's recycled (useful for keeping in sync with EDF 'blocks').


Fixed Bugs:

* Fixed a bug in :class:`~klibs.KLJSON_Object.JSON_Object` where importing a
  JSON file with a key less than 3 characters would raise an exception.
* Fixed a bug that prevented :func:`~klibs.KLUserInterface.key_pressed` from
  reliably catching quit events.
* Fixed runtime info detection on macOS Big Sur and later.
* Rewrote the broken NumpySurface `scale` method to be usable.
* Improved reliability of checks in :class:`~klibs.KLJSON_Object.KLJSON_Object`
  that verify all JSON keys are valid Python attribute names.
* Fixed a bug preventing projects with underscores in their name from opening.
* Removed dependency on the deprecated ``imp`` module for Python 3, removing
  a runtime warning.
* Fixed :meth:`~klibs.KLBoundary.BoundarySet.clear_boundaries` to always
  keep preserved boundaries in the same order as they were added.
* Fixed suppression of colorized console output on terminals that don't support
  it.
* Fixed display stretching and mouse warping on MacBooks with a notch.
