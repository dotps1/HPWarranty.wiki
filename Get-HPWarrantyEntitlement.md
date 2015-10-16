<h1 style="text-align: center;"><strong>Get-HPWarrantyEntitlement</strong></h1>
<h2><strong>Synopsis</strong></h2>
<p style="margin-left: 40px;">Gets a warranty entitlement from Hewlett-Packard.</p>
<h2><strong>Syntax</strong></h2>
<pre style="margin-left: 40px;">Get-HPWarrantyEntitlement [-CountryCode &lt;String&gt;] [-XmlExportPath &lt;String&gt;] [&lt;CommonParameters&gt;]

Get-HPWarrantyEntitlement [-ComputerName &lt;String[]&gt;] [-CountryCode &lt;String&gt;] [-XmlExportPath &lt;String&gt;] [&lt;CommonParameters&gt;]

Get-HPWarrantyEntitlement -ProductNumber &lt;String&gt; -SerialNumber &lt;String&gt; [-CountryCode &lt;String&gt;] [-XmlExportPath &lt;String&gt;] [&lt;CommonParameters&gt;]

</pre>
<h2><strong>Description</strong></h2>
<p style="margin-left: 40px;">Uses a serial number and product number pair to get the warranty entitlement using the HP ISEE API.<br />
This function is primarily used for server class systems.</p>
<h2><strong>Parameters</strong></h2>
<h3><strong>-CountryCode</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">The county value to invoke the warranty lookup with.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>Named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>EN</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>False</td>
		</tr>
	</tbody>
</table>
<h3><strong>-XmlExportPath</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Path to a location to export the entire reply envelope in XML.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>Named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>False</td>
		</tr>
	</tbody>
</table>
<h3><strong>-ComputerName</strong> <em style="font-weight: 100;">&lt;String[]&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">The name of a computer to get the SerialNumber and ProductNumber from using WMI.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>Named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>True (ByValue)</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>False</td>
		</tr>
	</tbody>
</table>
<h3><strong>-SerialNumber</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">A static serial number, must be used with the ProductNumber parameter.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>True</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>Named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>True (ByPropertyName)</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>False</td>
		</tr>
	</tbody>
</table>
<h3><strong>-ProductNumber</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">A static product number, must be used with the SerialNumber parameter.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>True</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>Named</td>
		</tr>
		<tr>
			<td>Default value</td>
			<td>&nbsp;</td>
		</tr>
		<tr>
			<td>Accept pipeline input?</td>
			<td>True (ByPropertyName)</td>
		</tr>
		<tr>
			<td>Accept wildcard characters?</td>
			<td>False</td>
		</tr>
	</tbody>
</table>
<h3>&lt;CommonParameters&gt;</h3>
<p style="margin-left: 40px;">This cmdlet supports the common parameters: Verbose, Debug,<br />
ErrorAction, ErrorVariable, WarningAction, WarningVariable,<br />
OutBuffer, PipelineVariable, and OutVariable. For more information, see<br />
about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>).</p>
<h2><strong>Inputs</strong></h2>
<p style="margin-left: 40px;"><a href="https://msdn.microsoft.com/en-us/library/system.string(v=vs.110).aspx">System.String</a></p>
<p style="margin-left: 80px;">Represents text as a series of Unicode characters.</p>
<h2><strong>Outputs</strong></h2>
<p style="margin-left: 40px;"><a href="https://msdn.microsoft.com/en-us/library/system.management.automation.pscustomobject(v=vs.85).aspx">System.Management.Automation.PSCustomObject</a></p>
<p style="margin-left: 80px;">Serves as a placeholder object that is used when the PSObject constructor, which has no parameters, is used. </p>
<h2><strong>Notes</strong></h2>
<p style="margin-left: 40px;">Use the Get-HPIncWarrantyEntitlment cmdlet for workstation class systems.</p>
<h2><strong>Examples</strong></h2>
<h3>Example 1</h3>
<pre style="margin-left: 40px;">PS C:\&gt; Get-HPWarrantyEntitlment</pre>
<pre style="margin-left: 40px;">SerialNumber                     : ABCDE12345
ProductNumber                    : F2R10UT#ABA
ProductLineDescription           : 
ProductLineCode                  : 
ActiveWarrantyEntitlement        : true
OverallWarrantyStartDate         : 2013-12-30
OverallWarrantyEndDate           : 2017-02-02
OverallContractEndDate           : 
WarrantyDeterminationDescription : Ship date
WarrantyDeterminationCode        : 26
WarrantyExtension                : 0
GracePeriod                      : 0</pre>
<h2><strong>Related links</strong></h2>
<p style="margin-left: 40px;">
	<a href="http://dotps1.github.io/HPWarranty">Project Home Page</a><br />
</p>
