My name is Wolfgang Drescher. I am professor of music theory at the [Hochschule für Musik Freiburg](https://mh-freiburg.de/) in Germany. Before that I worked as a web developer at jkweb (now [novu](https://novu.ch/)). These days I combine both and build digital tools for searching, analysing and exploring musical scores.

More about me on [wolfgangdrescher.ch](https://wolfgangdrescher.ch/).

### Projects

- **[Chorale Project](https://choral.mh-freiburg.de)** (2026): a platform for studying the 370 four-part chorales by Johann Sebastian Bach. A pattern search finds melodic, harmonic and rhythmic figures across the whole corpus, for example by scale degrees, figured bass or modulations, and shows every match in the score. Lessons teach chorale harmonisation with examples from the corpus, and every observation comes with a search you can run directly.
- **[Lassus Tricinium Project](https://lassus.mh-freiburg.de)** (2022): a digital edition of the 50 three-part «Geistliche Psalmen» (1588) by Orlando di Lasso and his son Rudolph. Humdrum filters change the score with one click: modern clefs, interval structure, scale degrees or highlighted cadences. It also offers a search for clausulae and evaded cadences, statistics on melodic intervals and PDF export for teaching.
- **[Kartimento](https://kartimento.wolfgangdrescher.ch)** (2020): a digital version of Hans Aerts' flashcard set on figured bass and partimento. The front shows a bass note in its context, the back the matching figures. Cards can be filtered and flipped, practised as a flashcard deck or combined into your own bass lines.
- **[Singing upon the (Note-)book](https://contrapunto.ch)** (2020): a project of the Schola Cantorum Basiliensis on improvised counterpoint. Tutorials introduce the techniques step by step, with videos of singers recorded in a church to practise along. The player lets you record your own voices, layer them and share them via link. Website and player were built at jkweb.

### Open Source

- **[humlib](https://github.com/craigsapp/humlib)**: the Humdrum library in C++ by Craig Sapp. I wrote the filters `fb` (figured bass and interval structure) and `mint` (melodic intervals), extended `myank` and `deg`, and fixed parts of the MusicXML import.
- **[Verovio](https://github.com/rism-digital/verovio)**: music engraving for the browser by the RISM Digital Center. I reworked the JavaScript bindings into an ES module that can be imported as `verovio/esm`, and contributed to the Humdrum import.
- **[XCSoar](https://github.com/XCSoar/XCSoar)**: a free glide computer for sailplanes. I work on the user interface, mainly touchscreen and iOS usability: drag-and-drop InfoBoxes, fullscreen mode, haptic feedback, pinch-to-zoom and automatic dark mode.
- **[vue-verovio-canvas](https://github.com/WolfgangDrescher/vue-verovio-canvas)**: my Vue component for rendering scores with Verovio on a web page. It handles display, sizing and page turns, and can show just an excerpt such as single measures. All my projects render their scores with it.

### Stack

- **Languages and formats:** JavaScript, C++, PHP, `**kern`, Humdrum, MEI
- **Frameworks and tools:** Vue, Nuxt, Tailwind, humlib, Verovio
