---
title: What A Developer from Each Decade Knows
order: 6
---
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
