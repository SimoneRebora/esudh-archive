---
permalink: /committeesandteams/
title: "Steering Committee"
toc: true
toc_label: "Steering Committee"
toc_sticky: true
toc_icon: "calendar"
---
---
The European Summer University in Digital Humanities "Culture and Technology" (ESU DH C&T) is led by a Steering Committee composed of six elected members (staying in charge for two years), a representative of the current and previous host institution, a student representative, and a series of invited ex-officio and honorary members. 

### Chairs

{% assign committee_members = site.data.instructors | where: "steering", true | where: "steering_role", "Chair" | sort: "surname" %}
{%- for member in committee_members -%}
{{ member.name }} - Chair ({{ member.affiliation }})<br>
{%- endfor %}
{% assign committee_members = site.data.instructors | where: "steering", true | where: "steering_role", "Vice chair" | sort: "surname" %}
{%- for member in committee_members -%}
{{ member.name }} - Vice-chair ({{ member.affiliation }})<br>
{%- endfor %}

### Elected Members

{% assign committee_members = site.data.instructors | where: "steering", true | where: "steering_role", "Elected member" | sort: "surname" %}
{%- for member in committee_members -%}
{{ member.name }} ({{ member.affiliation }})<br>
{%- endfor %}

### Local Organizer Representatives

{% assign committee_members = site.data.instructors | where: "steering", true | where: "steering_role", "ESU LO" | sort: "surname" %}
{%- for member in committee_members -%}
{{ member.name }} ({{ member.affiliation }})<br>
{%- endfor %}

### Student Representative

{% assign committee_members = site.data.instructors | where: "steering", true | where: "steering_role", "Student representative" | sort: "surname" %}
{%- for member in committee_members -%}
{{ member.name }} ({{ member.affiliation }})<br>
{%- endfor %}

### Honorary and Ex-officio Members (non-voting)

{% assign committee_members = site.data.instructors | where: "steering", true | sort: "surname" %}
{%- for member in committee_members -%}
  {%- if member.steering_role == "Honorary member" or member.steering_role == "Ex-officio member" -%}
{{ member.name }} - {{ member.steering_role }} ({{ member.affiliation }})<br>
  {%- endif -%}
{%- endfor %}