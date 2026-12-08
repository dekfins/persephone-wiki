---
{"dg-publish":true,"permalink":"/house-rules/on-propulsion-and-fuel/","dg-note-properties":{}}
---

Spacecraft use propulsion engines to travel between destinations in the Solar System. An engine determines how quickly a ship travels, what fuel it requires, and how much power and mass its propulsion system occupies.

Interplanetary travel uses a simplified burn-and-coast model. Ships perform regulated acceleration and deceleration burns, then spend most of the journey coasting. Thrust determines the velocity achieved during those burns, while fuel economy determines how much propellant the burns consume.

Travel is measured in days and divided into travel segments. A standard segment represents five days of travel and provides an opportunity for encounters, crew roleplay, ship maintenance and other activities. The GM may use shorter segments when greater detail is needed.

----
#### 1. Engine Statistics
Every propulsion system has the following statistics:

| Statistic      | Description                                                             |
| -------------- | ----------------------------------------------------------------------- |
| **Base Cost**  | Credit cost to purchase the engine.                                     |
| **Fuel Dice**  | The die or dice rolled to determine the fuel consumed during each burn. |
| **Thrust Die** | The die rolled for each Route Point to determine travel time.           |
| **Power**      | Power requirements of the engine.                                       |
| **Mass**       | How much of the ship's available mass capacity the engine occupies.     |
| **Fuel**       | The propellant required to operate the engine.                          |
| **Class**      | The ship classes capable of mounting the engine.                        |

**Thrust Ratings**
Thrust Dice represent the velocity an engine can reach during the standardized acceleration burns. The acceleration ratings below are descriptive, and are for roleplay flavor or gravity-related mechanics should they come.

| Rating    | Acceleration | Thrust Die |
| :-------- | :----------- | :--------- |
| Sluggish  | 0.1g         | 1d8+2      |
| Slow      | 0.25g        | 1d6+1      |
| Steady    | 0.5g         | 1d4        |
| Scorching | 1g           | 1d4-1      |

---
#### 2. Routes and Travel Time
**Route Points**
The Solar System route map uses weighted connections between destinations. To find the distance between two planets, add the weights of each connection along the chosen route. Each unit distance represents one Thrust Die rolled for the journey.

| Connection            | Distance |
| :-------------------- | :------- |
| Earth-Mars            | 1        |
| Mars-Asteroid Belt    | 1        |
| Asteroid Belt-Jupiter | 2        |
| Jupiter-Saturn        | 2        |


For example, Earth to Saturn has a distance of 6: Earth-Mars (1), Mars-Belt (1), Belt-Jupiter (2), and Jupiter-Saturn (2). 

**Travel Roll**
Roll the engine's Thrust Die once for each unit distance. Add the results together to determine the Thrust Roll.

**Planetary Alignment**
The relative positions of the origin and destination affect the journey's trajectory. Alignment changes the travel time:

| Alignment       | Effect                                                            |
| --------------- | ----------------------------------------------------------------- |
| **Favorable**   | Roll the entire Thrust Dice pool twice and keep the lower total.  |
| **Neutral**     | Roll the Thrust Dice pool once.                                   |
| **Unfavorable** | Roll the entire Thrust Dice pool twice and keep the higher total. |

![Pasted image 20261208002056.png](/img/user/Pasted%20image%2020261208002056.png)

**Burn Profiles**
Before departure, the crew selects a Burn Profile. This determines the duration of the acceleration and deceleration burns, trading fuel consumption against travel time.

| Burn Profile | Travel Modifier | Fuel Dice rolled |
| :----------- | :-------------- | :--------------- |
| **Sip**      | +2 days         | 1                |
| **Swig**     | 0 days          | 2                |
| **Chug**     | −2 days         | 3                |

- **Sip:** Shorter burns conserve fuel but leave the ship with a lower cruising velocity, increasing travel time.
- **Swig:** The standard operating profile, balancing burn duration and fuel consumption.
- **Chug:** Extended burns establish a higher cruising velocity and reduce travel time, at the cost of additional fuel.

Examples:
- **Ion, Sip:** Roll 1d8 Argon.
- **Fission M2, Swig:** Roll 2d4 Fissionables and 2d6 Hydrogen.
- **AM Mk1, Chug:** Roll 3d4 Deuterium-Helium-3. The antimatter catalyst is a prerequisite and is not consumed.
- **AM Mk2, Swig:** Consume 2 units of Antimatter and 2 units of Hydrogen.

Travel time in days is calculated as:
**Travel Days = max(1, Thrust Roll + Travel Modifier) + Coast Penalty**
The Coast Penalty is zero when the ship has enough fuel to complete its planned burns.

**Fuel Quality**
Fuel may be purchased in different quality grades. Apply the quality bonus to the total rolled for that fuel type, reducing the fuel consumed:

| Fuel Quality | Consumption Bonus |
| :----------- | :---------------- |
| Standard     | +0                |
| Refined      | +1                |
| Premium      | +2                |

