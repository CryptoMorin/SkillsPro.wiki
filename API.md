SkillsPro API quite stable and easy to learn. Anyone with basic Java knowledge can use the API.\
The API will definitely change if needed without hesitation, so some plugins might break after API updates.

Currently, SkillsPro has no Maven repository. The best thing to do is to just import the JAR directly.\
Don't forget to add `SkillsPro` to your `plugin.yml` -> `softdepend`

All the objects have optimized `equals` and `hashCode` methods that can be used. You can figure out most of the things you're looking for just be following your IDE's auto completion. Take a look at some examples at the end of the page.\
90% of the API is thread-safe unless the method is dealing with bukkit related operations.

# Basics

#### Getting a player's data.
```java
Player player = ...;
SkilledPlayer info = SkilledPlayer.getSkilledPlayer(player);
```

#### Updating player stats
Updates a player stats such as their health, max energy and etc...
```java
HealthAndEnergyManager.updateStats(player);
```

#### Creating a new party
```java
Player leader = ...;
SkillsParty party = SkillsParty.createParty(leader, name);
```

#### PvP Checks
This will check if they are in the same party or are friends.
```
SkilledPlayer info1 = ...;
SkilledPlayer info2 = ...;
boolean friendly = info1.isFrendly(info2);
```

#### Getting a skills item
```java
ConfigurationSection section = SkillsPro.get().getConfig().getConfigurationSection("skills-items." + type);
if (section == null) return;

ItemStack item = XItemStack.deserialize(section);
item = ItemNBT.addSimpleTag(item, SkillItemManager.SKILL_ITEM, section.getString("skills-item-type"));
```

# Events

Name | Description
--- | ---
`SkillXPGainEvent` | Called when a player gets skills XP after killing.
`SkillSoulGainEvent` | Called when a player gets skills souls after killing.
`SkillLevelUpEvent` | Called when a player levels up after getting enough XP. `SkilledPlayer#levelUp`
`SkillToggleAbilityEvent` | Called when a player disables or enables an ability from `/skills improve` GUI.
`SkillEnergyChangeEvent` | Called when a player's energy changes.
`SkilLActiveStateChangeEvent` | Called when a player is ready to use an active skill.
`CustomHudChangeEvent` | Called when the ActionBar or Bossbar is updated.
`EidolonImbalanceChangeEvent` | Called when an Eidolon's energy is full and it's switching between light and dark form.

