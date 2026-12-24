---
title: "Detailed changelog"
parent: "SDDP 19.0"
nav_order: 2
layout: default
---

# SDDP 19.0.3rc3
📅 Date: ****-**-**<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.3rc3-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.3rc3-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.3rc3-setup-linux.bin)

## Graphical user interface
### New Features and Improvements
  * Improved the performance of result charts and dashboards, especially with a large number of series
  * The interface no longer freezes while result charts and dashboards are processed, and now shows their progress
  * The Results screen now shows the reason when a chart cannot be generated (e.g. insufficient memory or too much data)

### Fixed issues
  * Results
    * Fixed percent charts with many points being shown blank
    * Fixed missing series in charts that combine deterministic data with data by scenario
    * Removed the weighted average from the aggregation criteria of agents, which is not supported and caused an error
    * Fixed the dashboard editor freezing when a message was shown while dragging a chart
  * Map
    * Fixed a crash when typing a date, and typed dates not being applied to the map
    * Fixed neutral buses of converters being shown in the DC bus layer
    * Fixed the translation of the transformer loading output in the legend

## Reliability Module (Coral)
### New Features and Improvements
  * Incomplete SDDP output files, or with fewer series than the simulation, are now reported
  * CVaR parameters outside their valid ranges are now reported before the simulation
  * Option values in coral.dat are now case-insensitive
  * Added a warning when coral_filter.dat selects the same scenario more than once

### Fixed issues
  * Fixed the units of the SDDP output files read by Coral: energy per block or stage was read as hourly, which could hide loss of load
  * Fixed thermal commitment and other SDDP outputs being ignored depending on the plant order
  * Fixed power injection scenarios being ignored
  * Fixed plant ramps being ignored outside reserve groups when joint reserve is disabled
  * Fixed outages of three-winding transformers being ignored
  * Fixed the upper bound of circuit flow sum constraints and the operating status of DC links
  * Fixed the discharge efficiency not being applied to the stored energy of batteries
  * Fixed the selection of circuits to restore when the limit of circuits out of service (MCCI) is exceeded
  * Fixed the binary search with a single target (EPNS or LOLP) and its CVaR in parallel runs
  * Fixed firm capacity being given to existing thermal plants without commitment
  * Fixed the units in the headers of the network availability (pu) and system EENS CVaR (MWh) outputs
  * Generation constraint violations are no longer reported in the analytical single-node mode, which does not evaluate them

# SDDP 19.0.3rc2
📅 Date: 2026-12-17<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.3rc2-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.3rc2-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.3rc2-setup-linux.bin)

## Operation Planning Module (SDDP)
### Fixed issues
  * Hourly representation
    * Fixed infeasible hourly problems when the thermal commitment is solved with relaxed integrality (binary variables not represented), in cases with ramp constraints and minimum up or down times: the commitment is now passed from one hourly time slice to the next without rounding, so results of cases that already ran with relaxed integrality may change slightly

# SDDP 19.0.3rc1
📅 Date: 2026-12-16<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.3rc1-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.3rc1-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.3rc1-setup-linux.bin)

## Expansion Planning Module (OptGen)
### Fixed issues
#### OptGen 1
  * Fixed the restart of a study run again in a folder that still held a previous run's results
  * When OptGen fails inside a horizon (e.g. an SDDP error), the restart now resumes that horizon from the iterations already done
#### OptGen 2
  * Fixed a failure when a generic constraint uses the commitment of a thermal plant without unit commitment: the term is now ignored, with a warning
  * Added support for SDDP's circuit overload penalty: when enabled in the SDDP execution options, existing circuits can be overloaded at the penalty cost, and the overload is reported in a new output.

# SDDP 19.0.2
📅 Date: 2026-12-15<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.2-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.2-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.2-setup-linux.bin)

## Operation Planning Module (SDDP)
### New Features and Improvements
  * New output "Renewable station: generation", with the generation of the renewable plants aggregated by renewable station

