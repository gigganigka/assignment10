# Assignment 10 decisions

## Student verification — confirmation recorded 2026-12-03

> I personally tested the game for Assignment 10. Everything works.

«Я лично проверил игру по заданию 10. Всё работает».

The project author confirmed this personal playtest. This current confirmation supersedes earlier preparation notes that gameplay testing was pending.

- 2026-11-12: Asked Codex to add three different enemies to Coinbound using the existing player, Health and IDamageable interfaces.
- 2026-11-12: Implemented separate Patroller, Shooter and Charger state machines; common perception and movement stay in EnemyBrain2D. Added red wind-ups, cooldowns and camera visibility guards.
- 2026-11-12: Source review found runtime-created enemy fields would be inconvenient to tune persistently. Added three EnemyTuning assets so changes can be saved outside Play Mode.
- 2026-11-12: Used a separate enemy_lab encounter before the original campaign, preserving the original player and camera. The student subsequently confirmed successful personal gameplay testing.
