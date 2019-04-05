---
external help file: PSGrafana-help.xml
Module Name: PSGrafana
online version:
schema: 2.0.0
---

# Set-GrafanaConfig

## SYNOPSIS
Modifies the configuration file for the module

## SYNTAX

```powershell
Set-GrafanaConfig [[-ConfigurationFile] <String>] [[-APIKey] <String>] [[-GrafanaUri] <String>]
 [<CommonParameters>]
```

## DESCRIPTION

## EXAMPLES

### EXAMPLE 1

```powershell
Set-GrafanaConfig -APIKey '10395j23oi2r' -GrafanaUri 'https://test-grafana.mydomain.org'
```

## PARAMETERS

### -ConfigurationFile
The path to the JSON configuration file.
Defaults to Config\Grafana.json

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: "$PSScriptRoot\Config\Grafana.json"
Accept pipeline input: False
Accept wildcard characters: False
```

### -APIKey
Your new API Key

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

### -GrafanaUri
The new Grafana uri

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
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

[Get-GrafanaConfig](https://github.com/steviecoaster/PSGrafana/wiki/Get-GrafanaConfig)

