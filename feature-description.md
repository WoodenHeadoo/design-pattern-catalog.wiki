Description of features extracted from design pattern - post candidate pairs.
<table>
<tr>
<td><b>Feature Name</b></td>
<td><b>Value</b></td>
<td><b>Description</b></td>
</tr>
<tr>
<td>DPNameFlag</td>
<td>{0,1}</td>
<td>whether the design pattern name (or aliases) in the post is followed by the string "[^a-z]pattern", where "[^a-z]" represents a character but not a letter</td>
</tr>
<tr>
<td>DPStrFlag</td>
<td>{0,1}</td>
<td>whether the string "design[^a-z]pattern" or "architectural[^a-z]pattern" appears in the same sentence where the design pattern name (or aliases) appears</td>
</tr>
<tr>
<td>DPTagFlag</td>
<td>{0,1}</td>
<td>whether the post has a tag which is relevant to the design pattern</td>
</tr>
<tr>
<td>DPStrNum</td>
<td>Integer</td>
<td>the number of occurrences of the string "design[^a-z]pattern" or "architectural[^a-z]pattern" in the post</td>
</tr>
<tr>
<td>DPNameNum</td>
<td>Integer</td>
<td>the total number of occurrences of the design pattern name (or aliases) in all Stack Overflow posts (this feature roughly indicates whether the design pattern name is a specific term or a general term)</td>
</tr>
</table>