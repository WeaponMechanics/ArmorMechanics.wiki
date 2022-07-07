```yaml
  Bonus_Effects:
    Potion_Effects:
      - <PotionEffectType>-<Amplifier>
      - <PotionEffectType>-<Amplifier>-<Ambient>-<HideParticles>-<Icon>
    Immune_Potion:
      - <PotionEffectType>
    Bullet_Resistance:
      Base: <Percentage>
      Per_Weapon:
        - <WeaponTitle> <Percentage>
    Equip_Mechanics: <MechanicsSerializer>
    Dequip_Mechanics: <MechanicsSerializer>
    Damage_Mechanics: <MechanicsSerializer>
```
#### `Potion_Effects`
Any potions effects here will be given to the player when worn. Here is a 
[list of potion effects for your version](https://github.com/WeaponMechanics/MechanicsMain/wiki/References#Potion-Effects). 

`Amplifier` is which level of the potion to use. Make sure that `Amplifier` is between 1 and 255.  
`Ambient` is `true/false`. Using true adds more particles.  
`HideParticles` is `true/false`. Using true hides all particles.  
`Icon` is `true/false`. Using false hides the icon.  

#### `Immune_Potion`
The player with this effect cannot be effected by potion effects of any level on this list. Here is a
[list of potion effects for your version](https://github.com/WeaponMechanics/MechanicsMain/wiki/References#Potion-Effects). 

#### `Bullet_Resistance`
Defines a percentage of damage reduction. For example `Base: 0.01` is 1% damage reduction to all WeaponMechanics damage. 
Negative values will INCREASE the amount of damage dealt by a gun. If you want specific weapons to have more/less 
resistance, you can add them to the `Per_Weapon` list. Here is a simple example:

```yaml
    Bullet_Resistance:
      Base: 0.05 # 5% resistance
      Per_Weapon:
        - ArmorPiercingGun 0.0 # No resistance since this gun pierces armor
```

#### `Mechanics`
If you are unfamiliar with Mechanics, it is a complex system designed for WeaponMechanics that allows you to
send messages/titles/sounds/potion effects/fireworks/etc. You can use Mechanics to tell the player that they equipped
armor, or simply play a sound. Maybe you want to set off a firework, since you are a bit more flashy. 

`Equip_Mechanics` are played when the bonus effect is applied to the player.  
`Dequip_Mechanics` are played when the bonus effect is removed from the player.  
`Damage_Mechanics` are played when the player is damaged. 

See the wiki for [Mechanics](https://github.com/WeaponMechanics/MechanicsMain/wiki/General#mechanics) for more instructions
on how to configure them. 