### Fixed issues
  * Fixed the future cost function calculation for cases with multi-stage generic constraints
  * Fixed the future cost function calculation for cases with generic constraints that have terms of initial storage of hydro plants
  * Fixed an issue that could prevent the execution of cases with fuel contracts or fuel reservoirs in more than one system
  * Improved the hydro non-controllable spillage model with the typical days representation, to prevent numerical issues
  * Fixed the removal of temporary files at the end of the execution on Linux, which failed in hourly studies with a large number of stages and scenarios
  * Hourly representation
    * Fixed joint reserves with backed elements, in which elements that are only backed were also treated as reserve providers
    * Fixed the gas emission constraint, to consider the terminal function option defined in the case

## Expansion Planning Module (OptGen)
### Fixed issues
#### OptGen 1
  * Fixes rolling horizon runs with historical inflows when the historical series needs to be repeated for the initial hydrological year.
#### OptGen 2
  * Fixed an error related to the restart functionality
  * Add slack variable to minimum turbining constraints of hydro plants
  * Multi-stage generic constraints now count every stage of each season (weekly studies)
  * Fixed an error related to Battery O&M cost in objective function
  * Fixed generic constraints with generation of multi-fuel thermal plants
  * Fixed fuel availability with fuel storage, which prevented moving fuel between stages
  * Fixed an error related to demand variable in interpolation constraints
  * Fixed the secondary reserve limit of CSP plants
  * Fixed reserve sharing between areas when an area has no requirement of its own
  * Interconnections and circuits replaced by projects no longer carry shared reserve
  * Fixed the generation reserve requirement output, which showed misaligned columns
  * Fixed the fuel offtake output, which double counted contract renewal stages

## Short-Term Scheduling Module (NCP)
### Fixed issues
  * Fixed time series with time steps of 20, 12, 10, 6, 4, 3, 2 and 1 minutes, which were read at hourly resolution
  * Fixed the storage change in the executive summary report, whose minus sign was shown as "?"

# SDDP 19.0.2rc3
📅 Date: 2026-12-09<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.2rc3-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.2rc3-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.2rc3-setup-linux.bin)

## Operation Planning Module (SDDP)
## Fixed issues
  * Fixed the minimum generation of hydro plants read from the CSV hydro configuration file
  * Fixed the storage of energy supply chain storages passed from one stage to the next with weekly typical days
  * Fixed the generic constraint terms of system generation, demand and net generation, which now take the same variables and coefficients as the load balance
  * Fixed the future cost function of cases with variable production coefficient and generic constraints on system generation or net generation
  * Fixed the association of joint reserves with their reserve areas
  * Fixed the per-plant secondary reserve outputs and reserve cost in reserves with one constraint per backed element
  * Fixed the maintenance of batteries in the additional years and in the static configuration
  * Hourly representation
    * Fixed an issue with multi-fuel thermal plants representation that led to inconsistencies in the minimum generation requirement of these units
    * Fixed the non-exclusive joint reserve of a plant, which was counted more than once in the constraints that take reserves of more than one direction
    * Fixed the reserve limits of CSP plants that back non-exclusive joint reserves

## Graphical user interface
### New Features and Improvements
  * The execution window can show the SDDP execution monitor in place of the execution log, with the "Execution monitor" switch

###  Fixed issues
  * Fixed an issue with thermal available capacity in Firm capacity/energy in Expansion planning screen

## Expansion Planning Module (OptGen)
### Fixed issues
  * Fixed an issue with initial condition of hydro inflows when using rolling horizon strategy with historical inflows
  * Fixed an issue with OptGen restart when the case finishes with an error (instead of crashing)

## Short-Term Scheduling Module (NCP)
### New Features and Improvements
  * NCP writes the run statistics file ncpstat.psr at the end of each run

### Fixed issues
  * Fixed the minimum flow penalty of waterways, which was applied only when a chronological minimum flow was defined
  * Fixed the non-exclusive joint reserve of a plant, which was counted more than once in the constraints that take reserves of more than one direction

# SDDP 19.0.2rc2
📅 Date: 2026-12-03<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.2rc2-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.2rc2-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.2rc2-setup-linux.bin)

