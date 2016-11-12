# 2.1 Basics

## Create
_(Operators only)_
```
/yadm create [<templateGroup>:]<templateName> [<dimensionGroup>:]<dimensionName> [<owner>]
```

## Delete 
_(Operators only)_
```
/yadm delete <dimensionName>
```

## TP 
_(Operators only)_
Teleport to YADM dimensions
```
/yadm tp [<dimensionGroup>:]<dimensionName>|<dimensionId> [<x> <y> <z>] [<player>]
```

## Info 
_(All players)_
List some useless informations about the current dimension
```
/yadm info
```

# 2.2 Manage
Manage settings of the current dimension

## Owner

### Set 
_(Operators only)_
```
/yadm manage owner set <player>
```

## Whitelist 
_(Dimension owner & Operators)_
```
/yadm manage whitelist add <player>
```
```
/yadm manage whitelist remove <player>
```
```
/yadm manage whitelist list
```

# 2.3 Lists
List all dimensions
```
/yadm list [dimensions]
```

List all choosable providers
```
/yadm list provider
```

List all choosable types
```
/yadm list type
```