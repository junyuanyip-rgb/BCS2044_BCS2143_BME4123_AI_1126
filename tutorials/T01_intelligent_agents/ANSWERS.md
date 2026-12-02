# T01 · Answers

**Name: YIP JUN YUAN**
**Student ID: QIU-202507-008515**
**Course code: BCS2143**

## Question 1 · PEAS for the smart irrigation controller

| PEAS | Your answer (at least two items each) |
|---|---|
| **P**erformance measure | water conservation, energy & cost efficiency |
| **E**nvironment | flora, infrastructure |
| **A**ctuators | water pumps, user alerts |
| **S**ensors | weather sensors, water level sensors |

## Question 2 · Environment properties

| Property | Your choice | Reason (one line) |
|---|---|---|
| Fully or partially observable | Partially observable | Sensors and forecasts provide incomplete information about all gardens and future conditions. |
| Single or multi-agent | Single-agent | One irrigation controller manages the garden zones without competing or cooperating agents. |
| Deterministic or stochastic | Stochastic | Weather, rainfall, evaporation, and plant water uptake are uncertain. |
| Episodic or sequential | Sequential | Current watering decisions affect soil moisture and later decisions. |
| Static or dynamic | Dynamic | Soil moisture and weather conditions can change while the controller operates. |
| Discrete or continuous | Continuous | Soil moisture, weather, and time are continuous, even if valve actions are on/off. |

## Question 3 · Model-based agent

Paste the output of `check_model_based_agent.py`:

```
PASS  Dirty square is cleaned
PASS  Moves on while B is unknown
PASS  Cleans A, moves, finds B clean, stops
PASS  Starts in B, cleans both, stops

4 of 4 checks passed.
```

In one or two sentences: what does the internal state let this agent do that the simple reflex agent in T00 cannot?

The internal state allows the agent to remember the condition of both squares. Therefore, it can recognise when both squares are clean and stop moving, unlike the simple reflex agent in T00.

---

## AI use declaration

- [ ] I did not use any AI tool for this tutorial.
- [/] I used GitHub Copilot or another AI tool, as described below.

| Question | Tool | What I asked or accepted | What I changed or checked myself |
|---|---|---|---|
| | | | |
