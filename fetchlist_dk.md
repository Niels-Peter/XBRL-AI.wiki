| _def fetchlist_dk(cvrnummer, date='dd', reports='AARSRAPPORT', style='dict')_ | [source](https://github.com/Niels-Peter/XBRL-AI/blob/master/xbrl_standard/xbrl_ai_dk.py)] |
|----------------------------------------------------------------------------:|------|

Get metadata for 1 to many XBRL-instances in the Danish Business Authority's XBRL cloud.

<table>
<tbody>
<tr>
<td VALIGN=TOP><strong>Parameters</strong></td>
<td><p><b>cvrnummer</b>: string, length 8</p>
<blockquote>Number in The Danish Central Business Register</blockquote>
<p><b>date</b>: string, optional, (default='dd')</p>
<blockquote>Date of the wanted report. If there is no eport for the date, the lastest reports before the date will be returned. </blockquote>
<blockquote>Format: 'YYYY-MM-DD' e.g. '2016-12-31'</blockquote>
<p><b>reports</b>: string, optional, (default='AARSRAPPORT')</p>
<blockquote> textstring to select all or a subset of typed of reports</blockquote>
<blockquote>'AARSRAPPORT': Default, only annual reports<br>'ALL': include all. </blockquote>
<p><b>style</b>: string, optional, (default='dict')</p>
<blockquote>style of the return statement</blockquote>
<blockquote>'dict': Returns óne report<br>'list': Returns a list over all reports<br>
'json': Returnere returns a list in json-format<br>'request': Returns a list in raw text</blockquote>
</td>
</tr>
<tr>
<td VALIGN=TOP><strong>Returns</strong></td>
<td>
<b>dictionary or list of data</b>:</p>
<blockquote>
'_id': uniq identifier in the report index.<br>
'dokumentType': Type of report.<br>
'dokumentUrl': Url for the dokument in the cloud.<br>
'offentliggoerelsesTidspunkt': Time of publication of report.<br>
'offentliggoerelsestype': Type of publication.<br>
'omgoerelse': 'Overturn: True/False<br>
'regNummer': Greenland business number (if one)<br>
'sagsNummer': Case number in Danish Business Authority<br>
'startDato': Start date of report<br>
'slutDato': End date of report<br>
</blockquote>
</td>
</tr>
</tbody>
</table>




[Sample code](https://github.com/Niels-Peter/XBRL-AI/blob/master/example/test_xbrl_ai_dk.py)</strong></td>

