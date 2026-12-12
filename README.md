# Vanilla Ranching Expanded - Corgis Herd

A compatibility mod for **RimWorld 1.7** that lets more dogs learn **Herd** in [Vanilla Ranching Expanded](https://github.com/Vanilla-Expanded/VanillaRanchingExpanded).

Enable **Herd** in the dog's Training tab. Your handlers still need to teach the prerequisites and complete the training.

## Requirements

- RimWorld 1.7
- [Vanilla Ranching Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=3850550231) (and its dependencies)
- Any of the animal mods below, if you want their dogs to herd. They're all optional.

## Supported dogs

The patch covers 26 animal definitions across 15 optional mods. Different mods sometimes add the same breed.

| Animal mod | Dogs |
| --- | --- |
| [Vanilla Animals Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=2871933948) | Corgi, German Shepherd, Rottweiler, Poodle |
| [Stray Dogs (rescued)](https://steamcommunity.com/sharedfiles/filedetails/?id=3549460027) | Border Collie, Collie, Old English Sheepdog, Welsh Corgi, Swedish Vallhund, Standard Poodle, Bernese Mountain Dog, Schnauzer |
| [Erin's Fluffy Fauna](https://steamcommunity.com/sharedfiles/filedetails/?id=3521909777) | Corgi |
| [Border Collies](https://steamcommunity.com/sharedfiles/filedetails/?id=2261957667) | Border Collie |
| [German Shepherd](https://steamcommunity.com/sharedfiles/filedetails/?id=1205488606) | German Shepherd |
| [Ann's Belgian Malinois](https://steamcommunity.com/sharedfiles/filedetails/?id=3058371446) | Belgian Malinois |
| [Sheepdog - Border Collie Herding Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=3698590419) | Border Collie |
| [Swedish Vallhunds](https://steamcommunity.com/sharedfiles/filedetails/?id=2843729842) | Swedish Vallhund |
| [Medieval Total Rim: Animals](https://steamcommunity.com/sharedfiles/filedetails/?id=3806262056) | Anatolian Shepherd, Pyrenean Mountain Dog |
| [Mythic Ages: Megafauna Bestiary](https://steamcommunity.com/sharedfiles/filedetails/?id=3537788184) | Manehound |
| [Weaponized Husbandry](https://steamcommunity.com/sharedfiles/filedetails/?id=3253730985) or [standalone Rimshepherd](https://steamcommunity.com/sharedfiles/filedetails/?id=2180925015) | Rimshepherd |
| [Grimstone Beasts](https://steamcommunity.com/sharedfiles/filedetails/?id=3535302121) | Sheepdog |
| [Vanilla Genetics Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=2801160906) | Dogman, Mechawolf |
| [HC Animal Continued](https://steamcommunity.com/sharedfiles/filedetails/?id=3238206164) | Samoyed |

The Anatolian Shepherd, Pyrenean Mountain Dog, and Manehound are flock guardians. I included them so colonies can train their livestock guardians to move the flock too.

**Choose one Rimshepherd mod.** Weaponized Husbandry and standalone Rimshepherd define the same animal. Enabling both can cause duplicate definitions.

Weaponized Husbandry lists support through RimWorld 1.6. On 1.7.5028, its Rimshepherd spawned and learned Herd. RimWorld also reported five obsolete `wildness` fields in Weaponized Husbandry, even with Corgis Herd disabled.

Vanilla Ranching Expanded's own Collie already supports Herd and doesn't need a patch.

## Installation

1. Download this repository as a ZIP and extract it into your RimWorld `Mods` folder. The extracted mod folder should contain `About` and `Patches`.
2. Enable **Vanilla Ranching Expanded**, its dependencies, the animal mods you use, and **Vanilla Ranching Expanded - Corgis Herd**.
3. Sort your mod list. The patch declares that it should load after Vanilla Ranching Expanded and any supported animal mods you have enabled.

## Notes

I chose dogs based on their herding history or potential, rather than simply including every canine. Dogman and Mechawolf are deliberate fictional exceptions; I included Mechawolf because a mechanical canine could plausibly be programmed to herd livestock.

The XML patches add the `VRE_Herd` eligibility tag only when the animal exists and doesn't already have it.

The mod icon uses the front-facing corgi artwork from [Vanilla Animals Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=2871933948), with permission.

For exact `ThingDef` names and inclusion decisions, see [BREED_DECISIONS.csv](BREED_DECISIONS.csv).
