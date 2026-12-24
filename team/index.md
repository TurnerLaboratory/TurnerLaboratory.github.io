---
title: Lab members
nav:
  order: 3
  tooltip: Lab members
---
# The Lab



# {% include icon.html icon="fa-solid fa-users" %}Current lab members

{% include list.html data="members" component="portrait" filter="role == 'pi'" %}
{% include list.html data="members" component="portrait" filter="role == 'mgr'" %}
{% include list.html data="members" component="portrait" filter="role == 'tech'" %}
{% include list.html data="members" component="portrait" filter="role == 'phd'" %}
{% include list.html data="members" component="portrait" filter="role == 'ms'" %}
{% include list.html data="members" component="portrait" filter="role == 'undergrad'" %}

<!-- {% include list.html data="members" component="portrait" filters="role != ^(?!.*\b(pi|mgr|phd|ms|tech|alum)\b).*$" %} -->

# {% include icon.html icon="fa-solid fa-hand-peace" %}Lab alumni
{% include alumni-list.html style="card"%}

{% include figure.html image="images/lab_bouldering.jpeg" caption="Lab photo July 2026 - bouldering!" %}