## Operation Planning Module (SDDP)
### Fixed issues
  * Hourly representation
    * Fixed the formulation to prevent renewable plants from participating in RPD joint reserves

# SDDP 19.0.2rc1
📅 Date: 2026-12-02<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.2rc1-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.2rc1-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.2rc1-setup-linux.bin)

## Operation Planning Module (SDDP)
###  New Features and Improvements
  * Generic constraints now accept joint reserve terms of thermal and renewable plants (upward) and of thermal, hydro and battery plants (downward)

### Fixed issues
  * Thermal and hydro capacity margin outputs now have the same definition in block and hourly representation
  * Fixed the storage limits of batteries in upward and downward exclusive joint reserves
  * Hourly representation
    * Fixed the minimum flow penalty of waterways
    * Fixed joint reserve and battery terms in generic constraints

## Expansion Planning Module (OptGen)
###  Fixed issues
  * Fixed an issue that kept transmission expansion projects out of operation in the final simulation for some years after they were built.
  * Fixed an issue that caused the operative lifetime of transmission expansion projects to be ignored.
  * Fixed an issue that left the AC interconnection and DC link capacity outputs without data in OptGen 2.

## Graphical user interface
###  Fixed issues
  * Fixed the conversion of databases older than v18 when opening them in v19

# SDDP 19.0.1
📅 Date: 2026-12-01<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1-setup-linux.bin)

## Operation Planning Module (SDDP)
###  Fixed issues
  * Fixed an issue that disabled the representation of random outages of circuits, transformers and renewable plants

## Short-Term Scheduling Module (NCP)
### Fixed issues
  * Fixed the unit of the fixed penalty of joint reserves, which is now read in k$/MWh (legacy NCP cases are converted from $/MWh)
  * Fixed the maximum injection of fuel reservoirs, which forced the injection to zero when no maximum was given
  * Fixed the final storage of hydro plants in generic constraints with a stage or custom time window, which summed every hour instead of taking the last one
  * Fixed the downward and non-spinning joint reserve outputs, which repeated values of the upward reserve


# SDDP 19.0.1rc9
📅 Date: 2026-11-30<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc9-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc9-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc9-setup-linux.bin)

## Operation Planning Module (SDDP)
###  Fixed issues
  * Fixed an issue related to memory consumption that could lead to stack overflow for cases with large electrical networks

# SDDP 19.0.1rc8
📅 Date: 2026-11-27<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc8-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc8-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc8-setup-linux.bin)

## Expansion Planning Module (OptGen)
###  Fixed issues
  * Fixed the renewable modification file written by OptGen.

## Graphical user interface
###  Fixed issues
  * Reloading the case after an OptGen run no longer deletes some files the run created.

## Reliability Module (Coral)
### Fixed issues
  * Corrected the pseudo-sequential loss of load duration (LOLD) and frequency (LOLF) estimates, using stationary outage reconstruction and the inverse of the reconstructed hours with load shedding
  * Corrected the loss of load frequency annualization to use the full stage duration
  * Corrected the stationary initialization of sequential outages
  * Fixed the preservation of transition timing across hourly steps
  * Fixed the forward state restoration offset
  

# SDDP 19.0.1rc7
📅 Date: 2026-11-26<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc7-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc7-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc7-setup-linux.bin)

## Operation Planning Module (SDDP)
###  Fixed issues
  * Fixed an issue in the execution of the DPR calculator
  * Hourly representation
    * Fixed hydro bypass flow when filling dead storage
    * Fixed reserve direction in circuit limits and sum constraints
    * Fixed DC link quadratic losses in the bus balance
    * Fixed flexible demand deficit and shifting window
    * Fixed reserve limits of batteries and unit-represented thermal plants
    * Fixed joint hydro/battery upward reserve in generic constraints
    * Fixed start-up cost of thermal plants without cooling times
    * Fixed hours on/off count of thermal plants across stages
    * Fixed target storage of fuel reservoirs and gas emissions

