```
.SYNOPSIS
    Queries ConfigMgr Database for Information needed to query the Hewlett-Packard Servers for Warranty Information.
.DESCRIPTION
    Queries inventoried information from Microsoft System Center Configuration manager for data to allow for bulk Hewlett-Packard Warranty Lookups.
.INPUTS
    None.
.OUTPUTS
    System.Array.
.PARAMETER SqlServer
    The SQL Server containing the ConfigMgr database.
.PARAMETER ConnectionPort
    Port to connect to SQL server with, default value is 1433.
.PARAMETER Database
    The name of the ConfigMgr database.
.PARAMETER IntergratedSecurity
    Use the currently logged on users credentials.
.EXAMPLE
    PS C:\> Get-HPComputerInformationForWarrantyFromCMDB -Database CM_ABC -IntergratedSecurity

    ComputerName        : ComputerA
    Username            : UserA
    ADSiteName          : ADSiteA
    LastHardwareScan    : 1/1/2015 12:00:00 AM
    ProductManufacturer : Hewlett-Packard
    ProductID           : ABCDE123#ABA
    SerialNumber        : ABCDE12345
    ProductModel        : HP ProBook 1000 G1

    ComputerName        : ComputerB
    Username            : UserB
    ADSiteName          : ADSiteB
    LastHardwareScan    : 1/1/2014 12:00:00 AM
    ProductManufacturer : Hewlett-Packard
    ProductID           : 123ABCDE#BAB
    SerialNumber        : 12345ABCDE
    ProductModel        : HP EliteBook 5000
.EXAMPLE
    PS C:\> Get-HPComputerInformationForWarrantyFromCMDB -SqlServer localhost -Database ConfigMgr -IntergratedSecurity

    ComputerName        : ComputerA
    Username            : UserA
    ADSiteName          : ADSiteA
    LastHardwareScan    : 1/1/2015 12:00:00 AM
    ProductManufacturer : Hewlett-Packard
    ProductID           : ABCDE123#ABA
    SerialNumber        : ABCDE12345
    ProductModel        : HP ProBook 1000 G1

    ComputerName        : ComputerB
    Username            : UserB
    ADSiteName          : ADSiteB
    LastHardwareScan    : 1/1/2015 12:00:00 AM
    ProductManufacturer : Hewlett-Packard
    ProductID           : ABCDE123#ABA
    SerialNumber        : ABCDE12345
    ProductModel        : HP ProBook 1000 G1
.NOTES
    The root\WMI MS_SystemInformation needs to be inventoried into ConfigMgr so the Product ID/Number (SKU) can be retireved.
.LINK
    http://dotps1.github.io
```