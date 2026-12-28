# Glyphic Cybermancy System — Celestial Events

A tool of the Glyphic Cybermancy System: the sky, computed.

Current planetary positions and upcoming noteworthy celestial events — solstices, equinoxes, eclipses, retrograde stations, and exact conjunctions — calculated in your browser from a real ephemeris (Astronomy Engine, vendored into the page). No fetched listings; every position and event moment is computed.

- Tropical or sidereal (Lahiri) zodiac
- Your timezone, detected or chosen — readings decompose the date where you stand
- Date lookup, 1800–2200
- Each moment read two ways: the astrology (signs, degrees, dignities, aspects, Moon phase, retrogrades) and the date itself, decomposed by component with its full reduction path and glyph resonance from the glyph map
- The date's root is sounded at the Moon's register — fifteen registers through each half-lunation — so the whole glyph map is reachable; every tight aspect, major and minor harmonic alike, sounds its own glyph in the same register, forming an alignment chord

## How the glyphs are derived

A reading decomposes the date by component — year, month, and day each reduced, intermediates kept — and the final digit of the reduction path is the date's root, 1–9.

The root alone only reaches the first glyphs of the map, so the Moon sets the register. Its elongation from the Sun, counted in 12° steps through each half-lunation, gives a register from 1 to 15 — the same at mirror phases, waxing and waning. The date's harmonic glyph is:

    glyph = root + 9 × (register − 1)

The harmonic always keeps the date's root, sounded higher, so the whole glyph map is reachable. Root 9 at the top register lands on 135, beyond the map as it stands, and is shown as such rather than folded back.

Planetary alignments sound in the same register row, as a chord. An aspect is a harmonic of the circle, and the harmonic gives the root — conjunct 1, opposite 2, trine 3, square 4, quintile 5, sextile 6, septile 7, octile 8, novile 9 — so each tight aspect's glyph is harmonic + 9 × (register − 1), voiced at the Moon's register beside the date glyph. Major aspects are read within a 3° orb; the minor harmonics within 1°, multiples included — quintile (72°) and biquintile (144°), septile (51.4°), biseptile (102.9°) and triseptile (154.3°), octile (45°) and sesquiquadrate (135°), novile (40°), binovile (80°) and quadrinovile (160°). A multiple is the same harmonic sounded at a multiple of its base angle, so it sounds the same glyph as its base aspect in the same register; a ninth-harmonic aspect at the top register likewise lands on 135, beyond the map as it stands.

The interpretation cross-references the tightest alignments archetypally: each planet's themes, in the themes of the sign it stands in (in whichever zodiac is chosen), through the dynamic of its aspect harmonic, sounded as that aspect's glyph. Every sentence traces to a placement, aspect, dignity, phase, or number on the page.

## Accuracy

Positions are computed, not looked up — and the computation has been checked against an independent source. On 2026-12-21 the tool's ecliptic longitudes for all ten bodies (Sun through Pluto) were cross-validated against JPL Horizons, NASA's ephemeris service, at three moments spanning past, near future, and far future: 1969-07-20, 2027-03-14, and 2083-11-02. All 30 positions agreed within 0.81 arcminutes; median agreement was 0.03–0.09 arcminutes. The tool displays degrees and arcminutes, so the largest disagreement found is under one displayed arcminute, 57 years out.

Event moments — stations, conjunctions, ingresses — are derived from the same positions and inherit that precision. Eclipse times are the global greatest-eclipse moment; visibility from a specific place is a separate computation. Sidereal placements use the Lahiri ayanamsa, a convention stated wherever signs appear.

Live: https://alistair-atrus.github.io/GCS-Celestial-Events/

Support the work: https://ko-fi.com/alistairatrus11

Join the Order of the Chrysalis on Discord: https://discord.gg/JshTph47a3

### Added bodies and fixed stars

Chiron, Ceres, Pallas, Juno and Vesta are computed in-page by numerical integration (RK4, 4-day step, Sun, planets and Moon as perturbers) from JPL Horizons state vectors at J2000, lazily toward the requested date with cached checkpoints, Hermite interpolation and light-time correction. Validated against JPL Horizons observer longitudes at eleven moments spanning 1800–2200: median error 0.27 arcminutes, maximum 1.45 arcminutes (Chiron at 1800; every other sampled position within 0.61 arcminutes). Mean North and South Node and Mean Lilith use the standard mean-element polynomials (Meeus); the true, osculating forms are not used. All eighteen bodies and points sound in the alignment chord on the same terms; the node axis sounds as structural grounding and is excluded from the tightest-three prose selection, which is otherwise pure orb order. Ten fixed stars (Alcyone, Sirius, Arcturus, Galactic Centre, Regulus, Aldebaran, Antares, Fomalhaut, Spica, Algol) colour the reading by conjunction within 1° only, in prose, with no glyph; proper motion is not modelled. The events list, element/modality balance and dignities remain Sun–Pluto.
