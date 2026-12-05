# UrbanAdvection-3D submission readiness

## Recommendation

Position the project as a pre-revenue Beta (0 to 1) deep-tech prototype in urban solutions and sustainability. The competition's 13th-edition materials describe Beta as a pre-revenue idea or prototype with commercialization potential. The team has confirmed that its student-founder eligibility and right to submit the project and its intellectual property are in place.

The strongest story is a research-led, three-dimensional scenario tool that links wind assumptions with terrain and building geometry. Keep all claims about customers, willingness to pay, model accuracy, and emergency use explicitly prospective.

## What the repository supports

- **3D product path:** React, Deck.gl and MapLibre components render terrain, building tiles, monitoring posts, dispersion voxels, wind paths and reverse trajectories.
- **Spatial foundation:** NestJS services and PostGIS queries serve building and street-canyon geometry; the repository includes a Kyiv elevation raster and an OpenStreetMap extract.
- **Simulation prototype:** The Python worker implements a reduced-order 3D advection-diffusion calculation on a voxel grid. It uses wind direction and speed, roughness and diffusion inputs, terrain, a building-height mask, and a semi-empirical street-canyon adjustment.
- **Additional code paths:** Reverse particle tracing and wind-adjusted inverse-distance interpolation are present. Describe these as prototype features, not validated analytics.
- **Run handling:** FastAPI endpoints, a NestJS gateway, Celery and RabbitMQ provide a path for queued calculations and stored results.

## Evidence gaps to keep visible

- The seeded Kyiv monitoring locations are placeholders. The worker generates random air-quality and weather readings; these are synthetic demo values, not measurements from a verified network.
- No live weather or air-quality provider is connected in the checked code. A scenario can use manually supplied wind and release assumptions.
- The dispersion model is reduced-order and is not building-resolving CFD. The repository does not provide independent validation against trusted sensor observations or a reference model.
- The pollution scalar is labeled in g/m3, but the street-canyon adjustment adds a term proportional to emission rate divided by wind speed and street width. Those dimensions do not directly yield g/m3; a domain expert should review the formulation and units before any quantitative claim.
- The asynchronous demo-observation generator calls `asyncio.to_thread(...)` without awaiting the returned coroutine. Do not rely on this path to provide fresh station data until it is repaired and checked.
- Building-level exposure scores use a geometric occupancy heuristic; the repository does not include verified population or occupancy data. Do not describe them as measured population exposure.
- The inspected Python tests focus on geometry helpers. They do not establish predictive accuracy or operational readiness.
- No customer interviews, paid pilots, revenue, pricing research, or willingness-to-pay evidence were present in the reviewed materials. The buyer segments and software-license model in the pitch are hypotheses.
- The source tree contains ambitious notes on population exposure and health/economic risk. The submission does not claim those outcomes as established product results.

## Fit to the judging criteria

| Criterion | Evidence in this submission | Remaining proof |
| --- | --- | --- |
| Innovativeness | 3D urban geometry, terrain and weather assumptions in one scenario workflow | Compare with alternatives in customer discovery; establish model value against a benchmark |
| Commercial feasibility | Municipal teams, consultancies and operators; paid pilot followed by a software license | Interviews, data access, procurement path, pricing and pilot partner |
| Impact | Potential contribution to urban sustainability and civilian contingency planning in Ukraine and Europe | Field validation and a measured benefit for one real monitoring decision |
| Capability to execute | Existing frontend, API, spatial database services and Python simulation worker; student founder with academic supervisor | Replace synthetic inputs, validate performance, complete a monitored pilot |

## Submission rules checked on 5 December 2026

- Executive summary: English, PDF, no more than 500 words. The prepared summary is 329 words.
- Pitch deck: English, PDF, no more than 20 slides. The prepared deck has 15 slides.
- Video: optional but encouraged, MP4 preferred, no longer than 5 minutes. The team has chosen to omit the optional video from this submission package.
- The FAQ lists an early-bird deadline of 31 January 2027, 23:59 Singapore time, and final submission deadline of 31 March 2027, 23:59 Singapore time.
- Registration is still required on the competition platform. The team must check the final online form, participant profiles, student/founder details, and current rules before submitting.

The competition rules say submissions and sessions are public and give the organizer permission to reproduce and share materials to run and publicize the competition. Do not add confidential project information, personal data, or sensitive operational locations. The deck uses the project name as the temporary team name, as requested.

## Official sources

- [13th-edition rules and submission requirements](https://lkygbpc.agorize.com/en/challenges/13th-edition/agreements)
- [13th-edition FAQ and current deadlines](https://lkygbpc.agorize.com/en/challenges/13th-edition/pages/faqs?lang=en)
- [13th-edition competition information and Beta category](https://lkygbpc.agorize.com/en/challenges/13th-edition/pages/competition-information?lang=en)
