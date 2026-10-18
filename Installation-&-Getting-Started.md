1.Installation
Place the mod JAR into the mods/ folder on both the server and client (requires Forge 47.x for 1.20.1).
(The wheel interface, aiming preview, designator item, beam/supply crate rendering are client-side features, so clients must have the mod too.)
Start the server. On first launch, the config file will be auto-generated at:
config/commander_system.json​ (fully commented in Chinese).
An admin can use /commander grant <player> to appoint an initial commander, or let players start a vote (see next chapter).
The commander presses V to open the wheel and begin using skills.

2 Minimal Player Flow
Join a team (admin adds you: /team join red <playername>)
   ↓
/commander vote start          ← Initiate a campaign to become your team's commander
   ↓
Teammates /commander vote yes or no  ← Only visible and votable by your own team members
   ↓
When time runs out, if yes > no → you are elected
   ↓
Press V to open the skill wheel and use skills