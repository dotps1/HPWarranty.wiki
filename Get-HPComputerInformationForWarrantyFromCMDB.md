# **Get-HPComputerInformationForWarrantyFromCMDB**

## **Synopsis**

Gets the needed information from a Configuration Manager database to execute warranty lookups.

## **Syntax**

<pre style="margin-left: 40px;">Get-HPComputerInformationForWarrantyFromCMDB [[-SqlServer] <String>] [[-ConnectionPort] <Int32>] [-Database] <String> [-IntergratedSecurity] [-InformationAction <ActionPreference>] [-InformationVariable <String>] [<CommonParameters>]

</pre>

## **Description**

Queries the SQL Server where the Microsoft System Center Configuration Manager database resides.
In order for the ProductModel property to be populated, the MS_SystemInformation WMI class needs to be inventoried, it is located in the root\WMI namespace.

## **Parameters**

### **-SqlServer** _<String>_

The SQL Server where the Microsoft System Center Configuration Manager database is located.

| Required? | False |
| Position? | 0 |
| Default value |
| Accept pipeline input? | false |
| Accept wildcard characters? | False |

### **-ConnectionPort** _<Int32>_

The port in which to connect to the server, default is 1433.

| Required? | False |
| Position? | 1 |
| Default value |
| Accept pipeline input? | false |
| Accept wildcard characters? | False |

### **-Database** _<String>_

The name of the Microsoft System Center Configuration Manager database.

| Required? | True |
| Position? | 2 |
| Default value |
| Accept pipeline input? | false |
| Accept wildcard characters? | False |

### **-IntergratedSecurity** _<SwitchParameter>_

Use current executing context credentials.

| Required? | False |
| Position? | named |
| Default value |
| Accept pipeline input? | false |
| Accept wildcard characters? | False |

### <CommonParameters>

This cmdlet supports the common parameters: Verbose, Debug,
ErrorAction, ErrorVariable, WarningAction, WarningVariable,
OutBuffer, PipelineVariable, and OutVariable. For more information, see
about_CommonParameters ([http://go.microsoft.com/fwlink/?LinkID=113216](http://go.microsoft.com/fwlink/?LinkID=113216)).

## **Inputs**

[System.String](https://msdn.microsoft.com/en-us/library/system.string(v=vs.110).aspx)

Represents text as a series of Unicode characters.

[System.Int](
https://msdn.microsoft.com/en-us/library/system.int32(v=vs.110).aspx)

Represents a 32-bit signed integer.

## **Outputs**

[System.Array](https://msdn.microsoft.com/en-us/library/system.array(v=vs.110).aspx)

Provides methods for creating, manipulating, searching, and sorting arrays, thereby serving as the base class for all arrays in the common language runtime.

## **Notes**

Read access is needed to query the SQL database.

## **Examples**

### Example 1

<pre style="margin-left: 40px;">PS C:\> Get-HPComputerInformationForWarrantyFromCMDB -SqlServer 'SCCM.domain.org' -Database 'CM_123' -IntergratedSecurity</pre>

<pre style="margin-left: 40px;">ComputerName        : ABCDE12345
Username            : domain\jdoe
ADSiteName          : United-States
LastHardwareScan    : 9/16/2015 6:24:23 PM
ProductManufacturer : Hewlett-Packard
SerialNumber        : ABCDE12345
ProductNumber       : QE588AV
ProductModel        : HP ProBook 6475b

ComputerName        : 12345ABCDE
Username            : domain\jsmith
ADSiteName          : Europe
LastHardwareScan    : 9/16/2015 7:32:22 PM
ProductManufacturer : Hewlett-Packard
SerialNumber        : 12345ABCDE
ProductNumber       : QE588AV
ProductModel        : HP ProBook 6475b</pre>

## **Related links**

Project Home Page [http://dotps1.github.io/HPWarranty](http://dotps1.github.io/HPWarranty)