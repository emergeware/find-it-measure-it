# Find It, Measure It

**A correlative microscopy workflow that finds features, says where to measure next, and reports how far each conclusion can be trusted.**

Machine Learning for Microscopy Hackathon 3, challenge 1.22, *Find It, Measure It: AI-Guided Correlative Microscopy* (Quantum Design USA).

The program combines secondary-electron (SE) images, four-quadrant backscattered-electron (BSD) signals, X-ray maps (EDS) and atomic force microscopy (AFM). It runs on the three samples of the challenge: Cu-Zn brass, PS/LDPE polymer and Nb₃Sn superconducting wire.

![Findings on the three samples](docs/images/findings.png)

*Data of the three samples, with features found by the program. Counts and outlines of features are hypotheses.*

**[Watch the 3-minute video](https://youtu.be/E8VB7lp2RZ0)** (English, with subtitles): the problem, the method and the results.

| Read | For |
|---|---|
| [2-page summary](docs/summary.pdf) | the essentials |
| [Technical report](docs/technical_report.pdf) | methods, validation, results, failures and references |
| [Results of the three samples](results/index.html) | the reports written by the program (download the folder and open `index.html`) |

## What it found

- **Stored positions and scales can be wrong.** On the polymer, the 15 kV SE image lies 8.89 µm from its stored position. On the wire, the AFM field declared as 60 µm is 20 µm wide (both *established*).
- **Wire: topography follows composition.** Nb-rich areas stand 143.5 nm above the Cu matrix (*established*, interval 105.8 to 146.5 nm).
- **Brass: relief explains part of the fine SE and BSD contrast** (*established*). The origin of the larger patches is *undecidable* with these data.
- **Polymer: stiffness separates the phases** (*probable*). One stiffness frame (2000 s) covers the 116 open blocks; separate windows would cost 14384 s.
- **Less instrument time.** Stopping EDS early and interlacing the AFM lines reached a reliable target list in 681 s instead of 2687 s (*probable*: simulation on one brass specimen).
- **The program rejects its own claims.** That its measurement plan beats the complete scan was first published as probable, then lowered to *undecidable* when it did not survive a shift of the EDS map.

Every conclusion goes to an evidence ledger with its value, interval, test, the channels behind it and one of four states:

| State | Meaning | Conclusions |
|---|---|---|
| established | holds in at least 95% of the repetitions | 47 |
| probable | 70% to 95% | 12 |
| undecidable | below 70% | 10 |
| hypothesis | no test able to decide it | 43 |

## Quick start

Python 3.14. The program runs locally, without network access.

```bash
python -m pip install -r requirements.txt
```

Download the [challenge dataset](https://www.dropbox.com/scl/fo/6orwbrak4x9rzu7ra9oow/AO_6vu6x-vV7Pq35u73GOyw?rlkey=rp8pf744c1x9i0fmv44z8eymk&st=3j72kxb2&dl=0) and place it so that the folders `Datasets/Brass`, `Datasets/Polymer` and `Datasets/Superconducting_Wire` exist.

| Command | Result |
|---|---|
| `python -m find_it_measure_it run brass` | full workflow and report of one sample (`brass`, `polymer` or `wire`) |
| `python -m find_it_measure_it ask brass "find Cu-rich regions with notable surface relief and recommend where to measure roughness"` | the same, with a plan that answers the request |
| `python -m find_it_measure_it replay brass` | comparison of acquisition strategies, replayed on the brass data |
| `python -m find_it_measure_it deliver` | comparison of the three samples and the index page |
| `python -m pytest --data=Datasets -m "not slow"` | fast tests; without `-m "not slow"`, the full suite |

Each run writes `outputs/<sample>/report.html`, to read, and `report.json`, for other programs. The three samples take about five and a half minutes on an ordinary workstation; the full test suite takes about an hour. All random draws use fixed seeds.

## How it works

![Candidate blocks and plan on the brass](docs/images/plan.png)

*Brass, example request: 34 blocks already meet it, 146 are open and go to the plan, 200 do not meet it.*

| Step | Module | What it does |
|---|---|---|
| Load | `ingestion.py`, `config.py`, `samples/` | reads the open-format files and checks them against their metadata |
| Register | `registration.py`, `wire_registration.py`, `polymer_registration.py`, `shadow.py` | aligns the channels by what the images show, with held-out blocks as the test |
| Materials | `brass_materials.py`, `polymer_materials.py`, `wire_materials.py`, `classes.py` | separates phases with the channel that responds to them |
| Height | `geometry.py`, `wire_geometry.py`, `sensors/bsd.py` | integrates height from the four BSD quadrants and compares it with AFM |
| Features | `features.py`, `relief.py` | detects pits, scratches, regions and notable relief |
| Contrast | `contrast.py` | tests composition against relief as the origin of image contrast |
| State | `sample_state.py`, `core.py` | fuses the evidence on one grid and fills the ledger |
| Plan | `request_parser.py`, `plan.py` | turns a typed request into a ranked, costed list of measurements |
| Replay | `replay.py` | buys recorded data piece by piece to compare acquisition strategies |
| Report | `report/` | writes the HTML pages, the JSON file and its schema |

```text
find_it_measure_it/   the program
tests/                automated tests
studies/              synthetic studies that fixed the rules, used by the tests
results/              reports of the three samples, written by the program
docs/                 summary, technical report and figures
```

## Limits

- One specimen and one AFM field per material, with no external labels: validation is agreement between measurements.
- The position of the brass EDS map is undecidable, so 28.3% of its pixels have an undecidable class.
- Composition and stiffness are relative, without calibration standards.
- The program is not connected to an instrument. Time savings come from simulation on recorded data.

## Team

| | |
|---|---|
| Rodrigo Ivan Goytia Mejia | Lead Multidisciplinary Developer |
| Lorenzo Leopoldino Ansolin | Multidisciplinary Developer |
| Kenny Douglas Gretzkie | Multidisciplinary Developer |

itt-Oceaneon / UNISINOS; Emergeware Technologies

## License

[MIT](LICENSE). The license covers the code and documents of this repository. The challenge data belong to their providers and are not included.