Subtract the applicable bonus from the rolled fuel total. Fuel consumption cannot be reduced below one unit per fuel type. Fuel quality does not alter travel time.

---
#### 3. Fuel Shortages and Coasting
A ship that does not carry enough fuel to complete its planned burns can still continue its journey, but it must shorten its burns and spend more time coasting. This increases the journey's total duration.

To determine the Coast Penalty, compare the ideal fuel requirement with the fuel carried for each required fuel type:

**Fuel Shortage = Ideal Fuel Requirement - Fuel Onboard**

If the ship has enough of every required fuel type, there is no Coast Penalty. If it is short, determine the missing units for each fuel type and add those shortages together. For every missing fuel unit, roll one additional d8. Add all the additional d8 results together to determine the Coast Penalty.

The ship consumes the fuel it has available. For a multi-fuel engine, pick the fuel type that has the most fuel shortage.

**Example:** A journey requires 2d8 units of argon. If the roll requires 9 units but the ship carries only 7, it is short by 2 units. Roll 2d8 and add the result to the Travel Days calculation.


---
#### 4. Travel Segments
Divide the final travel time by the segment length to determine the number of travel segments.

**Segments = Actual Days / Segment Length**

rounded up to the next whole segment. A partial final segment still counts as an opportunity for an encounter, roleplay or maintenance. 

---
#### 5. Course Corrections
During the coasting phase, the crew may detect a signal or other point of interest and choose to alter its trajectory to investigate.

For a signal interception, roll 5d10 and add the results. This determines the additional fuel percentage required to align the ship's trajectory and investigate the source.

**Additional Fuel = round up (Ideal Fuel Requirement × 5d10 result / 100)**

Use the Ideal Fuel Requirement after applying any fuel-quality bonus and before checking available fuel. For engines requiring multiple fuels, calculate the additional amount separately for each fuel type. If the ship cannot carry the additional fuel, resolve the resulting shortage using the normal Coasting rules. A major diversion to a different destination may require the GM to calculate a new route.

---
#### 6. About Fuel
**Fuel Storage**
Every ship has 5 units of integrated fuel capacity. Each additional Fuel Bunker adds another 5 units. A tank or bunker stores one fuel type; ships carrying multiple types of propellant must have separate storage for each. The available capacity for each fuel type is tracked separately.

Specialised storage is required for certain fuels:
- **Cryofuel Bunker:** A specialized 5-unit Fuel Bunker for Hydrogen that prevents boil-off. It is also required for long-term storage of Nuclear Saltwater.
- **Fissionables Tank:** Stores up to 5 units of Fissionable Particles.
- **Antimatter Bottle:** Contains 5 units of Antimatter. Each bottle requires an additional 2# Power and 1# Mass. The AM Mk1 engine requires one nonempty bottle as a reusable catalyst; the AM Mk2 requires bottles to store its consumable Antimatter supply.

**Fuel Scoops**
Ships fitted with Fuel Scoops can collect Argon and Hydrogen from suitable planetary or gas-giant atmospheres, following the Fuel Scoop rules in the SWN equipment rules. Hydrogen can therefore be gathered rather than purchased, provided the ship has the appropriate equipment and access to a suitable atmosphere.

---
#### 7. Fuel Prices
Fuel is purchased by the unit. Prices are multiplied according to the ship's class.

| Fuel                  | Base Cost/Unit (CR) |
| --------------------- | ------------------- |
| Argon                 | 25*                 |
| Hydrogen              | 100*                |
| Nuclear Saltwater     | 150*                |
| Deuterium–Helium-3    | 250*                |
| Fissionable Particles | Not sold            |
| Antimatter            | Not sold            |

\* Credit costs are multiplied by 10 for frigate-class hulls, 25 for cruisers, and 100 for capital-class hulls

\** Fissionable particles and antimatter are not available through ordinary commercial sales. They must be obtained through missions, faction rewards, favors or other special arrangements. Nuclear Saltwater is restricted to limited suppliers and black-market outlets.

---
#### 8. Propulsion Catalog
**Chemical and Atmospheric Engines**

| Engine          | Base Cost | Fuel Cost (Fixed)                                               | Thrust Die | Power | Mass | Fuel         | Class   |
| :-------------- | :-------- | :-------------------------------------------------------------- | :--------- | :---- | :--- | :----------- | :------ |
| SABRE Mk22      | 20k       | Cream 1, Brown 2, Big Black 3                                   | Special    | 0     | 1#   | Skimmer fuel | Skimmer |
| Methalox Rocket | 2k*       | 1 per atmospheric surface hop; 2 to reach orbit from atmosphere | Special    | 0     | 1#   | Methalox     | Light   |

**Electric Engines**

