```
.SYNOPSIS
    Uses the HP ISEE Web Services to retrieve warranty information.
.DESCRIPTION
    Retrives the start date, standard end date and extened end date warranty information for an Hewlett-Packard system.
.INPUTS
    System.String.
.OUTPUTS
    System.Management.Automation.PSObject.
.PARAMETER Gdid
    The Gdid Identifier of the session with the HP ISEE Service.
.PARAMETER Token
    The Token of the session with the HP ISEE Service.
.PARAMETER ComputerName
    The remote Hewlett-Packard Computer to retrieve WMI Information from.
.PARAMETER SerialNumber
    The serial number of a Hewlett-Packard System.
.PARAMETER ProductID
    The product ID/number or (SKU) of a Hewlett-Packard System.
.PARAMETER PathToExportFullXml
    Specify a full path to export the entire entitlement response for the system.
.EXAMPLE
    PS C:\> Invoke-HPWarrantyEntitlementList

    Name                           Value
    ----                           -----
    GracePeriod                    30
    ProductID                      ABCD123#ABA
    WarrantyDeterminationDescri... Serial Number decode
    OverallWarrantyEndDate         2015-01-01
    OverallWarrantyStartDate       2011-01-01
    SerialNumber                   ABCDE12345
    OverallContractEndDate
    ActiveWarrantyEntitlement      false
.EXAMPLE
    PS C:\> $registration = Invoke-HPWarrantyRegistrationRequest; Invoke-HPWarrantyEntitlementList -Gdid $registration.Gdid -Token $registration.Token

    Name                           Value
    ----                           -----
    GracePeriod                    30
    ProductID                      ABCD123#ABA
    WarrantyDeterminationDescri... Serial Number decode
    OverallWarrantyEndDate         2015-01-01
    OverallWarrantyStartDate       2011-01-01
    SerialNumber                   ABCDE12345
    OverallContractEndDate
    ActiveWarrantyEntitlement      false
.EXAMPLE
    PS C:\> Invoke-HPWarrantyRegistrationRequest -SerialNumber abcde12345 -ProductModel "HP Laptop" | Invoke-HPWarrantyEntitlementList -Gdid $_.Gdid -Token $_.Token -SerialNumber abcde12345 -ProductID "ABCD123#ABA"

    Name                           Value
    ----                           -----
    GracePeriod                    30
    ProductID                      ABCD123#ABA
    WarrantyDeterminationDescri... Ship date
    OverallWarrantyEndDate         2016-01-01
    OverallWarrantyStartDate       2012-01-01
    SerialNumber                   ABCDE12345
    OverallContractEndDate
    ActiveWarrantyEntitlement      true
.NOTES
    Requires PowerShell V4.0
    A valid Gdid and Token are required to used this cmdlet.
    Credits to:
        StackOverFlow:OneLogicalMyth
        StackOverFlow:user3076063
        ocdnix HP ISEE PoC Dev
        Steve Schofield Microsoft MVP - IIS
.LINK
    http://stackoverflow.com/questions/19503442/hp-warranty-lookup-using-powershell-soap
.LINK
    http://ocdnix.wordpress.com/2013/03/14/hp-server-warranty-via-the-isee-api/
.LINK
    http://www.iislogs.com/steveschofield/execute-a-soap-request-from-powershell
.LINK
    http://dotps1.github.io
```