Mob Optimisation is a lightweight Spigot/Paper plugin designed to restore natural mob behaviours even when their AI has been disabled by other optimisation plugins.

Many servers disable mob AI to reduce lag — but this also prevents essential vanilla mechanics from working. This plugin brings those mechanics back without re‑enabling full AI, allowing your server to stay optimised while still feeling alive and functional.


When AI is disabled, many mobs stop performing their natural “restock” actions.
Mob Optimisation restores these behaviours safely and efficiently:

Sheep:
Regrow wool after being sheared

Villagers:
Restock trades

Bees:
Produce honey and refill their "home" beehive.


Each behaviour is handled by a low‑impact scheduled task, not by re‑enabling AI.

The plugin includes a simple but powerful configuration file that lets you control:

Which mob types have restocking enabled:

<img width="210" height="87" alt="Screenshot 2025-12-30 at 00 17 53" src="https://github.com/user-attachments/assets/86bf9219-6ef1-450e-8d0a-8221ea2f1901" />

How often each mob type restocks (in seconds):

<img width="175" height="86" alt="Screenshot 2025-12-30 at 00 17 59" src="https://github.com/user-attachments/assets/a7c9b6cf-c254-41d7-bf31-82c87bfb5dcf" />

A per‑mob delay offset so cycles don’t all fire at once (in seconds):

<img width="144" height="89" alt="Screenshot 2025-12-30 at 00 18 06" src="https://github.com/user-attachments/assets/47156a2e-0ef4-4acc-9b5d-d7c1405f834e" />

Mob Optimisation works alongside:

Paper’s built‑in AI toggles

Purpur’s AI‑freezing features

Plugins that disable AI (e.g., FarmControl)

Any plugin that prevents mob movement or pathfinding

No conflicts, no overrides. Just restored behaviour.
