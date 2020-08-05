Each player can have a **skill (class)** and each skill can have multiple **abilities (improvement)**. There are 2 types of abilities **passive** and **active** and there are 2 types of active abilities; **instant** and **non-instant**.

Players can choose a skill from the (/skill select)[LINK] GUI. To start using an ability, you need to unlock and upgrade it. You'll have level up in order to unlock some abilities. To upgrade an ability, go to (/skills improve)[LINK] GUI.\
By default, your XP, stats and level are separated for different skills.

### XP
Skills XP is completely separated from Vanilla XP and can be gained by killing mobs. You can configure how much XP each mob will give based on different conditions in `config.yml` -> `xp` section. You'll also lose some XP when you die. Skills XP is mainly used for leveling up. Your XP is synced with the bossbar and vanilla XP by default and shown in the actionbar. You can change all the behaviour in config.yml

### Souls
Souls are skills currency. You can get souls from killing mobs. By default, killing anything will give you one soul. You can configure how much souls each mob will give based on different conditions in `config.yml` -> `souls` section. You'll also lose a few souls when you die.\
Souls are mainly used for upgrades such as (/skills improve)[LINK] and (/skills mastery)[LINK]

### Stats
Stats are basically variables used in ability equations to make them stronger. You can upgrade your stats in [/skills stats](LINK) GUI. If an ability's equation depends on a specific stat, the number for that equation is colored based on the stat color (which can be found in `config.yml` -> `stats` section) in the (/skills improve)[LINK] GUI. If an ability depends on multiple stat types, the color is the first stat that can be found in the equation.

### Abilities
