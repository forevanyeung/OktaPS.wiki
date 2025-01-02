---
external help file: OktaPS-help.xml
Module Name: OktaPS
online version: https://developer.okta.com/docs/reference/api/system-log
schema: 2.0.0
---

# Get-OktaLogs

## SYNOPSIS
Fetches a list of ordered log events from your Okta organization's system log

## SYNTAX

### ByFilter (Default)
```
Get-OktaLogs [-Since <DateTime>] [-Until <DateTime>] [-Filter <String>] [-Keyword <String>] [-Sort <String>]
 [-Limit <Int32>] [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

### ByUser
```
Get-OktaLogs [-Since <DateTime>] [-Until <DateTime>] [-Sort <String>] [-Limit <Int32>] [-OktaUser <Object>]
 [-ProgressAction <ActionPreference>] [<CommonParameters>]
```

## DESCRIPTION
The Okta System Log records system events that are related to your organization in order to provide an audit 
trail that can be used to understand platform activity and to diagnose problems.

## EXAMPLES

### EXAMPLE 1
```
Get-OktaLogs -Limit 15
Explanation of the function or its result. You can include multiple examples with additional .EXAMPLE lines
```

### EXAMPLE 2
```
$logs = Get-OktaLogs -NoPrompt
Use -NoPrompt when assigning the output of Get-OktaLogs to a variable
```

### EXAMPLE 3
```
Get-OktaUser anna.unstoppable | Get-OktaLogs
Get logs for a specific user
```

## PARAMETERS

### -Since
Filters the lower time bound of the log events published property for bounded queries or persistence time for polling queries

```yaml
Type: DateTime
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: (Get-Date).AddMinutes(-15)
Accept pipeline input: False
Accept wildcard characters: False
```

### -Until
Filters the upper time bound of the log events published property for bounded queries or persistence time for polling queries

```yaml
Type: DateTime
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: (Get-Date)
Accept pipeline input: False
Accept wildcard characters: False
```

### -Filter
Filter Expression that filters the results

```yaml
Type: String
Parameter Sets: ByFilter
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Keyword
Filters the log events results by one or more exact keywords

```yaml
Type: String
Parameter Sets: ByFilter
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Sort
The order of the returned events that are sorted by published

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: ASCENDING
Accept pipeline input: False
Accept wildcard characters: False
```

### -Limit
Sets the number of results that are returned in the response

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: 1000
Accept pipeline input: False
Accept wildcard characters: False
```

### -OktaUser
Get logs for a specific user, cannot be combined with the Filter parameter

```yaml
Type: Object
Parameter Sets: ByUser
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByValue)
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

## OUTPUTS

## NOTES
Information or caveats about the function e.g.
'This function is not supported in Linux'

## RELATED LINKS

[https://developer.okta.com/docs/reference/api/system-log](https://developer.okta.com/docs/reference/api/system-log)