| Engine                      | Base Cost | Fuel Dice | Thrust Die | Power | Mass | Fuel              | Class |
| :-------------------------- | :-------- | :-------- | :--------- | :---- | :--- | :---------------- | :---- |
| "Cockroach" Ion Cluster     | 5k*       | 1d8       | 1d8+2      | 1#    | 1#   | Argon             | Light |
| "Hummingbird" Plasma Engine | 15k*      | 1d6       | 1d6+1      | 2#    | 1#   | Argon or Hydrogen | Light |

**Fission Engines**

| Engine                               | Base Cost | Fuel Dice                                                     | Thrust Die               | Power | Mass | Fuel                             | Class  |
| :----------------------------------- | :-------- | :------------------------------------------------------------ | :----------------------- | :---- | :--- | :------------------------------- | :----- |
| "Hellspawn" Nuclear Saltwater Rocket | 10k*      | 1d12                                                          | 1d4-1                    | 1#    | 2#   | Nuclear Saltwater                | Medium |
| "Ember" Fission Fragment             | 40k*      | 1d4 Fissionables (M1) or 1d4 Fissionables + 1d6 Hydrogen (M2) | 1d8+2 (M1) or 1d6+1 (M2) | 1#    | 2#   | Fissionable Particles + Hydrogen | Medium |

\* The Hellspawn Nuclear Saltwater Rocket is prohibited throughout the Solar System. Its exhaust is considered environmentally hazardous and leaves a distinctive, visible trail whenever the engine is fired. Operating an NSWR-equipped ship attracts increased attention from DAVE patrols and inspectors. Nuclear saltwater fuel is restricted to limited suppliers and black-market outlets. Possession and operation can lead to legal consequences.

**Fusion Engines**

| Engine                         | Base Cost | Fuel Dice | Thrust Die | Power | Mass | Fuel               | Class  |
| :----------------------------- | :-------- | :-------- | :--------- | :---- | :--- | :----------------- | :----- |
| "Old Faithful" Tokamak         | 60k*      | 1d6       | 1d4        | 2#    | 2#   | Deuterium–Helium-3 | Medium |
| "Starburst" Axial Flow Z-Pinch | 120k*     | 1d4       | 1d4-1      | 3#    | 4#   | Deuterium–Helium-3 | Heavy  |

**Antimatter Engines**

| Engine                            | Base Cost | Fuel Dice                 | Thrust Die | Power | Mass | Fuel                                            | Class  |
| :-------------------------------- | :-------- | :------------------------ | :--------- | :---- | :--- | :---------------------------------------------- | :----- |
| "Firefly" Antimatter Engine Mk1   | 80k*      | 1d4                       | 1d4        | 2#    | 2#   | Antimatter (catalyst only) + Deuterium–Helium-3 | Medium |
| "Paperclip" Antimatter Engine Mk2 | Not sold  | 1 Antimatter + 1 Hydrogen | 1d4-1      | 4#    | 4#   | Antimatter + Hydrogen                           | Heavy  |

\* The Firefly uses a nonempty antimatter bottle as a reusable catalyst. It is not consumed during normal operation.

---
#### 9. Example Calculations
1. The party has a ship with an Ember engine, 4 units of fissionables and 7 units of hydrogen, both of which are standard quality. Sable the pilot wants to chart a course from Mars to Jupiter. As the ship still has hydrogen reserves, she chooses to run the engine on afterburner mode (mode 2), and pulls the throttle to the "Sip" position to save on fissionables.
   To determine how much fuel the journey takes, she rolls the Fuel Dice based on the burn profile chosen. Since she chose Sip and mode 2, she rolls 1d4 on fissionables and 1d6 on hydrogen. Her results are 2 and 3 respectively, which means the journey will cost **2 units of fissionables and 3 units of hydrogen**. 
   To determine how long the journey takes, she first finds the distance between Mars and Jupiter, which is 3. Then, she checks the planetary alignment. Since the alignment between the two planets is favorable, she rolls the Thrust dice pool, which is 3d6+3, twice. Her results are 13 and 11, so she takes the lower one. However, she chose the Sip modifier to conserve fuel, which means she has to add 2 days to the travel time, which brings her total travel time to **13 days** total. The ship has enough fuel for the trip, hence they do not incur a Coast penalty.

2. Flavius and his crew of space corsairs have a ship with a nuclear saltwater engine. It's parked on Ceres and they want to go to Earth. He pulls the throttle to the "Swig" position.
   To determine how much fuel the journey takes, he rolls the Fuel Dice based on the burn profile chosen. Since he chose Swig, he rolls 2d12. His result is 17, which means the journey would cost 17 units of nuclear saltwater. 
   To determine how long the journey takes, he first finds the distance between Ceres and Earth, which is 2. Then, he checks the planetary alignment. Since the alignment between the two planets is neutral, he rolls the Thrust dice pool, 2d4-2, once, getting a result of 2. The ship only has 15 units of fuel in its reserves, so he incurs a Coast penalty. However, the ship is stocked with premium fuel, which reduces the fuel consumed to 16, hence he only has to roll a 1d8 instead of a 2d8. He gets a 4, which brings his total travel time to **6 days**.