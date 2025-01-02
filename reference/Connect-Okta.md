---
external help file: OktaPS-help.xml
Module Name: OktaPS
online version:
schema: 2.0.0
---

# Connect-Okta

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### SavedConfig (Default)
```
Connect-Okta [[-Config] <String>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### APIAuth
```
Connect-Okta -OrgUrl <String> -API <String> [-Save] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### CredentialAuth
```
Connect-Okta -OrgUrl <String> -Credential <PSCredential> [-Save] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
```

### APIAuthSave
```
Connect-Okta [-Save] [-SavePath <String>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### CredentialAuthSave
```
Connect-Okta [-Save] [-SavePath <String>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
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

### -API
{{ Fill API Description }}

```yaml
Type: String
Parameter Sets: APIAuth
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Config
{{ Fill Config Description }}

```yaml
Type: String
Parameter Sets: SavedConfig
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Credential
{{ Fill Credential Description }}

```yaml
Type: PSCredential
Parameter Sets: CredentialAuth
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OrgUrl
{{ Fill OrgUrl Description }}

```yaml
Type: String
Parameter Sets: APIAuth, CredentialAuth
Aliases: OktaDomain

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Save
{{ Fill Save Description }}

```yaml
Type: SwitchParameter
Parameter Sets: APIAuth, CredentialAuth, APIAuthSave, CredentialAuthSave
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SavePath
{{ Fill SavePath Description }}

```yaml
Type: String
Parameter Sets: APIAuthSave, CredentialAuthSave
Aliases:

Required: False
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

### System.Object
## NOTES

## RELATED LINKS
