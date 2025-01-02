---
external help file: OktaPS-help.xml
Module Name: OktaPS
online version: https://developer.okta.com/docs/reference/api/system-log
schema: 2.0.0
---

# Get-OktaUser

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### AllUsers (Default)
```
Get-OktaUser [-IncludeDeprovisioned] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### GetUser
```
Get-OktaUser [-Identity] <String[]> [-Properties <String>] [-Limit <Int32>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### ListUserFilter
```
Get-OktaUser -Filter <String> [-Properties <String>] [-Limit <Int32>] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### ListUserSearch
```
Get-OktaUser -Search <String> [-Properties <String>] [-Limit <Int32>] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### ListUserFind
```
Get-OktaUser -Find <String> [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -Filter
Okta API filter criteria.
https://developer.okta.com/docs/reference/api/users/#list-users-with-a-filter

```yaml
Type: String
Parameter Sets: ListUserFilter
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Find
Okta API search criteria.
https://developer.okta.com/docs/reference/api/users/#find-users

```yaml
Type: String
Parameter Sets: ListUserFind
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Identity
Okta user ID, login, or short-login

```yaml
Type: String[]
Parameter Sets: GetUser
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IncludeDeprovisioned
{{ Fill IncludeDeprovisioned Description }}

```yaml
Type: SwitchParameter
Parameter Sets: AllUsers
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Limit
{{ Fill Limit Description }}

```yaml
Type: Int32
Parameter Sets: GetUser, ListUserFilter, ListUserSearch
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Properties
{{ Fill Properties Description }}

```yaml
Type: String
Parameter Sets: GetUser, ListUserFilter, ListUserSearch
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Search
Okta API search criteria.
https://developer.okta.com/docs/reference/api/users/#list-users-with-search

```yaml
Type: String
Parameter Sets: ListUserSearch
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -ProgressAction
{{ Fill ProgressAction Description }}

```yaml
Type: ActionPreference
Parameter Sets: (All)
Aliases: proga

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None
## OUTPUTS

### OktaUser
## NOTES

## RELATED LINKS
