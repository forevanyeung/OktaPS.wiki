
# Get-OktaLogs

## SYNOPSIS

Fetches a list of ordered log events from your Okta organization's system log

## SYNTAX

### ByFilter (Default)

```
Get-OktaLogs [-Since <datetime>] [-Until <datetime>] [-Filter <string>] [-Keyword <string>]
 [-Sort <string>] [-Limit <int>] [<CommonParameters>]
```

### ByUser

```
Get-OktaLogs [-Since <datetime>] [-Until <datetime>] [-Sort <string>] [-Limit <int>]
 [-OktaUser <OktaUser>] [<CommonParameters>]
```

## ALIASES

This cmdlet has the following aliases,
  {{Insert list of aliases}}

## DESCRIPTION

The Okta System Log records system events that are related to your organization in order to provide an audit 
trail that can be used to understand platform activity and to diagnose problems.

## EXAMPLES

### EXAMPLE 1

Get-OktaLogs -Limit 15
Explanation of the function or its result. You can include multiple examples with additional .EXAMPLE lines

### EXAMPLE 2

$logs = Get-OktaLogs -NoPrompt
Use -NoPrompt when assigning the output of Get-OktaLogs to a variable

### EXAMPLE 3

Get-OktaUser anna.unstoppable | Get-OktaLogs
Get logs for a specific user

## PARAMETERS

### -Filter

Filter Expression that filters the results

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
ParameterValue: []
Aliases: []
ParameterSets:
- Name: ByFilter
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Keyword

Filters the log events results by one or more exact keywords

```yaml
Type: System.String
DefaultValue: ''
SupportsWildcards: false
ParameterValue: []
Aliases: []
ParameterSets:
- Name: ByFilter
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Limit

Sets the number of results that are returned in the response

```yaml
Type: System.Int32
DefaultValue: 1000
SupportsWildcards: false
ParameterValue: []
Aliases: []
ParameterSets:
- Name: ByUser
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
- Name: ByFilter
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -OktaUser

Get logs for a specific user, cannot be combined with the Filter parameter

```yaml
Type: System.Object
DefaultValue: ''
SupportsWildcards: false
ParameterValue: []
Aliases: []
ParameterSets:
- Name: ByUser
  Position: Named
  IsRequired: false
  ValueFromPipeline: true
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Since

Filters the lower time bound of the log events published property for bounded queries or persistence time for polling queries

```yaml
Type: System.DateTime
DefaultValue: (Get-Date).AddMinutes(-15)
SupportsWildcards: false
ParameterValue: []
Aliases: []
ParameterSets:
- Name: ByUser
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
- Name: ByFilter
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Sort

The order of the returned events that are sorted by published

```yaml
Type: System.String
DefaultValue: ASCENDING
SupportsWildcards: false
ParameterValue: []
Aliases: []
ParameterSets:
- Name: ByUser
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
- Name: ByFilter
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### -Until

Filters the upper time bound of the log events published property for bounded queries or persistence time for polling queries

```yaml
Type: System.DateTime
DefaultValue: (Get-Date)
SupportsWildcards: false
ParameterValue: []
Aliases: []
ParameterSets:
- Name: ByUser
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
- Name: ByFilter
  Position: Named
  IsRequired: false
  ValueFromPipeline: false
  ValueFromPipelineByPropertyName: false
  ValueFromRemainingArguments: false
DontShow: false
AcceptedValues: []
HelpMessage: ''
```

### CommonParameters

This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable,
-InformationAction, -InformationVariable, -OutBuffer, -OutVariable, -PipelineVariable,
-ProgressAction, -Verbose, -WarningAction, and -WarningVariable. For more information, see
[about_CommonParameters](https://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.Object

{{ Fill in the Description }}

## OUTPUTS

## NOTES

Information or caveats about the function e.g.
'This function is not supported in Linux'


## RELATED LINKS

- [](https://developer.okta.com/docs/reference/api/system-log)
