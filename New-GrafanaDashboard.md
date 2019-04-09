---
external help file: PSGrafana-help.xml
Module Name: PSGrafana
online version:
schema: 2.0.0
---

# New-GrafanaDashboard

## SYNOPSIS

Add a new dashboard to Grafana

## SYNTAX

```powershell
New-GrafanaDashboard -Title <String> [-Tags <String[]>] -Folder <String> [<CommonParameters>]
```

## DESCRIPTION

This cmdlet adds a new dashboard to the specified folder inside of Grafana

## EXAMPLES

### EXAMPLE 1

```powershell
New-GrafanaDashboard -Title "My Awesome Dashboard" -Folder "Fancy Dashboards"
```

### EXAMPLE 2

```powershell
New-GrafanaDashboard -Title "My Awesome Dashboard" -Tags "production","webserver","cats" -Folder Home
```

## PARAMETERS

### -Title

The Title of the Dashbaord

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Tags

The tags you wish the Dashboard to use

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Folder

The folder in which to store the Dashboard in Grafana

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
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

[Get-GrafanaDashboard](https://github.com/steviecoaster/PSGrafana/wiki/Get-GrafanaDashboard), [Remove-GrafanaDashboard](https://github.com/steviecoaster/PSGrafana/wiki/Remove-GrafanaDashboard)