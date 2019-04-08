---
external help file: PSGrafana-help.xml
Module Name: PSGrafana
online version:
schema: 2.0.0
---

# Suspend-GrafanaAlert

## SYNOPSIS

Pause a Grafana Alert by Name, ID, or pause ALL alerts in Grafana

## SYNTAX

### Name (Default)

```powershell
Suspend-GrafanaAlert [-AlertName <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Id

```powershell
Suspend-GrafanaAlert [-AlertId <Int32>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### All

```powershell
Suspend-GrafanaAlert [-All] [-Credential] <PSCredential> [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION

This cmdlet provides a way to pause Grafana alerts via the API

## EXAMPLES

### EXAMPLE 1

```powershell
Suspend-GrafanaAlert -AlertId 12
```

### EXAMPLE 2

```powershell
Suspend-GrafanaAlert -AlertName WebResponseTime
```

### EXAMPLE 3

```powershell
Suspend-GrafanaAlert -All -Credential _username_
```

### EXAMPLE 4

```powershell
Suspend-GrafanaAlert -All -Credential (Get-Credential)
```

## PARAMETERS

### -AlertId

The ID of the Grafana Alert you wish to pause

```yaml
Type: Int32
Parameter Sets: Id
Aliases:

Required: False
Position: Named
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -AlertName

The Name of the Grafana Alert you wish to pause

```yaml
Type: String
Parameter Sets: Name
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -All

Pause all Grafana Alerts

```yaml
Type: SwitchParameter
Parameter Sets: All
Aliases:

Required: True
Position: 1
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -Credential

The credential to use to pause all Grafana alerts

```yaml
Type: PSCredential
Parameter Sets: All
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf

Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Confirm

Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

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

The -Credential parameter is required when pausing all alerts.
This is due to how the API handles the authentication header for that operation

## RELATED LINKS

[Get-GrafanaAlert](https://github.com/steviecoaster/PSGrafana/wiki/Get-GrafanaAlert)
