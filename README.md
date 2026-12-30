<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/Jonas480185/Jonas480185/main/assets/profil-mobil.svg">
  <img src="https://raw.githubusercontent.com/Jonas480185/Jonas480185/main/assets/profil.svg" width="100%" alt="Jonas Lunkwitz · Building software with AI">
</picture>

**Information Systems student at the University of Münster** · [LinkedIn](https://www.linkedin.com/in/jonas-lunkwitz/)

### How I work

I define what to build and how it should work, then use AI coding agents to explore different approaches and implement features. A second agent reviews the changes against the original requirements. I decide which suggestions to keep.

- **At university** · I’m building a foundation in programming, data modeling and software engineering.
- **Current focus** · AI-assisted software development, automation and product design.
- **Learning through projects** · Weighing technical trade-offs, finding the root causes of bugs and refining features based on feedback.

### Atlas · Global trade in 3D

I built Atlas to trace shipping disruptions from port to factory. The simulation connects 209 ports and shows how a blocked route affects freight rates, delivery times and factory inventories.

In one simulation, the Suez Canal closes for six days. Global deliveries hit their lowest point **13 days after it reopens**.

**[Launch Atlas →](https://jonas480185.github.io/atlas/)** · [Source code](https://github.com/Jonas480185/atlas) · [Suez case study](https://github.com/Jonas480185/atlas/blob/main/docs/SUEZ.md)

<details>
<summary>How Atlas verifies delivery figures</summary>

The first version of *Goods arriving* counted shipments as they left port. A ship could spend an extra week at sea and the chart would show no delay.

Atlas now counts goods when they enter inventory at their destination. A [separate check](https://github.com/Jonas480185/atlas/blob/main/scripts/suez.ts) reconstructs arrivals from inventory changes, consumption and domestic deliveries across 360 simulated days.

</details>

### Other projects

**[Semester Cockpit](https://github.com/Jonas480185/semester-cockpit)**  
A study planner I use to organize coursework and track my progress. Through [MCP](https://github.com/Jonas480185/semester-cockpit/blob/main/docs/heute-und-fachchats.md), my AI tutors can read course materials, record feedback and pick up where we left off in a new chat.

**[Menta](https://github.com/Jonas480185/menta)**  
A nutrition tracker that accepts barcode scans and meal descriptions in German. I chose a [rule-based parser](https://github.com/Jonas480185/menta/blob/main/docs/entscheidungen/0005-texteingabe-ohne-llm.md) to extract foods and portions from text without sending meal data to an external AI service.