## Short-Term Scheduling Module (NCP)
### New Features and Improvements
  * Added generation offers in p.u. of the available capacity
  * Enhancement in the full transmission network representation model

### Fixed issues
  * Fixed the value of the water in transit at the end of the horizon, which could lead reservoirs to be emptied into the water travel time
  * Fixed the minimum total outflow of hydro plants, which was ignored when no chronological value was given
  * Fixed the storage of energy supply chain storages without storage capacity and of future ones


# SDDP 19.0.1rc6
📅 Date: 2026-11-23<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc6-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc6-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc6-setup-linux.bin)

## Operation Planning Module (SDDP)
###  Fixed issues
  * Generation offers relative to the available capacity are now given in p.u. instead of percentage


# SDDP 19.0.1rc5
📅 Date: 2026-11-23<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc5-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc5-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc5-setup-linux.bin)

## Operation Planning Module (SDDP)
### Fixed issues
  * Fixed issue on internal data loading procedure that could lead to memory corruption and crash the execution  

## Short-Term Scheduling Module (NCP)
### New Features and Improvements
  * The data validation report groups the violations of each element and check over time, instead of one line per time step
  * The data validation report is written in the language of the case (English, Spanish or Portuguese)


# SDDP 19.0.1rc4
📅 Date: 2026-11-19<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc4-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc4-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc4-setup-linux.bin)

## Operation Planning Module (SDDP)
### Fixed issues
  * Fixed issue with the historical scenarios generation in TSL module


# SDDP 19.0.1rc3
📅 Date: 2026-11-18<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc3-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc3-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc3-setup-linux.bin)

## Operation Planning Module (SDDP)
###  New Features and Improvements
  * Hourly representation
    * Enhancement in the full transmission network representation model
    * Hourly solution status now distinguishes infeasible problems from problems without a solution for other reasons,
      such as the time limit

## Short-Term Scheduling Module (NCP)
### New Features and Improvements
  * Added the execution options presolve, crossover, MIP horizon and absolute tolerance
  * Added the hydro plant option to not allow spillage
  * The execution status now distinguishes infeasible problems from problems without a solution for other reasons, such as the time limit


# SDDP 19.0.1rc2
📅 Date: 2026-11-17<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc2-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc2-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc2-setup-linux.bin)

## Operation Planning Module (SDDP)
###  New Features and Improvements
  * Added generation offers in percentage of the available capacity
###  Fixed issues
  * Fixed an issue with the handling of default parameters for DPR-type reserves when parameter fields are empty

## Short-Term Scheduling Module (NCP)
### New Features and Improvements
  * Added an executive summary report (NCP-summary.pdf), written in the language of the case at the end of each successful run, with the case information, solver statistics, main results and charts

### Fixed issues
  * NCP no longer deletes the sddp.log file at the start of the run
  * Fixed the target turbined water constraints of hydro plants, which were ignored
  * Fixed the fuel constraints, whose limit was read as zero and which could stop the execution with an error
  * Fixed the inflows of the hybrid execution, which were zero
  * Fixed the reserve scenarios, which took the value of the previous hour
  * Fixed hydro plants represented by units whose generation grid has too few points, which had their generation forced to zero
  * Fixed thermal plants with only hot start-up data, which could never start up
  * Fixed the maximum number of load variations of thermal plants, which was not enforced
  * Fixed the value of the water in transit to run-of-river plants, which took the value of an upstream reservoir
  * Fixed the data validation checks that were skipped when some elements were inactive


# SDDP 19.0.1rc1
📅 Date: 2026-11-13<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc1-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc1-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.1rc1-setup-linux.bin)

## Operation Planning Module (SDDP)
###  New Features and Improvements
  * Improved the representation of proportional gauging stations in the inflow scenario generation


# SDDP 19.0

📅 Date: 2026-11-12<br>
🔗 Download:
[Windows](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.0-setup.zip)
\|
[Windows (Offline)](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.0-setup-offline.zip)
\|
[Linux](https://www.psr-inc.com/app/link/?t=d&f=sddp-19.0.0-setup-linux.bin)

Official release