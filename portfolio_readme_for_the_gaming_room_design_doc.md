# Vanessa Ramirez — Computer Science Portfolio

## Featured Artifact: *Draw It or Lose It* Software Design Document (The Gaming Room)

### Client & Software Requirements Summary

My client for this project, **The Gaming Room**, wanted to expand **Draw It or Lose It**—an Android multiplayer guessing game inspired by *Win, Lose or Draw*—into a multi-platform web application playable across Windows, macOS, Linux, iOS, and Android browsers. The design needed to support real-time 60-second rounds (with progressive 30-second drawing reveals and 15-second steal windows), scale to thousands of concurrent players, enforce server-side authority and role-based security, and manage unique games, teams, and players cleanly.

### What I Did Particularly Well

I organized the domain model and architectural trade-offs clearly so both technical teammates and stakeholders could follow how the system fits together. Breaking down the `Entity` base class, `GameService` Singleton coordination, and the comparison across desktop, server, and mobile platforms helped keep the design focused on real constraints.

### How the Design Document Helped When Developing the Code

Mapping out the class structure, unique ID handling, and edge cases ahead of time reduced guesswork during implementation. Having clear responsibilities defined in the design made it easier to write modular code and verify expected behavior without improvising structure mid-build.

### One Part I Would Revise

If I revised one section, I would expand the deployment topology diagram and add concrete performance/load targets (such as WebSocket concurrency benchmarks, caching/session failover details, and specific threat-modeling scenarios) to make the operational plan even more actionable.

### Interpreting & Implementing User Needs

I translated player and business needs into requirements like responsive browser play, server-synchronized timers, and reliable session/game state management. Prioritizing user needs is essential because even well-engineered software misses the mark if it creates friction, lag, or confusion for the people using it.

### Approach to Software Design & Future Strategies

I approached the design by starting with client requirements and constraints, modeling core entities and interactions, evaluating platform trade-offs, and recommending practical system architecture choices. Going forward, I will continue using requirements-first planning, clear diagrams, early edge-case checks, and iterative feedback on new projects.