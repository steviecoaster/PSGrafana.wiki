---
external help file: PSGrafana-help.xml
Module Name: PSGrafana
online version:
schema: 2.0.0
---

# Get-GrafanaSnapshot

## SYNOPSIS

Retrieve Grafana Snapshots via API

## SYNTAX

### Snapshot (Default)

```powershell
Get-GrafanaSnapshot -SnapshotName <String> [<CommonParameters>]
```

### All

```powershell
Get-GrafanaSnapshot [-All] [<CommonParameters>]
```

## DESCRIPTION

Retrieve a single snapshot by Name, or return All snapshots

## EXAMPLES

### EXAMPLE 1

```powershell
Get-GrafanaSnapshot -SnapshotName SnappyMcSnapperson
```

### EXAMPLE 2

```powershell
Get-GrafanaSnapshot -All
```

## PARAMETERS

### -SnapshotName

The friendly name of the Snapshot to retrieve

```yaml
Type: String
Parameter Sets: Snapshot
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -All

Switch to return all snapshots

```yaml
Type: SwitchParameter
Parameter Sets: All
Aliases:

Required: True
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters

This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

## OUTPUTS

## NOTES

## RELATED LINKS

[New-GrafanaSnapshot](https://github.com/steviecoaster/PSGrafana/wiki/New-GrafanaSnapshot), [Remove-GrafanaSnapshot](https://github.com/steviecoaster/PSGrafana/wiki/Remove-GrafanaSnapshot)
