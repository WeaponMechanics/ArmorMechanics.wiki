The following config may only be used in the Server > plugins > ArmorMechanics > Armor.yml file. ArmorMechanics does not allow you to use any additional files. 

```yaml
ArmorTitle:
  Type: <Material>
  Name: <String>
  Lore:
    - <Line 1>
    - <etc> 
  Durability: <Integer>
  Unbreakable: <true/false>
  Enchantments:
    - <Enchantment>-<Level>
  Attributes:
    - <Attribute>-<Amount>-<Slot>
  Leather_Color: <Color>
  Deny_Use_In_Crafting: <true/false>
  Recipe:
    Shape:
      - "012"
      - "345"
      - "678"
    Ingredients:
      '0': <Item>
      '1': <Item>
      'etc...': <Item>

  # The above are all from MechanicsCore/WeaponMechanics
  # The following are all from ArmorMechanics

  Bonus_Effects: <BonusEffects>
```
#### `ArmorTitle`
This is the name of your armor. It must be unique. You can get your armor using `/am get ArmorTitle` (Replace ArmorTitle) with your
unique name. 

#### `Type`: \<String\>
This is the material of your item, e.g. `diamond_hoe`. This is not case-sensitive. **NEVER USE MAGIC NUMBERS**.
This plugin does not support numerical item ids. Instead of using 294, you **must** use `golden_hoe`.

For material lists for each version, please look [here](https://github.com/WeaponMechanics/MechanicsMain/wiki/References).

#### `Name`: \<String\>
This is the display name for your item, like renaming your item in an anvil. You can use [color codes](https://github.com/WeaponMechanics/MechanicsMain/wiki/General#message-color-codes).

#### `Lore`: \<String List\>
This is the lore of your item. There can be as many lines as you want. You can use [color codes](https://github.com/WeaponMechanics/MechanicsMain/wiki/General#message-color-codes).

#### `Durability`: \<Integer\> 
How damaged your item is. Make sure you only use this with things that can be damaged (bows, tools, swords, fishing rod).

#### `Unbreakable`: \<Boolean\>
Sets if your weapon is unbreakable by vanilla durability. Note that this will ignore the `Durability` option. 

#### `Custom_Model_Data`: \<Integer\>
Sets the [custom model data](https://www.planetminecraft.com/forums/communities/texturing/new-1-14-custom-item-models-tuto-578834/)
introduced in minecraft 1.14. Note that Minecraft does not allow 3D models to be applied to worn armor (unless you are using Optifine).

#### `Hide_Flags`: \<Boolean\>
Hides all item flags (Enchantments, Attributes, Unbreakable, Destroys, Placed on, Potion effects, Dye color).

#### `Enchantments`: \<String List\>
Adds enchantments with given levels to the item. The format is `Enchant-Level`. For the complete list of
enchantments, please look [here](https://github.com/WeaponMechanics/MechanicsMain/wiki/References#Enchantments).

Example:
```yaml
Enchantments:
  - "sharpness-5"
  - "smite-5"
```

#### `Attributes`: \<String List\>
Adds attributes to item. The format is `attribute type-value-slot`. Attribute type defines what
attribute is being modified. The value defines an attribute's value. Slot defines in which slot
this attribute is applied.  
Attribute types: `GENERIC_MOVEMENT_SPEED`, `GENERIC_MAX_HEALTH`, `GENERIC_ATTACK_DAMAGE` and `GENERIC_ATTACK_SPEED`  
Slot types: `MAIN_HAND`, `OFF_HAND`, `FEET`, `LEGS`, `CHEST` and `HEAD`

#### `Leather_Color`: \<Color\>
See [color serializer](https://github.com/WeaponMechanics/MechanicsMain/wiki/General#Color-Serializer).

#### `Deny_Use_In_Crafting`: \<Boolean\>
If `true` this item can't be used in any kind of crafting.  

#### `Recipe`: 
This creates a crafting recipe for your item so you can craft it in a 
crafting table. You can only make recipes with shapes (So you have to
specify a shape, like an iron sword. You can not have a shapeless recipe,
like a flint and steel).

* `Shape`:
  * This is where you define where your items go.
  * Each item gets a unique character
  * You can have 3 items each line
* `Ingredients`:
  * These are the actual items that you put in the crafting table
  * You can use simple materials or advanced
  * Instead of explaining how to use this, just look at the examples
  
Examples: 

The following creates a recipe like an emerald sword
```yaml
  Recipe:
    Shape:
      - "e"
      - "e"
      - "s"
    Ingredients:
      'e': EMERALD
      's': STICK
```
![crafting](https://user-images.githubusercontent.com/43940682/151718278-4619f84c-072c-46dc-958d-6c11db10534c.png)
```yaml
  Recipe:
    Shape:
      - "e e"
      - " # "
      - "e e"
    Ingredients:
      'e':
        Type: "diamond"
        Name: "&eTest"
        Lore:
          - "&7Testing testing 123"
      '#': STICK
```

#### `Bonus_Effects`
The [Bonus Effects](#Bonus_Effects) that are applied to the player when they wear the armor. 
