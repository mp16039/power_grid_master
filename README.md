# Power Grid Master

Power Grid Master is a browser-based real-time strategy game about running a regional electricity grid. The player builds power plants, lays transmission lines and sends utility vehicles out to construct and maintain infrastructure. The goal is to keep a ring of settlements powered and growing, and in competitive mode to win control of them away from two power companies (Automata players).

The whole game is a single HTML file with no dependencies. All terrain, buildings and vehicles are drawn procedurally on an HTML5 canvas.

![Home screen](screenshots/home-screen.png)

## Running the Game

Open `power_grid_master.html` in any modern desktop browser. No build step or server is needed.

## Game Modes

| Mode | Description |
|---|---|
| Solo Sandbox | A single-player game focused on growing the region while handling rising demand and severe weather. |
| Competitive AI | The player competes against Volt Corp and Helios Power for control of 11 or more settlements. |

Each mode has two victory conditions to choose from.

| Mode | Victory Condition | Goal |
|---|---|---|
| Solo | Metropolis Equilibrium | Reach 2,200 regional population with at most 2 abandoned towns. |
| Solo | Reclamation Gauntlet | Revive every starting ghost town and keep at least 10 towns active. |
| Competitive | Market Dominance | Reach a $6,500 treasury or bankrupt both rivals. |
| Competitive | Hostile Buyout | Hold more than 60% control over 6 active settlements at once. |

The home screen also sets the market payout rate, starting game speed, day and night cycle, the penalty for abandoned towns and whether weather events are enabled.

## How a Match Plays

### Setup

The match opens on a hex map with the System Operator (ISO) Hub at the centre and 11 to 12 settlements arranged in inner, middle and outer rings. The player places one starting power plant within 6 tiles of the hub. This first build is placed instantly and the clock starts once it is down.

![Setup phase](screenshots/setup-phase.png)

### Building and Logistics

Every structure after the first is built by a vehicle. Vehicles leave from the ISO Hub or from any substation the player owns, travel to the target tile and deliver materials before the structure assembles. A vehicle must be fully charged to leave, and each tier can only travel a limited number of tiles. Building substations further out is the way to reach the outer settlements.

| Vehicle | Cost | Range | Fuel Charging Boosted By |
|---|---|---|---|
| T1 Scout Rig | $150 | 5 tiles | Gas plants |
| T2 Heavy Hauler | $300 | 10 tiles | Geothermal plants and batteries |
| T3 Quantum Rig | $550 | 18 tiles | Nuclear plants |

The depot holds up to 4 vehicles, which can be bought, upgraded or sold from the panel in the bottom right.

![Placing a wind turbine during a storm, with vehicle range shown](screenshots/build-range-storm.png)

### Power Plants and Infrastructure

| Structure | Cost | Output | Notes |
|---|---|---|---|
| Solar Farm | $100 | 30 kW | Offline at night and reduced in storms |
| Wind Turbine | $180 | 50 kW | Produces 50% to 65% more in storms |
| Gas Plant | $600 | 70 kW | Needs refuelling by vehicle |
| Geothermal Plant | $700 | 120 kW | Must be built on a probed geothermal vent |
| Nuclear Plant | $1,200 | 300 kW | Must be built on a probed uranium deposit |
| Battery Bank | $400 | 60 kW | Stores 300 kWh and discharges when supply falls short |
| Substation | $200 | None | Acts as a forward vehicle depot and uses 12 kW |
| Standard Line | $50 per tile | 60 kW capacity | Higher loss over distance |
| High-Voltage Line | $120 per tile | 250 kW capacity | Lower loss over distance |

Plants can be upgraded to level 3 for 50% more output per level. Plants built next to a town reduce its growth when it is short of power.

### Power Flow and the Economy

Each connected network supplies its own towns first. Any surplus on a network that links to the ISO Hub is pooled and sent to towns elsewhere that are short of power, with a 5% tariff added for each tile of distance from the hub. Players earn money for the power they deliver, scaled by their tariff and their share of influence in each town. Line efficiency drops with length and is shown by cable colour, from blue to red.

![Mid-game grid at night](screenshots/gameplay.png)

### Settlements and Territory

Settlements grow from Outpost to Town to City while they receive at least 80% of the power they need. A fully grown City can found a new outpost next to it. Towns that stay short of power lose population and eventually become ghost towns, which can be brought back with a Revitalize rig ($250) or an Emergency Revival ($1,000).

Each town has an influence ring split between the player, the rivals and neutral. Supplying power at a lower tariff, and running Promotion Campaigns ($150), grows a company's share. Holding more than 60% raises that company's flag over the town and pays a $4 dividend every tick. Clicking any town opens an inspector with its population, power and influence.

![Settlement inspector](screenshots/settlement-inspector.png)

### Day, Night and Weather

A full day and night cycle lasts 120 seconds. Night switches off solar output and raises demand by 20%, although solar keeps 20% output on the first night. As population and play time grow, weather events become more frequent and more severe.

| Event | Effect |
|---|---|
| Storm and Severe Storm | Wind output rises and solar output falls |
| Heatwave | Line efficiency falls to 75% and demand rises |
| Solar Storm | Line capacity falls by 35% |
| Peak Load Surge | Demand rises by 35% and payouts are 1.85 times higher |

### Rival AI

In competitive mode the two AI companies follow the same rules as the player. They start with the same $1,200 and one T1 rig, use the same vehicle range limits, must probe tiles before building geothermal or nuclear plants, and adjust their tariffs in response to the player. Players can also send a vehicle to raid fuel from a rival's gas plant.

## Controls

| Input | Action |
|---|---|
| Left click | Select or inspect a structure, or use the active tool |
| Left drag or right drag | Pan the camera |
| Mouse wheel | Zoom |
| Space | Pause and resume |
| Esc | Cancel the active tool and close panels |

## End of Match

A match ends when the chosen victory condition is met or when every settlement has been abandoned. If the Instant Defeat rule is selected, losing any single town ends the match. The final screen shows a scoreboard for each company.

![Victory screen](screenshots/victory.png)
