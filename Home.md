Welcome to the hero-studio wiki!

## UI development

- [Electron ideas](electron-ideas)
- [Native UIs](native-uis)
- [UI Design ideas](ui-design-ideas)
- [Interesting blog about UI libs](https://blog.johnnovak.net//2016/05/29/cross-platform-gui-trainwreck-2016-edition/)

## Real-time multi-threading processing

Interesting videos about real-time audio processing with lock-free data structures and no allocations:
- [CppCon 2015: Timur Doumler “C++ in the Audio Industry”](https://www.youtube.com/watch?v=boPEO2auJj4)
- [C++ in the Audio Industry, Episode II: Floating Atomics, Timur Doumler, JUCE Summit 2015](https://www.youtube.com/watch?v=2vmXy7znEzs)
- [Rust Bay Area Meetup - November 13, 2018](https://www.youtube.com/watch?time_continue=3150&v=-F7whGjquHI)

Concurrent programming:
- https://github.com/crossbeam-rs/crossbeam

Lock-free data structures:
- [rignbuf](https://crates.io/crates/ringbuf) crate (no-std)
- [Lock-free Rust: Crossbeam in 2019](https://stjepang.github.io/2019/01/29/lock-free-rust-crossbeam-in-2019.html)
- [crossbeam spsc queue PR](https://github.com/crossbeam-rs/crossbeam/pull/338)
- [crossbeam ringbuffer design](https://paper.dropbox.com/doc/crossbeamqueuering_buffer--AdGCjfg_6Dj23xcbgRm0CVLtAg-ubfhM7exqCZgymd9ieSGg)
- [crossbeam-circbuf PR](https://github.com/crossbeam-rs/crossbeam/pull/277)

Immutable data structures:
- https://github.com/bodil/im-rs
- https://github.com/orium/rpds

Memory pools:
- https://github.com/BurntSushi/mempool
- https://github.com/carllerche/slab

Realtime threads
- [audio_thread_priority](https://github.com/padenot/audio_thread_priority)
- [JackMachThread](https://github.com/jackaudio/jack2/blob/master/macosx/JackMachThread.mm)
- [JackMMCSS](https://github.com/jackaudio/jack2/blob/master/windows/JackMMCSS.cpp)

Measuring time within the real-time thread:
- JUCE and Tracktion seem not to care about calling the OS in the real-time context:
  - [juce_linux_SystemStats](https://github.com/juce-framework/JUCE/blob/master/modules/juce_core/native/juce_linux_SystemStats.cpp#L189)
  - [juce_AudioProcessLoadMeasurer](https://github.com/juce-framework/JUCE/blob/master/modules/juce_audio_basics/buffers/juce_AudioProcessLoadMeasurer.h#L32)
  - [tracktion_CpuMeasurement](https://github.com/Tracktion/tracktion_engine/blob/master/modules/tracktion_engine/utilities/tracktion_CpuMeasurement.h#L14)
- There are two alternatives I can think of:
  - Counting CPU cycles
    - `rdtsc` in x86 (see crates [quanta](https://crates.io/crates/quanta) and [clocksource](https://crates.io/crates/clocksource))
    - `pmccntr` in ARM (see [this C code](https://github.com/google/benchmark/blob/v1.1.0/src/cycleclock.h#L116))
  - Measuring time in another real-time thread with a much lower latency from that of the audio callback one, where an atomic value get incremented periodically, so the audio callback can use it to measure time. For example, for CPU usage measurement, it could be 1/100th of the audio callback latency, so I would get 1% precision.

## Workflow model

- [State of the art](state-of-the-art)

## MIDI
### Backends

- [CoreMIDI](https://github.com/chris-zen/coremidi)
- [ALSA](https://alsa-project.org/alsa-doc/alsa-lib/seq.html)
- [PortMidi](https://github.com/musitdev/portmidi-rs)

### Useful information

- [Reason: Numeric Timing Data in the Sequencer](https://cecm.indiana.edu/361/rsn-timing.html)
- [Summary of MIDI Messages](https://www.midi.org/specifications-old/item/table-1-summary-of-midi-message)
- [WebMIDI scheduling](https://www.html5rocks.com/en/tutorials/audio/scheduling/)
- [Interview to Paul Davis (author of Ardour DAW)](https://www.admiralbumblebee.com/music/2018/02/20/Interview-with-Paul-Davis-of-Ardour-about-Ardour-6-and-more.html#question---when-going-through-the-code-i-noticed-something-called-super-clock-whats-that-it-sounds-super)

## Interval trees

- http://www.davismol.net/2016/02/07/data-structures-augmented-interval-tree-to-search-for-interval-overlapping/
- https://github.com/main--/rust-intervaltree/blob/master/src/lib.rs
- https://github.com/theban/interval-tree
