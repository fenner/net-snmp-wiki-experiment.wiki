## Windows Build information

The following table shows what releases have been tested to compile
under Windows using the various build systems. If a release is not
listed in the table, it does not necessarily mean it will not compile.
It only means it has not been tested and added to this table. A question
mark also means it has not been tested.

**<u>MSVC:</u>**

<table>
<thead>
<tr class="header">
<th><p>Release</p></th>
<th><p>MSVC<br />
build.bat</p></th>
<th><p>MSVC<br />
build.bat<br />
+ PSDK</p></th>
<th><p>MSVC<br />
build.bat<br />
+ PSDK<br />
+OpenSSL</p></th>
<th><p>MSVC<br />
build.bat<br />
+ PSDK<br />
+IPv6</p></th>
<th><p>MSVC<br />
GUI</p></th>
<th><p>MSVC<br />
GUI<br />
+ PSDK</p></th>
<th><p>MSVC<br />
GUI<br />
+ PSDK<br />
+OpenSSL</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>5.5.pre2 - May 15 2009 SVN</p></td>
<td><p>Yes<small><sup>3,4</sup></small></p></td>
<td><p>Yes<small><sup>3,4</sup></small></p></td>
<td><p>Yes<small><sup>3,4</sup></small></p></td>
<td><p>Yes<small><sup>3,4</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="even">
<td><p>5.4.2</p></td>
<td><p>Yes<small><sup>1</sup></small></p></td>
<td><p>Yes<small><sup>2</sup></small></p></td>
<td><p>Yes<small><sup>2</sup></small></p></td>
<td><p>Yes<small><sup>2</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="odd">
<td><p>net-snmp-5.3.1.rc1</p></td>
<td><p>Yes<small><sup>1</sup></small></p></td>
<td><p>Yes<small><sup>2</sup></small></p></td>
<td><p>Yes<small><sup>2</sup></small></p></td>
<td><p>Yes<small><sup>2</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="even">
<td><p>5.2.1.2</p></td>
<td><p>Yes<small><sup>1</sup></small></p></td>
<td><p>Yes<small><sup>2</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="odd">
<td><p>5.2.1</p></td>
<td><p>No<small><sup>1</sup></small></p></td>
<td><p>Yes<small><sup>2</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="even">
<td><p>5.1.3.1</p></td>
<td><p>No<small><sup>1</sup></small></p></td>
<td><p>No<small><sup>2</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="odd">
<td><p>5.1.3</p></td>
<td><p>No<small><sup>1</sup></small></p></td>
<td><p>No<small><sup>2</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
</tbody>
</table>

Notes:

<div id="PlainTable">

|     |                                                                                    |
|-----|------------------------------------------------------------------------------------|
| 1\. | Microsoft Visual Studio 6.0 SP5, gnu_regex.exe (0.12)                             |
| 2\. | Microsoft Visual Studio 6.0 SP5, Platform SDK February 2003, gnu_regex.exe (0.12) |
| 3\. | Microsoft Visual Studio 2008 SP1 32-bit                                            |
| 4\. | Microsoft Visual Studio 2008 SP1 64-bit                                            |

</div>

**<u>MSVC ActiveState Perl modules:</u>**

<table>
<thead>
<tr class="header">
<th><p>Release</p></th>
<th><p>MSVC<br />
build.bat<br />
+Perl</p></th>
<th><p>MSVC<br />
build.bat<br />
+Perl<br />
+PSDK</p></th>
<th><p>MSVC<br />
build.bat<br />
+Perl<br />
+PSDK<br />
+OpenSSL</p></th>
<th><p>MSVC<br />
build.bat<br />
+Emb Perl</p></th>
<th><p>MSVC<br />
build.bat<br />
+Emb Perl<br />
+PSDK</p></th>
<th><p>MSVC<br />
build.bat<br />
+Emb Perl<br />
+PSDK<br />
+OpenSSL</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>5.5.pre2 - May 15 2009 SVN</p></td>
<td><p>Yes<small><sup>3,4</sup></small></p></td>
<td><p>Yes<small><sup>3,4</sup></small></p></td>
<td><p>Yes<small><sup>3,4</sup></small></p></td>
<td><p>No</p></td>
<td><p>No</p></td>
<td><p>No</p></td>
</tr>
<tr class="even">
<td><p>5.4.2</p></td>
<td><p>Yes<small><sup>3,4</sup></small></p></td>
<td><p>Yes<small><sup>3,4</sup></small></p></td>
<td><p>Yes<small><sup>3,4</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="odd">
<td><p>net-snmp-5.3.1.rc1</p></td>
<td><p>No</p></td>
<td><p>No</p></td>
<td><p>No</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="even">
<td><p>5.2.2.pre2<br />
</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="odd">
<td><p>5.2.1.2</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="even">
<td><p>5.2.1</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="odd">
<td><p>5.1.3.1</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
</tbody>
</table>

