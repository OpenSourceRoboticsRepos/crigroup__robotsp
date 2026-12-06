# CLAUDE.md

## What this is
RoboTSP (ICRA 2018, Suarez-Ruiz, Lembono, Pham): a ROS 1 (Kinetic) Python package
that solves the Robotic Task Sequencing Problem. Given drilling targets (rays) and a
6-DoF arm in OpenRAVE, it (1) solves a TSP in task space (2-Opt / RNN / SCIP),
(2) picks one IK solution per target along that order with a Dijkstra search on a
layered C-space graph, (3) plans collision-free trajectories (BiRRT + shortcutting)
between consecutive configurations. Baselines: GLKH (GTSP) and TSP in C-space.

## Layout
- `src/robotsp/` - `solver.py` (robotsp_solver, glkh_solver, tsp_cspace_solver,
  SolverParameters), `tsp.py` (two_opt, nearest_neighbor, scip_solver, lkh wrapper),
  `construct.py` (graph builders), `metric.py` (C-/T-space metrics), `parser.py` (TSPLIB).
- `scripts/airbus_challenge_example.py` - RoboTSP on the 245 holes of the Airbus panel
  (Denso + drill) then viewer + IPython. `scripts/run_benchmarks.py` - paper benchmarks
  written to `data/benchmarks.hdf5` (the bundled file holds the authors' results).
- `tests/` - nosetests (TSPLIB parser and TSP solvers on `lkh_solver/tsplib`).
- Dependencies (`robotsp.rosinstall`, `.travis.yml`): OpenRAVE 0.9, raveutils (world
  `worlds/airbus_challenge.env.xml`, robot models, IK helpers), openrave_catkin,
  baldor, criutils, crigroup/lkh (lkh_solver, glkh_solver C sources). Python 2 only.

## Build / run (native)
Ubuntu 16.04, ROS Kinetic, OpenRAVE from crigroup/openrave-installation, then
`wstool merge robotsp.rosinstall; catkin_make; nosetests tests/`. The scripts load
`worlds/...` through OPENRAVE_DATA, which must include `raveutils/data`.

## Docker (replication)
- `Dockerfile`: ros:kinetic-ros-base-xenial + FCL 0.5.0 + OpenRAVE commit 7c5f5e27
  (0.9) built from source + catkin ws with pinned dependency commits; IKFast for the
  Denso is generated at build time (`docker/prepare_ikfast.py`).
- `docker/entrypoint.sh` sources the ws and sets OPENRAVE_DATA.
- `docker/run_demo.sh` (default CMD): nosetests, `docker/airbus_headless.py`
  (headless example: tour, planning time, cycle time) and
  `docker/benchmark_vs_paper.py` (same seeded subsets as run_benchmarks.py, compares
  against `data/benchmarks.hdf5`). Ends with `[demo] RESULT: PASS|FAIL`.
- `docker build --progress=plain -t osrr/crigroup__robotsp:demo .`
  `docker run --rm --name osrr_robotsp osrr/crigroup__robotsp:demo`
  Env: `DEMO_SIZES="25 50"`, `DEMO_GLKH=1`.

<!-- osrr-prebuilt-image -->
- Prebuilt image (instead of building): the fork's GitHub Actions workflow (`.github/workflows/osrr-docker.yml`)
  builds this Dockerfile on every push to `osrr-replication` and publishes it as a public package (linux/amd64):
  `docker pull ghcr.io/opensourceroboticsrepos/crigroup__robotsp:demo`
  `docker tag ghcr.io/opensourceroboticsrepos/crigroup__robotsp:demo osrr/crigroup__robotsp:demo`
  then use the same `docker run` command as above. The demo itself still runs locally (data/GPU as noted above).
