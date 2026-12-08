Cobalt lets you create new supports between characters through a new GameData file called `Support.xml`.

> [!WARNING]
> File must be located at `/patches/xml/Support.xml`.  
> File must be in XML format.  
> File must not be bundled, as it does not exist in the base game.

`Support.xml` is read the same way as any other [merged GameData file](https://github.com/DivineDragonFanClub/Lythos/wiki/Data-merging), so supports from multiple mods will be merged.

## Creating the file

Here is an example of how the file should look:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Book Count="1">
    <Sheet Name="Support" Count="1">
        <Header>
            <Param Name="Supporting Character" Ident="Condition" Type="PublicArray" Min="" Max="" Chg="" />
            <Param Name="Supported Character" Ident="Pid" Type="string" Min="" Max="" Chg="" />
            <Param Name="Experience Type ID" Ident="ExpType" Type="u8" Min="0" Max="255" Chg="" />
        </Header>
        <Data>
            <Param Condition="PID_PLAYABLELUMERA_ルミエル" Pid="" ExpType="" />
            <Param Condition="" Pid="PID_リュール" ExpType="0" />
            <Param Condition="" Pid="PID_PLAYABLE_MORION" ExpType="0" />
            <Param Condition="" Pid="PID_PLAYABLE_EVE" ExpType="1" />
            <Param Condition="PID_PLAYABLE_EVE" Pid="" ExpType="" />
            <Param Condition="" Pid="PID_PLAYABLE_SEFORIA" ExpType="0" />
            <Param Condition="" Pid="PID_PLAYABLELUMERA_ルミエル" ExpType="0" />
        </Data>
    </Sheet>
</Book>
```

Supports are written in groups. A group starts with a line where `Condition` is set to the PID of the character that will have the supports added to their list.

Every line after it, until the next group, adds one support:
* `Pid` is the character to support
* `ExpType` is the experience curve the support uses, which works the same as in `Reliance.xml`

In this example, Lumera gets supports with Alear, Morion and Eve, while Eve gets supports with Seforia and Lumera.

## Things to keep in mind

You still need to add the characters to `Reliance.xml` for the game to know the supports are present.

Defining a support in only one direction is enough. You do not need to add Lumera to Eve's group if Eve is already in Lumera's.

Groups are processed in the same order as `Reliance.xml`. If a support is defined in both directions, the `ExpType` of the character defined first in `Reliance.xml` will prevail. In the example, Lumera and Eve would use `ExpType 1` because Lumera comes before Eve in `Reliance.xml`.
