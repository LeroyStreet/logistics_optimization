# DOTS replenishment pilot — synthetic CSV pack v1.0.0

NOT AN OPERATIONAL PLAN. All stock, demand, capacities, nodes, routes, distances,
prices and emissions factors are invented. No real facility coordinates, GPS or
source rows are included. Inspired by DOTS multimodal schema and aggregate patterns;
no calibration or validation of actual corridors, quotations or carbon factors.

## Scope
2 supply hubs, 3 warehouses, 2 non-substitutable commodities, 7 consumption days,
12 route alternatives, 5 independent scenarios; 5 t integer lots. Cross-commodity
shared storage, departure and resource capacities; road/rail/inland waterway legs,
handling, calendars, multi-period lead times, exogenous supply replenishment.
No sea routes: their longer observed times would be poorly covered by this horizon.
No multi-stop routing, vehicle returns, shelf life, procurement, or actual dispatch.

## Read order
nodes, commodities, initial_inventory, supply_arrivals, demand, mode_assumptions,
route_candidates, route_legs, route_resource_usage, departure_options,
resource_capacity, scenarios, scenario_events. Then reference_plan,
reference_inventory, validation_results, data_dictionary and provenance.
UTF-8 comma-separated CSV, dot decimal, boolean True/False. Blank infeasible metrics
mean not applicable, never zero. All quantity/capacity units are tonnes except
lot counts. Cost is USD per 5 t lot; emissions kgCO2e per 5 t lot.

## Time and inventory contract (IMPORTANT)
Periods t=0..7; demand only 1..7. Day 0 is a pre-demand dispatch opportunity.
At each t: receive external and transport arrivals -> check peak shared storage ->
consume demand -> dispatch -> check each commodity's minimum closing stock.
Initial stock is before day 0; no pre-horizon transit. lead_periods = ceil(nominal
hours / 24), arrival = departure + lead. Transfers already included in route time,
cost and emissions. Never add them again. Calendars are departure periods;
max_lots_total is shared across goods. Resource usage occurs at departure+offset.
No vehicle conservation: ROAD capacities are booked one-way lane throughput.
All demand and safety stock are hard constraints, including day 7. End targets
beyond day 7, holding costs and in-transit holding costs are not modeled.

## Scenarios and objective
Each scenario starts from the same initial state. BASE minimizes money. GREEN uses
500 USD/tCO2e (a synthetic sensitivity, not a recommended price). BORDER_CLOSURE
sets BORDER_N capacity to zero at use times 2..3; DEMAND_SURGE adds 5 t/day cereal
at W2 on days 5..7; NO_ACCESS blocks all arrivals to W2 and MUST be infeasible.
Events are known before optimization: this is NOT a test of unannounced closure
or recourse for already-dispatched shipments.
Minimize sum(lots * (cost_usd_per_lot + carbon_price * kgCO2e_per_lot / 1000)).
Hard constraints: cumulative stock balances/minima, peak shared storage, source
availability, shared departure capacity and resource throughput, calendars/closures.
Operationally_authorized=False for every synthetic route: not for live dispatch.

## Classical reference and verification
reference_plan contains classical SciPy/HiGHS MILP optima, not quantum results.
Integer lots 0..3 per option/commodity; max 3 total across commodities per departure.
After solving, an independent chronological replay verifies peak storage, minimum
stocks, commodity identity, departure capacities and resource usage. Builds fail
unless every expected-feasible scenario is proven optimal and the negative test
is proven infeasible. Solver timing/performance is not a production benchmark.
Plans can differ under ties; compare feasibility and objective, not exact row order.
No practical savings claim: BASE is optimized cost, not the observed WFP process.
A real baseline requires an approved historical/manual plan on the same inputs.

## QUBO follow-on, not implemented
Encode integer lots and bounded inventory/slack as bits; penalize the same constraints.
Use the classical optimum and independent replay as ground truth. Evaluate penalty
scaling, logical bit count, embedding, feasibility and total solve cost. This pack
contains no Q matrix, no annealing run and no claim of quantum advantage.

## Files / reproducibility
manifest.json lists row counts and SHA-256 checksums. ZIP contains the same CSVs,
README and manifest as the loose files. Generator and solver live in the branch's
myproject/replenishment_pilot.py. scipy/numpy are existing repository dependencies.
To reproduce locally: python -m myproject.replenishment_pilot /tmp/pilot-csv
Use source code at the committed branch revision; no external data access required.
