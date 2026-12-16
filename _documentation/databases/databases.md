---
layout: default
title: Databases
toc: true
---

# GEMC Databases

Save your setup once and reuse it with different beams. You can also keep several versions of a detector
and compare them without rebuilding the GEMC executable.

The database stores the following parts of your setup.

- Geant4 volumes
- Imported CAD geometry
- Materials, including optical properties
- Optical surfaces
- Sensitivity parameters

The supported databases are:

 <ul>
	{% for db in site.data.supported_db %}
	<li> <b>{{ db.name}}</b>: 
 		<ul>
			<li> {{ db.description }}</li>
			<li> {{ db.detail }}</li>
			<li> Created by default: {{ db.default }}<br/><br/></li>
 		</ul>
	</li>
	{% endfor %}
</ul>


