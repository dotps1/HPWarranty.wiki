# **Get-HPIncWarrantyEntitlement**

## **Synopsis**

Gets a warranty entitlement from Hewlett-Packard Inc.

## **Syntax**

<pre style="margin-left: 40px;">Get-HPIncWarrantyEntitlement [-CountryCode <String>] [-XmlExportPath <String>] [<CommonParameters>]

Get-HPIncWarrantyEntitlement [-ComputerName <String[]>] [-CountryCode <String>] [-XmlExportPath <String>]  [<CommonParameters>]

Get-HPIncWarrantyEntitlement -ProductNumber <String> -SerialNumber <String> [-CountryCode <String>] [-XmlExportPath <String>] [<CommonParameters>]

</pre>

## **Description**

Uses a serial number and product number pair to get the warranty entitlement using the HPInc API.
This function is primarily used for workstation class systems.

## **Parameters**

### **-CountryCode** _<String>_

The county value to invoke the warranty lookup with. Default value is EN.

| Required? | False |
| Position? | named |
| Default value |
| Accept pipeline input? | false |
| Accept wildcard characters? | False |

### **-XmlExportPath** _<String>_

Path to a location to export the entire reply envelope in XML.

| Required? | False |
| Position? | named |
| Default value |
| Accept pipeline input? | false |
| Accept wildcard characters? | False |

### **-ComputerName** _<String[]>_

The name of a computer to get the SerialNumber and ProductNumber from using WMI.

| Required? | False |
| Position? | named |
| Default value |
| Accept pipeline input? | true (ByValue, ByPropertyName) |
| Accept wildcard characters? | False |

### **-SerialNumber** _<String>_

A static serial number, must be used with the ProductNumber parameter.

| Required? | True |
| Position? | named |
| Default value |
| Accept pipeline input? | true (ByPropertyName) |
| Accept wildcard characters? | False |

### **-ProductNumber** _<String>_

A static product number, must be used with the SerialNumber parameter.

| Required? | True |
| Position? | named |
| Default value |
| Accept pipeline input? | true (ByPropertyName) |
| Accept wildcard characters? | False |

### <CommonParameters>

This cmdlet supports the common parameters: Verbose, Debug,
ErrorAction, ErrorVariable, WarningAction, WarningVariable,
OutBuffer, PipelineVariable, and OutVariable. For more information, see
about_CommonParameters ([http://go.microsoft.com/fwlink/?LinkID=113216](http://go.microsoft.com/fwlink/?LinkID=113216)).

## **Inputs**

[System.String](https://msdn.microsoft.com/en-us/library/system.string(v=vs.110).aspx)

Represents text as a series of Unicode characters.

## **Outputs**

[System.Management.Automation.PSCustomObject](https://msdn.microsoft.com/en-us/library/system.management.automation.pscustomobject(v=vs.85).aspx)

Serves as a placeholder object that is used when the PSObject constructor, which has no parameters, is used.

## **Notes**

Use the Get-HPWarrantyEntitlment cmdlet for server class systems.

## **Examples**

### Example 1

<pre style="margin-left: 40px;">PS C:\> Get-HPIncWarrantyEntitlment</pre>

<pre style="margin-left: 40px;">SerialNumber                     : ABCDE12345
ProductNumber                    : F2R10UT#ABA
ProductLineDescription           : Commercial Notebooks
ProductLineCode                  : AN
ActiveWarrantyEntitlement        : true
OverallWarrantyStartDate         : 2013-12-30
OverallWarrantyEndDate           : 2017-02-02
OverallContractEndDate           : 
WarrantyDeterminationDescription : Ship date
WarrantyDeterminationCode        : 26
WarrantyExtension                : 0
GracePeriod                      : 0</pre>

### Example 2

<pre style="margin-left: 40px;">PS C:\> Get-Get-HPComputerInformationForWarrantyFromCMDB -SqlServer 'SCCM.domain.org' -Database 'CM_123' -IntergratedSecurity | Foreach-Object { Get-HPIncWarrantyEntitlement -SerialNumber $_.SerialNumber -ProductNumber $_.ProductNumber }</pre>

<pre style="margin-left: 40px;">SerialNumber                     : ABCDE12345
ProductNumber                    : F2R10UT#ABA
ProductLineDescription           : Commercial Notebooks
ProductLineCode                  : AN
ActiveWarrantyEntitlement        : true
OverallWarrantyStartDate         : 2013-12-30
OverallWarrantyEndDate           : 2017-02-02
OverallContractEndDate           : 
WarrantyDeterminationDescription : Ship date
WarrantyDeterminationCode        : 26
WarrantyExtension                : 0
GracePeriod                      : 0

SerialNumber                     : ABCDE12345
ProductNumber                    : F2R10UT#ABA
ProductLineDescription           : Commercial Notebooks
ProductLineCode                  : AN
ActiveWarrantyEntitlement        : true
OverallWarrantyStartDate         : 2013-12-30
OverallWarrantyEndDate           : 2017-02-02
OverallContractEndDate           : 
WarrantyDeterminationDescription : Ship date
WarrantyDeterminationCode        : 26
WarrantyExtension                : 0
GracePeriod                      : 0</pre>

## **Related links**

Project Home Page [http://dotps1.github.io/HPWarranty](http://dotps1.github.io/HPWarranty)