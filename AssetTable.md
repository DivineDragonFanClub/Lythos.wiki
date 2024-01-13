WIP

## AssetTable.xml
Mode - Which mode the entry will apply to, 1 is for Battle Map, 2 is for Combat/Exploration and 0 is always used.

Conditions - Conditions that need to be met for the entry to be used. Conditions are separated by ; for AND and | for OR.

BodyModel - This is used for uRig in mode 2 or oBody for mode 1, uRig determines a separate rig from DressModel if needed and determines the model used on the battle map from oBody.

DressModel - Used for uBody, the model used in mode 2 for Combat and Exploration.

MaskColor###R,G,B - The RGB entries for colors used in models that support recoloring based on a unit, usually set in mode 0 entries for a MPID.

HeadModel - The head used for either mode 1 or 2, oHair for mode 1 and uHead for mode 2.

HairModel - The hair used for mode 2, characters with long hair typically use a spine2 hair accessory with this being set to uHair_null.

HairR,G,B - The color a hair will use, having 0 means it will use the color defined in the hair model bundle. Typically used for engage hair colors.

GradR,G,B - The color that hair gradients will use, the location of gradients is determined by the vertex colors of the hair model.

SkinR,G,B - The color that skin will use. This will affect both head and body but for characters with Makeup keywords in their head materials, it will not be used.

ToonR,G,B - The color that shadows on the skin will use.

RideModel - The model in mode 1 or rig in mode 2 that a unit's mount will use.

RideDressModel - The model that a unit's mount will use in mode 2.

Left/RightHand - The model that will appear in a unit's hand. Typically used for IID entries.

Trail - ?

Magic - Effect that plays when attacking with weapons. Typically only applies for ranged weapons. If not set on a ranged weapon, the battle will softlock until force-skipped.

Acc#.Locator - The locator bone that will be used in order to position an accessory on a model.

Acc#.Model - The model that an accessory will use.

BodyAnim - The animation set that a unit will use when in Combat.

InfoAnim - The animation set that a unit will use when in the Inventory and similar screens.

TalkAnim - The animation set that a unit will use in dialogue?

DemoAnim - The animation set that a unit will use when selected?

HubAnim - The animation set that a unit will use in the Somniel.

ScaleX - The scale of a part of the model.

VolumeX - The volume of a a part of the model.

MapScaleX - The scale of a part of the model on the battle map.

Voice - The voice set a unit will use.

FootStep - The sound of a unit's footsteps.

Material - ?

## Common Conditions
* PID - Person ID
* MPID - Name ID, typically used over PID (e.x. MPID_Lueur instead of PID_リュール for Alear) 
* JID - Job ID (Class)
* AID - Asset ID (Outfits, accessories, AID_異形兵 (corrupted), AID_レア異形兵(gold or silver corrupted), AID_幻影兵 (fabrication) , and AID_一般兵 (generic soldier). Also used by some DLC emblem weapons.
* EID - Engage ID (Used for engage outfits and hair colors)
* GID - God ID (Emblem)
* IID - Item ID (Weapons and staves)
* エンゲージ技 - Engage Attack
* エンゲージ中 - During Engage
* 男装 - Male 
* 女装 - Female
* 私服 - Somniel Clothing
