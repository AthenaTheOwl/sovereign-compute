# sovereign-compute

India's ministry told Parliament in July that 237 users had approval for about 9.318 million subsidised GPU-hours. Its [December 22 year-end review](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2353332) gives a much larger total for the same number of users and does not explain the gap, so check both before you quote either. A UK evaluation records a one-million GPU-hour allocation for a single project at Bristol. The default report shows what governments have awarded, who can use it and what the records establish about consumption. [India's parliamentary answer](https://sansad.in/getFile/lsapps/loksabhaquestions/annex/188/AU1812_81bZkR.pdf#page=1) · [UK AIRR evaluation](https://assets.publishing.service.gov.uk/media/6b08439644b16eb36a9dbfd3/baseline_evaluation_of_the_ai_research_resource.pdf#page=65)

The five programs in the separate 2026Q2 fixture total 15.3 GW announced and 5.9 GW
under the model's silicon, power, water and talent caps. How much would better
water availability buy Saudi HUMAIN? Raising its water cap from 1.6 to the full
6 GW announced adds 0.4 GW. At that point the fixture's 2 GW talent cap binds.

## What it does

Every G20 government has put out a sovereign-AI compute plan since 2024. Most cannot
be built at the announced scale: CoWoS packaging is rationed, HBM is rationed,
transformers run years out, and a desert datacenter still needs water it does not
have. The announcements compete for the same scarce parts, and nobody has put the
programs in one table to see whose number survives contact with the supply chain.

sovereign-compute is that table. It takes a national program, scores its announced
capacity against four binding inputs (silicon, power, water, talent) and prints the
real gigawatts left over plus the one constraint that kills the rest. The UAE's G42
program loses 3.1 GW to water. Saudi HUMAIN loses 4.4 the same way, down to 27% of
what it announced. The UK and EU don't run out of grid or chips; they run out of
people. The four per-axis caps are screening assumptions stored in the program fixtures.

## try it

With no arguments, the report opens with the public access records reviewed on December 25. Select a quarter to read the committed scenario on its own:

```
$ python -m sovereign_compute show --quarter 2026q2
sovereign AI compute feasibility - 2026q2
5 national programs scored on silicon / power / water / talent

rank program                            announced   real    gap binding
---- ---------------------------------- --------- ------ ------ --------
1    United Kingdom: AI Safety Instit..     0.80G  0.50  0.30 talent
2    European Union: AI Factories pro..     2.00G  1.10  0.90 talent
3    India: IndiaAI compute capacity        1.50G  0.80  0.70 silicon
4    United Arab Emirates: G42 AI com..     5.00G  1.90  3.10 water
5    Saudi Arabia: HUMAIN sovereign A..     6.00G  1.60  4.40 water

announced across all programs : 15.30 GW
projected real capacity       : 5.90 GW
phantom GW (announced - real) : 9.40 GW (61% of announced)

weakest program : Saudi Arabia: HUMAIN sovereign AI buildout (27% of announced is feasible, binding on water)
most common binding constraints : talent, water (2 of 5 programs each)
```

Run `python -m sovereign_compute show --relax-axis water` to compare each
program's baseline with the same program at full announced water capacity.
Saudi HUMAIN moves from 1.60 to 2.00 GW. IndiaAI stays at 0.80 GW because
its silicon cap still binds. Choose silicon, power, water or talent.

The 5.90 GW "projected real capacity" adds up each program's standalone
binding-axis minimum. Programs that draw on the same scarce supply can't all claim
it at once, so the total buildable at the same time may be lower. See the
[shared-resource caveat](docs/axis-screen-interpretation.md).

## live demo

An interactive Streamlit page wrapping the same `show` result: ranked programs, the
phantom-GW headline, and per-axis detail. It reads the committed
`data/scorecards/2026q2.jsonl` directly, with no network, no secrets.

local:

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

deploy on Streamlit Community Cloud -> New app -> repo
`AthenaTheOwl/sovereign-compute`, branch `main`, main file `streamlit_app.py`.

<!-- live url: https://<your-app>.streamlit.app -->

## How it connects

sovereign-compute sits on top of the per-axis models. It pulls their numbers and adds
the program shape and the country-by-country comparison.

- [grid-silicon](https://github.com/AthenaTheOwl/grid-silicon): the power axis:
  announced-vs-energized megawatts on the actual grid.
- [wafer-to-watt](https://github.com/AthenaTheOwl/wafer-to-watt): the silicon axis:
  how many of the announced chips the packaging line can actually deliver.
- [interconnect-alpha](https://github.com/AthenaTheOwl/interconnect-alpha): queue
  survival: the odds a queued project ever reaches commercial operation.
- [robust-siting-lab](https://github.com/AthenaTheOwl/robust-siting-lab): the
  optimization layer for where the capacity should actually go.

## How to run

```bash
python -m sovereign_compute            # show the committed scorecard (default)
python -m sovereign_compute scorecard  # regenerate the report + JSONL from fixtures
python -m sovereign_compute validate   # check committed scorecards stay within bounds
```

## Layout

```
sovereign-compute/
  README.md
  LICENSE
  AGENTS.md
  .gitignore
  specs/
    0001-foundation/
      requirements.md          # R-SC-NNN
      design.md
      tasks.md
      acceptance.md
  docs/
    first-pr.md
    axis-screen-interpretation.md  # method note: minimum axis as a conditional screen
```

Downstream additions:

```
  src/sovereign_compute/
    program/loader.py
    program/schema.py
    feasibility/silicon.py        # consumes wafer-to-watt-style data
    feasibility/power.py          # consumes grid-silicon-style data
    feasibility/water.py
    feasibility/talent.py
    scorecard/aggregate.py
    scorecard/binding_constraint.py
    report/render.py
  schemas/
    program.schema.json
    feasibility_result.schema.json
    scorecard.schema.json
  programs/
    uae-g42.yaml
    saudi-humain.yaml
    eu-ai-factories.yaml
    indiaai.yaml
    uk-aisi.yaml
    france-mistral-cluster.yaml
    japan-keidanren.yaml
    canada-canadian-ai.yaml
    singapore-aisg.yaml
    korea-k-cloud.yaml
  data/
    silicon_allocations_2026q2.json
    grid_capacity_by_country.json
  reports/
    2026-Q3-scorecard.md
  eval/
    sanity_bounds.py              # no program > 100% of announced
```

## Method update

[October method update: The minimum axis is a conditional capacity screen](docs/axis-screen-interpretation.md).

## License

MIT. See [LICENSE](LICENSE).
