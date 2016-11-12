# Templates
Default templates => config/yadm-templates/

### Reload
Reload templates form config

`/yadm reload`

# Dimensions

## Creation 

### Create (OP only)
`/yadm create [<templateGroup>:]<templateName> [<dimensionGroup>:]<dimensionName> [<owner>]`

### Delete (OP only)
`/yadm delete <dimensionName>`

## Manage
Manage your dimension settings in current dimension

### Owner (OP only)
`/yadm manage owner set <player>`

### Whitelist (Owner & OP)
`/yadm manage whitelist add <player>`

`/yadm manage whitelist remove <player>`

## Util 

### Lists
List all dimensions

`/yadm list [dimensions]`

List all choosable providers

`/yadm list provider`

List all choosable types

`/yadm list type`

### Info
List some useless informations about the current dimension

`/yadm info`

### TP
Teleport to YADM dimensions

`/yadm tp [<dimensionGroup>:]<dimensionName>|<dimensionId> [<x> <y> <z>] [<player>]`