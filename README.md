<img src="assets/banner.svg" width="100%" alt="Animated street grid with moving vehicles and charging stations">

# Mehdi Khaleghian, Ph.D.

**Postdoctoral Researcher, Center for Urban Informatics and Progress (CUIP), University of Tennessee at Chattanooga**

I develop machine learning methods for transportation and energy systems, with a focus on electric vehicle charging, traffic safety, and smart city infrastructure. I hold a Ph.D. in Computer Science from UTC and have more than five years of experience in applied machine learning research.

[LinkedIn](https://www.linkedin.com/in/mkhaleghian/) · [Email](mailto:mehdi-khaleghian@utc.edu)

## Research

<details>
<summary><b>Explore the research map</b></summary>

```mermaid
%%{init: {"themeVariables": {"fontFamily": "Arial, sans-serif"}}}%%
flowchart LR
    ML(["Machine<br/>learning"]) --> EV["EVs and<br/>energy"]
    ML --> TS["Traffic safety<br/>and mobility"]
    ML --> MI["Medical imaging"]
    EV --> A["TA-GNN<br/>forecasting"]
    EV --> B["Charging station<br/>placement"]
    EV --> C["EV load<br/>identification"]
    TS --> D["V2P pedestrian<br/>safety"]
    TS --> E["Accident<br/>severity"]
    TS --> F["Frazier Avenue<br/>Road Diet"]
    MI --> G["Carcinoma<br/>detection"]
```

</details>

**Electric vehicles and energy**
- **[TA-GNN](https://github.com/mkhaleghian/GNN):** graph neural network that forecasts demand at new EV charging stations with little or no history
- Charging station placement and utilization prediction using embedding vectors
- EV identification in low-sampling, non-intrusive load monitoring data

<a href="https://github.com/mkhaleghian/GNN"><img src="assets/ta-gnn.svg" width="100%" alt="Schematic of TA-GNN: a new charging station relies on neighboring stations first, then on its own history as it ages"></a>

<details>
<summary><b>See the TA-GNN architecture</b></summary>

```mermaid
%%{init: {"themeVariables": {"fontFamily": "Arial, sans-serif"}}}%%
flowchart LR
    X["Station data"] --> S["Spatial path:<br/>age-modulated<br/>attention"]
    X --> T["Temporal path:<br/>GRU encoder"]
    S --> G{"Age-gated<br/>fusion"}
    T --> G
    G --> P["Probability:<br/>any demand?"]
    G --> C["Count:<br/>how much?"]
    P --> O["Forecast"]
    C --> O
```

</details>

**Traffic safety and mobility**
- Vehicle-to-pedestrian (V2P) communication for real-time pedestrian safety interventions (DOT project)
- Road traffic accident severity prediction
- **[Frazier Avenue Road Diet](https://github.com/mkhaleghian/Frazier_Street_Diet_Project):** study of new traffic patterns on Frazier Avenue in Chattanooga
- **[SUMO skill for Claude Code](https://github.com/mkhaleghian/scientific-agent-skills#what-i-added-sumo-traffic-simulation):** instructions and scripts that help AI agents build, run, and compare traffic simulations, added to my copy of K-Dense's Scientific Agent Skills

<img src="assets/v2p.svg" width="100%" alt="Schematic of a vehicle warning a pedestrian, stopping, and continuing after the crossing">

<a href="https://github.com/mkhaleghian/Frazier_Street_Diet_Project"><img src="assets/road-diet.svg" width="100%" alt="Simulated traffic on Frazier Avenue under the current layout and the road diet"></a>

<details>
<summary><b>See the road diet simulation results</b></summary>

PM scenario, 4,850 vehicles, one simulation run per layout:

| Metric | Current | Road diet | Change |
|---|---|---|---|
| Mean queueing time (s) | 10.5 | 11.8 | +12% |
| Mean queue length (m) | 6.9 | 10.3 | +50% |
| Mean lane density (veh/km) | 5.6 | 7.6 | +36% |
| Mean edge speed (m/s) | 9.5 | 8.9 | -7% |

</details>

**Medical imaging**
- CNN models that detect invasive ductal carcinoma in whole slide images (92% accuracy)

## Technical skills

| Area | Tools |
|---|---|
| Languages | Python, SQL, C++, MATLAB, R |
| Machine learning | PyTorch, TensorFlow, Keras, scikit-learn |
| Data analysis | NumPy, pandas, SciPy |
| Visualization | Matplotlib, Seaborn, Tableau, Power BI |
