Cobalt is capable of loading new sprites from your mod, as well as replacing the ones already in the game.

> [!WARNING]
> Files must be located in `/patches/icon/` (or `/patches/ui/` for UI elements) in the sub-directory matching the sprite type.  
> Files must be in PNG format.  
> Files must use the same name as the sprites inside of the game's SpriteAtlas (eg. `001Lueur_602DragonKing_Sword.png`).  
> Files must respect the dimensions listed below.

If you want to acquire the existing sprites, you'll need to extract them with the AssetStudioGUI listed in [Resources and tools](https://github.com/DivineDragonFanClub/Lythos/wiki/Resources-and-tools).

## Sprite types

| Type | Size (px) | Location | Description |
|---|---|---|---|
| Job | 48x48 | `patches/icon/job/` | Pixel sprites of units displayed in various places of the UI, picked based on the unit, class and weapon. See [Job sprites](#job-sprites) below |
| Item | 64x64 | `patches/icon/item/` | Item icons |
| Skill | 56x56 | `patches/icon/skill/` | Skill icons. See [Skill sprites](#skill-sprites) below |
| Facethumb (Unit) | 188x74 | `patches/icon/facethumb/unit/` | Unit thumbnail shown in sorties |
| Facethumb (Emblem) | 188x74 | `patches/icon/facethumb/emblem/` | Emblem thumbnail shown in sorties |
| Facethumb (Bond) | 188x74 | `patches/icon/facethumb/bond/` | Bond Ring character thumbnail shown in sorties |
| Bond Ring Face | 300x300 | `patches/icon/face/` | Bond Ring picture shown in the ring menus |
| Godface | 388x388 | `patches/icon/emblem/godface/` | Emblem faces for the Ring Reference menu |
| Godring | 74x74 | `patches/icon/emblem/godring/` | Emblem Ring icons shown in menus |
| Godsymbol | 72x72 | `patches/icon/emblem/godsymbol/` | Emblem symbols shown in places like the Smithy. Supports hex colors from a `.txt` file with the same name |
| Mapstatus | 48x48 | `patches/icon/mapstatus/` | Various icons displayed on the battle map. See [Map status sprites](#map-status-sprites) below |
| Mapstatus (Godface) | 64x64 | `patches/icon/mapstatus/` | Emblem faces for the Engage gauge on the map |
| InfoThumb (Gmap) | 468x256 | `patches/ui/gmap/infothumb/` | Chapter thumbnail on the world map |

## Job sprites

Job sprites are named based on the unit, job and weapon they're holding, such as `UnitIconID_ClassIconID_WeaponIconID.png`. For example, `001Lueur_602DragonKing_Sword.png` is Alear as a Divine Dragon holding a sword.

If a sprite is not found for a specific combo, Cobalt will first look for `UnitIconID_UnitIconID.png` (unequipped) before falling back to the default black silhouette.  
This lets you make a single sprite for a custom unit so that you don't have to make variants for every class and weapon. Example: `068Lueur_068Lueur.png`.

> [!CAUTION]
> Do **not** use transparency on the character's sprite. Transparent pixels will display as solid white.  

### Icon IDs

<details><summary>Characters</summary>

`001Lueur`, `002Lueur`, `049Il`, `051Lueur`, `052Lueur`, `099El`, `100Alfred`, `101Boucheron`, `102Louis`, `103Jean`, `150Celine`, `151Eve`, `152Etie`, `153Chloe`, `200Diamand`, `201Staluke`, `202Morion`, `203Umber`, `250Jade`, `251Lapis`, `252Citrinica`, `253Yunaka`, `254Saphir`, `300Hyacinth`, `301Zelkova`, `302Kagetsu`, `303Rosado`, `304Linden`, `350Ivy`, `351Hortensia`, `352Goldmary`, `400Fogato`, `400FogatoH`, `401Pandoro`, `402Bonet`, `403Seadas`, `450Misutira`, `451Sfoglia`, `452Merin`, `453Panetone`, `500Vandre`, `501Clan`, `502Mauve`, `503Gregory`, `503Gris`, `504Sombre`, `510Hector`, `511Senerio`, `512Chrom`, `513Robin`, `514Dimitri`, `515Claude`, `530Marth`, `531Siglud`, `532Leaf`, `533Roy`, `534Ike`, `535Byleth`, `550Fram`, `551Veyre`, `552Anna`, `553Selestia`, `553Sepia`, `554Madeline`, `554Marron`, `555Lumiere`, `556Veyre`, `560Tiki`, `561Camilla`, `562Veronica`, `563Edelgard`, `580Celica`, `581Lin`, `582Eirik`, `583Micaiah`, `584Lucina`, `585Kamui`, `702Morph`, `702MorphG`, `702MorphLC`, `702MorphS`, `706MorphDragon`, `710Sombre`, `713Phantom`, `715PhantomDragon`, `800SoldierMB`, `800SoldierMG`, `800SoldierMN`, `800SoldierMR`, `800SoldierMY`, `800VillagerMB`, `800VillagerMY`, `807Boss`, `808Boss`, `809Boss`, `810Boss`, `811Boss`, `812Boss`, `850SoldierFB`, `850SoldierFG`, `850SoldierFN`, `850SoldierFR`, `850SoldierFY`, `850VillagerFB`, `850VillagerFY`, `855Boss`, `997Darkness`

</details>

<details><summary>Classes (male)</summary>

`510Hector`, `511Senerio`, `512Chrom`, `513Robin`, `514Dimitri`, `515Claude`, `530Marth`, `531Siglud`, `532Leaf`, `533Roy`, `534Ike`, `535Byleth`, `600DragonLord`, `602DragonKing`, `604SwordFighter`, `606SwordMaster`, `608BraveHero`, `610LanceFighter`, `612Halberdier`, `614RoyalKnight`, `617AxFighter`, `619Berserker`, `621Warrior`, `623Archer`, `625Sniper`, `627BowKnight`, `630AxArmor`, `630LanceArmor`, `630SwordArmor`, `632General`, `634GreatKnight`, `637AxKnight`, `637LanceKnight`, `637SwordKnight`, `640Paladin`, `643WolfKnight`, `648GriffonKnight`, `653DragonKnight`, `658Thief`, `660Mage`, `662Sage`, `664MageKnight`, `667Monk`, `669MasterMonk`, `671HighPriest`, `673Dancer`, `678AvenirLC`, `679Avenir`, `683SuccesseurLC`, `684Successeur`, `685TirailleurLC`, `686Tirailleur`, `690CupidoLC`, `691Cupido`, `694ShadowKing`, `695MageCannon`, `697Enchant`, `700Barbarian`, `706MorphDragon`, `707MorphFlyingDragon`, `707MorphWolf`, `710ShadowDragon`, `715PhantomDragon`, `715PhantomFlyingDragon`, `715PhantomWolf`, `718ShadowLord`, `744ShadowDragonR`, `749ShadowLordR`, `800Villager`

</details>

<details><summary>Classes (female)</summary>

`560Tiki`, `561Camilla`, `562Veronica`, `563Edelgard`, `580Celica`, `581Lin`, `582Eirik`, `583Micaiah`, `584Lucina`, `585Kamui`, `601DragonLord`, `603DragonKing`, `605SwordFighter`, `607SwordMaster`, `609BraveHero`, `611LanceFighter`, `613Halberdier`, `615RoyalKnight`, `618AxFighter`, `620Berserker`, `622Warrior`, `624Archer`, `626Sniper`, `628BowKnight`, `631AxArmor`, `631LanceArmor`, `631SwordArmor`, `633General`, `635GreatKnight`, `638AxKnight`, `638LanceKnight`, `638SwordKnight`, `641Paladin`, `644WolfKnight`, `646AxPegasus`, `646LancePegasus`, `646SwordPegasus`, `649GriffonKnight`, `651Sleipnir`, `654DragonKnight`, `656Lindwurm`, `659Thief`, `661Mage`, `663Sage`, `665MageKnight`, `668Monk`, `670MasterMonk`, `672HighPriest`, `674Dancer`, `675FleurageLC`, `676Fleurage`, `681ShadowPrincess`, `687LindwurmLC`, `688SleipnirLC`, `692PitchforkLC`, `693Pitchfork`, `696MageCannon`, `698Enchant`, `701Barbarian`, `706MorphDragon`, `707MorphFlyingDragon`, `707MorphWolf`, `715PhantomDragon`, `715PhantomFlyingDragon`, `715PhantomWolf`, `716Melusine`, `719ShadowLord`, `744ShadowDragonR`, `748ShadowPrincessR`, `850Villager`

</details>

<details><summary>Weapons</summary>

`NoWeapon`, `Sword`, `Lance`, `Ax`, `Bow`, `Knife`, `MagicBook`, `Staff`, `Scroll`, `Special`

</details>
