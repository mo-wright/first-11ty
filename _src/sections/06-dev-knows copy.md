---
title: What A User from Each Decade Knows
order: 6
---
This interactive timeline displays some skills that the average user of a home computer or other personal device would need to know in order to effectively navigate that device, and later, the internet as a whole. Facts stated here aren't necessarily exclusive to the decades they are assigned, however, they are sorted to where those skills were either first introduced OR where they were most relevant to know.

<input type="range" id="timeline" name="Year" min="1980" max="2020" value="1980" step="10">
<p id="decade">1980</p>
<div id="buttonDiv"><button id="tableToggle">View as Table</button></div>
<table id="decadeTable" class="hidden">
<thead>
<tr><th>Decade</th><th>Skills</th></tr>
</thead>
<tbody>
{%- for d in decades %}
<tr><td>{{ d.year }}</td><td>{{ d.text }}</td></tr>
{%- endfor %}
</tbody>
</table>

<script id="decade-data" type="application/json">{{ decades | json }}</script>
<script src="js/timeline.js" defer></script>

<p id="skills">{{ decades[0].text }}</p>
