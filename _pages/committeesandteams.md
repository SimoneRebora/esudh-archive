---
permalink: /committeesandteams/
title: "Steering Committee"
toc: true
toc_label: "Steering Committee"
toc_sticky: true
toc_icon: "calendar"
---
---
The European Summer University in Digital Humanities "Culture and Technology" (ESU DH C&T) is led by a Steering Committee composed of six elected members (staying in charge for two years and coordinated by a chair and a vice-chair), a representative of the current and previous host institution, a student representative, all of which have voting rights, and a series of invited ex-officio and honorary members (non-voting). 

### Chairs

{% assign committee_members = site.data.instructors | where: "steering", true | where: "steering_role", "chair" | sort: "surname" %}
{%- for member in committee_members -%}
{{ member.name }} — *chair* ({{ member.affiliation }})<br>
{%- endfor %}
{% assign committee_members = site.data.instructors | where: "steering", true | where: "steering_role", "vice-chair" | sort: "surname" %}
{%- for member in committee_members -%}
{{ member.name }} — *vice-chair* ({{ member.affiliation }})<br>
{%- endfor %}

### Elected Members

{% assign committee_members = site.data.instructors | where: "steering", true | where: "steering_role", "elected member" | sort: "surname" %}
{%- for member in committee_members -%}
{{ member.name }} ({{ member.affiliation }})<br>
{%- endfor %}

### Local Organizer Representatives

{% assign committee_members = site.data.instructors | where: "steering", true | where: "steering_role", "ESU LO" | sort: "surname" %}
{%- for member in committee_members -%}
{{ member.name }} ({{ member.affiliation }})<br>
{%- endfor %}

### Student Representative

{% assign committee_members = site.data.instructors | where: "steering", true | where: "steering_role", "student representative" | sort: "surname" %}
{%- for member in committee_members -%}
{{ member.name }} ({{ member.affiliation }})<br>
{%- endfor %}

### Honorary and Ex-officio Members (non-voting)

{% assign committee_members = site.data.instructors | where: "steering", true | sort: "surname" %}
{%- for member in committee_members -%}
  {%- if member.steering_role == "honorary member" or member.steering_role == "ex-officio member" -%}
{{ member.name }} — *{{ member.steering_role }}* ({{ member.affiliation }})<br>
  {%- endif -%}
{%- endfor %}