Notes:

<div id="PlainTable">

|     |                                                                                    |
|-----|------------------------------------------------------------------------------------|
| 1\. | Microsoft Visual Studio 6.0 SP5, gnu_regex.exe (0.12)                             |
| 2\. | Microsoft Visual Studio 6.0 SP5, Platform SDK February 2003, gnu_regex.exe (0.12) |
| 3\. | Microsoft Visual Studio 2008 SP1 32-bit                                            |
| 4\. | Microsoft Visual Studio 2008 SP1 64-bit                                            |

</div>

------------------------------------------------------------------------

**<u>MinGW:</u>**

<table>
<thead>
<tr class="header">
<th><p>Release</p></th>
<th><p>MinGW<br />
+ MSYS</p></th>
<th><p>MinGW<br />
+ MSYS<br />
+OpenSSL</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>5.4.2</p></td>
<td><p>No<small><sup>3</sup></small></p></td>
<td><p>?</p></td>
</tr>
<tr class="even">
<td><p>5.2.2.pre2<br />
</p></td>
<td><p>Yes<small><sup>2</sup></small></p></td>
<td><p>?</p></td>
</tr>
<tr class="odd">
<td><p>5.2.1.2</p></td>
<td><p>No<small><sup>1,2</sup></small></p></td>
<td><p>?</p></td>
</tr>
<tr class="even">
<td><p>5.2.1</p></td>
<td><p>No<small><sup>1,2</sup></small></p></td>
<td><p>?</p></td>
</tr>
<tr class="odd">
<td><p>5.1.3.1</p></td>
<td><p>No<small><sup>1,2</sup></small></p></td>
<td><p>?</p></td>
</tr>
<tr class="even">
<td><p>5.1.3</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="odd">
<td><p>5.1.2</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
</tbody>
</table>

Notes:

<div id="PlainTable">

|     |                                                        |
|-----|--------------------------------------------------------|
| 1\. | MinGW 3.1.0-1, MSYS 1.0.10                             |
| 2\. | MinGW 4.1 online install - August 14/2005, MSYS 1.0.10 |
| 3\. | MinGW 5.1.4 online install - Sept 21/2008, MSYS 1.0.10 |

</div>

------------------------------------------------------------------------

**<u>Cygwin:</u>**

<table>
<thead>
<tr class="header">
<th><p>Release</p></th>
<th><p>Cygwin</p></th>
<th><p>Cygwin<br />
+SSL</p></th>
<th><p>Cygwin<br />
+SSL<br />
+Perl</p></th>
<th><p>Cygwin<br />
+SSL<br />
+Emb<br />
Perl</p></th>
<th><p>Cygwin<br />
+Perl</p></th>
<th><p>Cygwin<br />
+Emb<br />
Perl</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>5.4.2</p></td>
<td><p>Yes<small><sup>5</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="even">
<td><p>5.2.2.pre2<br />
</p></td>
<td><p>Yes<small><sup>1</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="odd">
<td><p>5.2.1.2</p></td>
<td><p>No<small><sup>1,3</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="even">
<td><p>5.2.1</p></td>
<td><p>No<small><sup>1,3</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>5.1.3.1</p></td>
<td><p>No<small><sup>1,2</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="odd">
<td><p>5.1.3</p></td>
<td><p>No<small><sup>1</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
<tr class="even">
<td><p>5.1.2</p></td>
<td><p>No<small><sup>1</sup></small></p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
<td><p>?</p></td>
</tr>
</tbody>
</table>

Notes:

<div id="PlainTable">

|     |                                           |
|-----|-------------------------------------------|
| 1\. | Cygwin online install - August 12/2005    |
| 2\. | Will compile with patch 1258146           |
| 3\. | Will compile with patch 1258726           |
| 4\. | Cygwin online install - October 7/2005    |
| 5\. | Cygwin online install - September 23/2008 |

</div>

------------------------------------------------------------------------