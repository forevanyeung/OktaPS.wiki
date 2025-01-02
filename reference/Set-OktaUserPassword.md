---
external help file: OktaPS-help.xml
Module Name: OktaPS
online version: https://developer.okta.com/docs/reference/api/system-log
schema: 2.0.0
---

# Set-OktaUserPassword

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### PasswordChange (Default)
```
Set-OktaUserPassword [-Identity] <OktaUser> -OldPassword <SecureString> -NewPassword <SecureString>
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### PasswordReset
```
Set-OktaUserPassword [-Identity] <OktaUser> [-Reset] [-AsPlainText] [-ProgressAction <ActionPreference>]
 [<CommonParameters>]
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

### -AsPlainText
{{ Fill AsPlainText Description }}

```yaml
Type: SwitchParameter
Parameter Sets: PasswordReset
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Identity
{{ Fill Identity Description }}

```yaml
Type: OktaUser
Parameter Sets: (All)
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -NewPassword
{{ Fill NewPassword Description }}

```yaml
Type: SecureString
Parameter Sets: PasswordChange
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -OldPassword
{{ Fill OldPassword Description }}

```yaml
Type: SecureString
Parameter Sets: PasswordChange
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Reset
{{ Fill Reset Description }}

```yaml
Type: SwitchParameter
Parameter Sets: PasswordReset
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

### OktaUser
## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS
