<h1 style="text-align: center;"><strong>Get-HPSystemInformationFromCMDB</strong></h1>
<h2><strong>Synopsis</strong></h2>
<p style="margin-left: 40px;">Gets the needed information from a Configuration Manager database to execute warranty lookups.</p>
<h2><strong>Syntax</strong></h2>
<pre style="margin-left: 40px;">Get-HPSystemInformationFromCMDB [[-SqlServer] &lt;String&gt;] [[-ConnectionPort] &lt;Int32&gt;] [-Database] &lt;String&gt; [-IntergratedSecurity] [[-ComputerName] &lt;String&gt;] [-InformationAction &lt;ActionPreference&gt;] [-InformationVariable &lt;String&gt;] [&lt;CommonParameters&gt;]
</pre>
<h2><strong>Description</strong></h2>
<p style="margin-left: 40px;">Queries the SQL Server where the Microsoft System Center Configuration Manager database resides.<br />
In order for the ProductModel property to be populated, the MS_SystemInformation WMI class needs to be inventoried, it is located in the root\WMI namespace.</p>
<h2><strong>Parameters</strong></h2>
<h3><strong>-SqlServer</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">The SQL Server where the Microsoft System Center Configuration Manager database is located.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>0</td>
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
<h3><strong>-ConnectionPort</strong> <em style="font-weight: 100;">&lt;Int32&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">The port in which to connect to the server.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>1</td>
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
<h3><strong>-Database</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">The name of the Microsoft System Center Configuration Manager database.</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>True</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>2</td>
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
<h3><strong>-IntergratedSecurity</strong> <em style="font-weight: 100;">&lt;SwitchParameter&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Use current executing context credentials.</p>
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
<h3><strong>-ComputerName</strong> <em style="font-weight: 100;">&lt;String&gt;</em></h3>
<p style="margin-left: 40px; text-align: left;">Filter returned results to matching computer name(s).</p>
<table border="1" style="margin-left: 40px;">
	<tbody>
		<tr>
			<td>Required?</td>
			<td>False</td>
		</tr>
		<tr>
			<td>Position?</td>
			<td>3</td>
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
<h3>&lt;CommonParameters&gt;</h3>
<p style="margin-left: 40px;">This cmdlet supports the common parameters: Verbose, Debug,<br />
ErrorAction, ErrorVariable, WarningAction, WarningVariable,<br />
OutBuffer, PipelineVariable, and OutVariable. For more information, see<br />
about_CommonParameters (<a href="http://go.microsoft.com/fwlink/?LinkID=113216">http://go.microsoft.com/fwlink/?LinkID=113216</a>).</p>
<h2><strong>Inputs</strong></h2>
<p style="margin-left: 40px;"><a href="https://msdn.microsoft.com/en-us/library/system.string(v=vs.110).aspx">System.String</a></p>
<p style="margin-left: 80px;">Represents text as a series of Unicode characters.</p>
<p style="margin-left: 40px;"><a href="https://msdn.microsoft.com/en-us/library/system.int32(v=vs.110).aspx">System.Int</a></p>
<p style="margin-left: 80px;">
Represents a 32-bit signed integer.</p>
<h2><strong>Outputs</strong></h2>
<p style="margin-left: 40px;"><a href="https://msdn.microsoft.com/en-us/library/system.array(v=vs.110).aspx">System.Array</a></p>
<p style="margin-left: 80px;">Provides methods for creating, manipulating, searching, and sorting arrays, thereby serving as the base class for all arrays in the common language runtime.</p>
<h2><strong>Notes</strong></h2>
<p style="margin-left: 40px;">Read access is needed to query the SQL database.</p>
<h2><strong>Examples</strong></h2>
<h3>Example 1</h3>
<pre style="margin-left: 40px;">PS C:\&gt; Get-HPComputerInformationForWarrantyFromCMDB -SqlServer &apos;SCCM.domain.org&apos; -Database &apos;CM_123&apos; -IntergratedSecurity</pre>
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
<h3>Example 2</h3>
<pre style="margin-left: 40px;">PS C:\&gt; Get-HPComputerInformationForWarrantyFromCMDB -SqlServer &apos;SCCM.domain.org&apos; -Database &apos;CM_123&apos; -IntergratedSecurity -ComputerName ABCDE12345 | Get-HPIncWarrantyEntitlement</pre>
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
WarrantyExtension                : 0</pre>
<h2><strong>Related links</strong></h2>
<p style="margin-left: 40px;">
	<a href="http://dotps1.github.io/HPWarranty">Project Home Page</a><br />
</p>
