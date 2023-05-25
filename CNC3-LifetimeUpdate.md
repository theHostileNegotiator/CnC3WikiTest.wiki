[Back to Behavior Modules](https://github.com/theHostileNegotiator/CnC3WikiTest/wiki/CNC3-GameObject-Behavior-Modules)

Inherits Update Module, so elements from that module will be used here

Module that will destroy parent object in given time. Can provide a DeathType for unique function.

Attributes

| Name | Type | Default | Comment |
| --- | --- | --- | --- |
| MinLifetime | Time | 0s |  |
| MaxLifetime | Time | 0s |  |
| WaitForWakeUp | Boolean | false |   |
| ScoreKill | Boolean | false |   |
| DamageType | Enumerator <br /> * DeathType |   |   |
| IgnoreProjectileState | Boolean | false |   |