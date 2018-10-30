## CLARITY Data Package (General)

The following is a list of attributes contained in the general part of the descriptor.

<table style='font-family:"Courier New", Courier, monospace; font-size:40%'>
<thead>
<tr>
<th colspan="3">Attribute</th>
<th colspan="2">Obligation / Condition</th>
<th rowspan="2">Description</th>
</tr>
<tr>
<th>Name</th>
<th>Type</th>
<th>Multiplicity</th>
<th>FrictionlessData</th>
<th>CSIS</th>
</tr>
</thead>
<tbody>
<tr>
<td><i><b>name</b></i></td>
<td>Character string without length restriction</td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td>A short url-usable (and preferably human-readable) name of the package. This MUST be lower-case and contain only alphanumeric characters along with ""."", ""_"" or ""-"" characters. It will function as a unique identifier and therefore SHOULD be unique in relation to any registry in which this package will be deposited (and preferably globally unique).
 
The name SHOULD be invariant, meaning that it SHOULD NOT change when a data package is updated, unless the new package version should be considered a distinct package, e.g. due to significant changes in structure or interpretation. Version distinction SHOULD be left to the version property. As a corollary, the name also SHOULD NOT include an indication of time range covered.</td>
</tr>
<tr>
<td><i><b>id</b></i></td>
<td>Character string without length restriction</td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td>
A property reserved for globally unique identifiers. 

A common usage pattern for Data Packages is as a packaging format within the bounds of a system or platform. In these cases, a unique identifier for a package is desired for common data handling workflows, such as updating an existing package. While at the level of the specification, global uniqueness cannot be validated, consumers using the id property MUST ensure identifiers are globally unique.
 
For the CSIS, we propose to use URLs as a means for ensuring gloabal uniqueness of the data package id. Taking as basis the Identifier String in Data Package Identifier specification (https://frictionlessdata.io/specs/data-package-identifier/#identifier-string), the following examples would be valid data package identifiers :
<ul>
<li>A URL that points directly to the datapackage.json file: http://data.myclimateservice.eu/datapackages/clarity-dc4.json
<li>A URL that points directly to the datapackage: http://github.com/clarity-h2020/datapackages/clarity-dc4 
<li>A GitHub URL: http://github.com/clarity-h2020/datapackages/clarity-dc4 
</ul>

Note 1: The 4th example provided in https://frictionlessdata.io/specs/data-package-identifier/#identifier-string (i.e., using the name of the dataset in the Core Datasets registry) would not be supported as it is not a URL, although it would be valid to use something like this (as it is a URL): https://datahub.io/core/clarity-dc4/datapackage.json

Note 2: for the sake of coherence, the "name" attribute value MUST be the same as in the id (according to the examples above, "name" attribute value would "clarity-dc4".

Note 3: adding versioning to the url (pending)</td>
</tr>
<tr>
<td><i><b>version</b></i></td>
<td>Character string</td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td>A version string identifying the version of the package. It should conform to the Semantic Versioning requirements (http://semver.org/) and should follow the Data Package Version pattern (https://frictionlessdata.io/specs/patterns/#data-package-version): MAJOR.MINOR.PATCH (e.g., 1.0.0)</td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td></td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
<tr>
<td><i><b></b></i></td>
<td>Character string without length restriction</td>
<td>0/1</td>
<td>OPTIONAL</td>
<td>MANDATORY</td>
<td></td>
</tr>
</tbody>
</table>