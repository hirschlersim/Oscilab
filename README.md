# Oscilab

Oscilab is a desktop oscilloscope and data-acquisition app for live signals.
It plots, triggers on and records data from different sources, so a new
sensor needs only a small data-source class instead of its own plotting
program. Xbox controller and phone sensor inputs are tested on real hardware;
UDP and serial inputs are included but not yet tested with a real device. It
is written in Python with PyQt6, pyqtgraph, NumPy, SciPy and HDF5.

**Goal:** Explore real-time signal visualization and signal-chain architecture in Python.

**Result:** Version 1.0.0 works, and I tested it with an Xbox controller over Bluetooth and a phone's sensors.

**Next step:** Test the UDP and serial inputs with a real microcontroller.

![Oscilab window with two noisy sine waves scrolling above a spectrogram; the trigger is then switched on and holds the waves still](docs/demo.gif)

*Recorded from the app with synthetic signals.*

[![CI status](https://github.com/hirschlersim/Oscilab/actions/workflows/ci.yml/badge.svg)](https://github.com/hirschlersim/Oscilab/actions/workflows/ci.yml)
[![Test coverage](https://img.shields.io/endpoint?url=https%3A%2F%2Fhirschlersim.github.io%2FOscilab%2Fcoverage.json)](https://github.com/hirschlersim/Oscilab/actions/workflows/ci.yml)
[![Python 3.12 or newer](https://img.shields.io/badge/python-3.12%2B-blue)](https://www.python.org/)
[![MIT license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

## My contribution

This is a personal project and I am its only developer. It uses open-source
libraries, but no supplied project code or template.

### How this was built

I wrote the first version myself, with some AI-generated snippets. Once the
structure was clear, I continued with an AI coding assistant, Claude
(Anthropic). Since then the work has been split like this:

- **Me**: the software design, and the direction the project developed in;
  reviewing the code, with a final proofread of what went in; testing it,
  and the final validation on real hardware (Xbox controller and phone).
- **Claude**: writing the code, to that design.

The commits Claude worked on say so, with a `Co-Authored-By: Claude` line.
The snippets in the first version are not marked.

## Result

Oscilab can:

- **Show signals** as time plots, spectrograms, logic lanes, XY plots and
  histograms, with two-cursor measurements and live min, max, mean,
  peak-to-peak and RMS values.
- **Trigger** on an edge, an edge with hysteresis, or a window, with
  holdoff, delay, AC/DC coupling, single shot and automatic setup.
- **Process signals** with a low-pass filter, gain and offset, units, and
  `+ - * /` between two signals.
- **Record** every sample to HDF5 and replay the files. What is in the
  buffers can also be exported as CSV, MAT or HDF5, and plots as PNG, SVG
  or PDF.
- **Save a setup** as a JSON session and reopen it without writing Python.

At 30 FPS in a 1600x900 window on a 2017 laptop CPU (i5-8350U), Oscilab keeps
up with one channel at 30 kHz, two at 10 kHz each, four at 300 Hz each or
eight at 100 Hz each ([benchmark figure](docs/img/benchmark.png)). "Keeps up"
means using at most 75 % of the time available per frame, with no more than
0.25 s of data waiting.

539 automated tests pass (January 2027), with hardware simulated. CI runs
them on Windows, fails below 90 % coverage, type-checks the code with mypy,
and opens a window from the built package.

## How it works

```text
Producer (one thread per data source)
   │  chunks of samples, through a queued Qt signal
   ▼
SignalModel (scaling, filter, ring buffer) ──► Recorder (HDF5, own thread)
   │  one snapshot per frame
   ▼
Workspace.refresh ──► math signals ──► trigger ──► plots
```

**Data sources never touch the buffers directly.** Each source runs in its
own `QThread`, so a blocking read cannot freeze the window. It sends its
samples through a queued Qt signal, and they are stored between two redraws.
If a source fails, only that source stops, and it can be restarted from the
window.

**Each signal has a fixed-size ring buffer.** The NumPy array is allocated
once and the newest samples overwrite the oldest, so memory use stays
constant. Plots, metrics and math signals share one snapshot of it instead
of each making a copy.

**Trigger times are interpolated.** A signal rarely crosses the trigger
level exactly on a sample. Using the nearest sample would make the waveform
jitter by up to one sample period, so the crossing time is calculated from
the samples before and after it:

$$t = t_0 + \frac{L - y_0}{y_1 - y_0}\,(t_1 - t_0)$$

Here $L$ is the trigger level, and $(t_0, y_0)$ and $(t_1, y_1)$ are the two
samples. The trigger logic does not depend on Qt, so it is tested without a
window.

**The spectrogram computes only new columns.** Most of the signal is
unchanged from one frame to the next. Finished columns are cached, and only
the new samples are transformed, with enough older ones for the windows to
overlap. The newest columns still contain padding, so they are shown as a
preview and recalculated until enough data has arrived.

**Plot types share one interface.** The workspace handles every plot through
the `View` interface. A new plot type that implements it gets refresh,
themes, time modes and image export without changes to those features.

**Drawing was optimized from measurements.** During development, one channel
at 100 Hz first took 47 ms per frame; after the fixes it took 12 ms. There
were two main causes:

- The translucent grid alone took 25 ms per frame and plot. It is now drawn
  in solid colors that look the same, behind the data.
- Every frame was painted twice, because the plots adjusted their axes while
  painting. They now do this before painting.

The [design notes](docs/how-it-works.md) explain these decisions in more
detail.

## Limitations

- **Hardware:** the UDP and serial inputs have been tested only with
  simulated data. The serial source is a template for lines of numbers; other
  formats need their own reader.
- **Platform:** developed and tested on Windows. Linux and macOS are
  untested, and the Xbox source works only on Windows.
- **Speed:** storing samples, trigger detection and drawing all share the GUI
  thread, which limits the number of channels and the sample rate. In the
  benchmark, 16 channels were too slow even at 100 Hz.
- **Analysis:** there is no single-spectrum (FFT) plot, the filter is
  low-pass only, and a math signal combines exactly two signals.
- **Sessions:** opening a session file imports the Python modules it names.
  Open only files you trust.

## Getting started

You need [Git](https://git-scm.com/), [uv](https://docs.astral.sh/uv/) and
Python 3.12 or newer.

```bash
git clone https://github.com/hirschlersim/Oscilab
cd Oscilab
uv sync
uv run oscilab-demo
```

The demo needs no hardware. Start the other programs the same way, with
`uv run` and the name:

| Command | Opens |
| --- | --- |
| `oscilab` | An empty window, or a saved session |
| `oscilab-demo` | Synthetic signals |
| `oscilab-xbox` | An [Xbox controller](docs/guide.md#an-xbox-controller) |
| `oscilab-sensor-logger` | A [phone's sensors](docs/guide.md#your-phones-sensors-sensor-logger) |
| `oscilab-udp --demo` | [UDP samples](docs/guide.md#samples-over-udp) it sends itself |
| `oscilab-bench` | A benchmark of the speed limit on your computer |

All except `oscilab-demo` list their options with `--help`.

### Use it from Python

```python
from oscilab import Oscilab, SyntheticProducer

scope = Oscilab()
scope.attach_producer(SyntheticProducer(fs=1_000, freq=(1.0, 10.0)), ["slow", "fast"], units="V")

scope.add_timeseries_plot("Signals")
scope.link(plot="Signals", label="slow")
scope.link(plot="Signals", label="fast")
scope.add_spectrogram_plot(label="fast")

scope.run()  # Shows the window and waits until it is closed
```

To connect your own device, see
[Writing a producer](docs/writing-a-producer.md). The serial source also
needs `pyserial`, which is not installed by default.

Oscilab is not on PyPI. Add it to a uv project from GitHub, or as a
submodule if you want to change it:

```bash
uv add git+https://github.com/hirschlersim/Oscilab

# Or, as an editable submodule:
git submodule add https://github.com/hirschlersim/Oscilab oscilab
uv add --editable ./oscilab
```

The [user guide](docs/guide.md) explains each feature, and the
[API reference](https://hirschlersim.github.io/Oscilab/) lists the public
classes and functions.

### Run the checks

```bash
uv run pytest
uv run coverage run -m pytest
uv run coverage report
uv run ruff check
uv run ruff format --check
uv run mypy
```

The tests need no display. To browse the API reference locally, run
`uv run --group docs scripts/docs.py`.

## Project structure

```text
src/oscilab/
  oscilab.py       Main window and public API
  workspace.py     Signals, plots and sources, and their wiring
  producers.py     Base classes for data sources
  signal_model.py  Scaling, filter and metrics per signal
  ring_buffer.py   Sample storage
  trigger.py       Trigger logic, without Qt
  view.py          Interface for all plot types
  *_plot.py        The plot types
  recorder.py      Recording to HDF5
  ui/              Menus, toolbar and panels
  examples/        Xbox, phone and UDP programs
  benchmarks/      Speed benchmark
tests/             Automated tests
docs/              User guide, producer guide, design notes
scripts/           API reference and demo GIF
```

## License and credits

Oscilab is released under the MIT license; see [LICENSE](LICENSE). It is
built on [PyQt6](https://www.riverbankcomputing.com/software/pyqt/),
[pyqtgraph](https://www.pyqtgraph.org/), [NumPy](https://numpy.org/),
[SciPy](https://scipy.org/), [h5py](https://www.h5py.org/),
[Pydantic](https://docs.pydantic.dev/) and
[Loguru](https://github.com/Delgan/loguru), which have their own licenses.
Phone data comes from the
[Sensor Logger](https://www.tszheichoi.com/sensorlogger) app.
