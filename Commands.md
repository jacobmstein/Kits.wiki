## Commands
The following commands are currently provided by Kits.
* [List](#list)
* [Redeem](#redeem)
* [Create](#create)
* [Cooldown](#cooldown)
* [Duplicate](#duplicate)
* [Give](#give)
* [Limit](#limit)
* [Remove](#remove)
* [Rename](#rename)
* [Update](#update)

### List
The list command allows players to view kits available to them.
#### Permissions
The kits which the user has permission for are displayed.
#### Syntax
`/kit`

***
### Redeem
The redeem command allows players to redeem a kit, if they're eligible.
#### Arguments
| Argument Name | Description          |
| ------------- | -------------------- |
| `name`        | The name of the kit. |
#### Permissions
The permission for the kit is required.
#### Syntax
`/kit <name>`
#### Example
`/kit example`

***
### Create
The create command creates a new kit based off the items in your inventory.
#### Arguments
> Note, the `name` may only contain letters.

| Argument Name | Description           |
| ------------- | --------------------- |
| `name`        | The name for the kit. |
#### Permissions
The permission `kits.admin` is required.
#### Syntax
`/kit create <name>`
#### Example
`/kit create example`

***
### Cooldown
The cooldown command sets the minimum time between redemptions for a kit.
#### Arguments
| Argument Name | Description          |
| ------------- | -------------------- |
| `name`        | The name of the kit. |
| `time`        | The minimum time.    |
#### Permissions
The permission `kits.admin` is required.
#### Syntax
`/kit cooldown <name> <time>`
#### Example
> Note, the `time` argument is parsed in a versatile way, if it's human readable it should be fine.

`/kit cooldown example 3 days 1 hour 4 minutes 1 second`

***
### Duplicate
The duplicate command duplicates a kit.
#### Arguments
| Argument Name | Description              |
| ------------- | ------------------------ |
| `name`        | The name of the kit.     |
| `newName`     | The name of the new kit. |
#### Permissions
The permission `kits.admin` is required.
#### Syntax
`/kit duplicate <name> <newName>`
#### Example
`/kit duplicate example test`

***
### Give
The give command gives a kit to the `player` or all players if no `player` argument is provided.
#### Arguments
| Argument Name | Description          | Required |
| ------------- | -------------------- | -------- |
| `name`        | The name of the kit. | True     |
| `player`      | The player.          | False    |
#### Permissions
The permission `kits.admin` is required.
#### Syntax
`/kit give <name> <player>`
#### Example
`/kit give example Jacob`

`/kit give example`

***
### Limit
The limit command sets the maximum amount of redemptions, per player.
#### Arguments
| Argument Name | Description           |
| ------------- | --------------------- |
| `name`        | The name of the kit.  |
| `amount`      | The redemption limit. |
#### Permissions
The permission `kits.admin` is required.
#### Syntax
`/kit limit <name> <amount>`
#### Example
`/kit limit example 3`

***
### Remove
The remove command removes a kit.
#### Arguments
| Argument Name | Description          |
| ------------- | -------------------- |
| `name`        | The name of the kit. |
#### Permissions
The permission `kits.admin` is required.
#### Syntax
`/kit remove <name>`
#### Example
`/kit remove example`

***
### Rename
The rename command renames a kit.
#### Arguments
| Argument Name | Description              |
| ------------- | ------------------------ |
| `name`        | The name of the kit.     |
| `newName`     | The new name of the kit. |
#### Permissions
The permission `kits.admin` is required.
#### Syntax
`/kit rename <name> <newName>`
#### Example
`/kit rename example test`

***
### Update
The update command sets a kit's items to those in your inventory.
#### Arguments
| Argument Name | Description          |
| ------------- | -------------------- |
| `name`        | The name of the kit. |
#### Permissions
The permission `kits.admin` is required.
#### Syntax
`/kit update <name>`
#### Example
`/kit update example`