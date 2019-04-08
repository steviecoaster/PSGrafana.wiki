---
external help file: PSGrafana-help.xml
Module Name: PSGrafana
online version:
schema: 2.0.0
---

# Remove-GrafanaSnapshot

## SYNOPSIS

Remove a Grafana snapshot via the API

## SYNTAX

```powershell
Remove-GrafanaSnapshot [-SnapshotName] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION

Grafana exposes an endpoint to delete snapshots.
This cmdlet leverages that endpoint to let you remove them programmatically

## EXAMPLES

### EXAMPLE 1

```powershell
Remove-GrafanaSnapshot -SnapshotName SnappyMcSnapshoterson
```

## PARAMETERS

### -SnapshotName

The friendly name of the snapshot you wish to remove

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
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

## RELATED LINKS

[New-GrafanaSnapshot](https://github.com/steviecoaster/PSGrafana/wiki/New-GrafanaSnapshot), [Get-GrafanaSnapshot](https://github.com/steviecoaster/PSGrafana/wiki/Get-GrafanaSnapshot)
