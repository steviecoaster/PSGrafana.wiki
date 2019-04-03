---
external help file: PSGrafana-help.xml
Module Name: PSGrafana
online version:
schema: 2.0.0
---

# Remove-GrafanaDatasource

## SYNOPSIS
Removes the specified Grafana datasource

## SYNTAX

```powershell
Remove-GrafanaDatasource [[-DatasourceId] <Int32>] [[-DatasourceName] <String>] [-WhatIf] [-Confirm]
 [<CommonParameters>]
```

## DESCRIPTION

## EXAMPLES

### EXAMPLE 1

```powershell
Remove-GrafanaDashboard -DatasourceId 3
```

### EXAMPLE 2

```powershell
Remove-GrafanaDashboard -DatasourceName 'ElasticPuppies'
```

## PARAMETERS

### -DatasourceId
The ID of the datasource you wish to remove

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: 0
Accept pipeline input: False
Accept wildcard characters: False
```

### -DatasourceName
The friendly name of the datasouce you wish to remove

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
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

## RELATED LINKS
