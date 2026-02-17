# Attribute Keeper
## Json Format
```json
{
  "attributeName": "generic.exampleAttribute",
  "persistent": false,
  "attributeLossPercentage": 0.1,
  "attributeLossFlat": 1.0,
  "minimumLevel": 10,
  "overwriteBase": false,
  "maximumLevel": 20
}
```
- `attributeName` 
  - The name of the attribute value.
- `persistent`
  - If the attribute will be fully transferred on death without any decay.
- `attributeLossPercentage` 
  - An attribute percentage loss. `loss = attributeLossPercentage * baseValue`
- `attributeLossFlat`
  - The flat attribute loss, the higher of the calculated percentage loss and this value will be chosen.
- `minimumLevel`
    - The minimum amount of this attribute players are guaranteed when respawning.
- `overwriteBase`
  - Whether the `minimumLevel` will overwrite the previously set base attribute value if it is lower.
- `maximumLevel`
  - The maximum amount of this attribute players can have when respawning.

---

## Example
<ul>
  <li>Modify the player health attribute.</li>
  <code>"attributeName": "generic.maxHealth"</code>
  <li>Health value is not persistent between respawns.</li>
  <code>"persistent": false</code>
  <li>Players will lose up to 10% of their max health each death.</li>
  <code>"attributeLossPercentage": 0.1</code>
  <li>Players will always lose at least 1 health each death.</li>
  <code>"attributeLossFlat": 1.0</code>
  <li>Players will not lose health once they reach 10 max health (5 hearts).</li>
  <code>"minimumLevel": 10</code>
  <li>Players will always respawn with at least 10 health (5 hearts), even if their previous max health was lower.</li>
  <code>"overwriteBase": false</code>
  <li>Players will respawn with a maximum of 20 health (10 hearts) even if their previous health was higher.</li>
  <code>"maximumLevel": 20</code>
</ul>

### Full Entry
```json
{
  "attributeName": "generic.maxHealth" ,
  "persistent": false ,
  "attributeLossPercentage": 0.1 ,
  "attributeLossFlat": 1.0 ,
  "minimumLevel": 10 ,
  "overwriteBase": false ,
  "maximumLevel": 20
}
```

