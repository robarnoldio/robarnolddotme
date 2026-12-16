---
layout: page
title: Coffee collection
permalink: /coffee/
---

Here's a list of some coffee things in some order, I guess...

{% assign items = site.coffee | sort: "number" %}
{% for coffee in items %}

{{ coffee.number }}: [{{ coffee.name }}]({{ coffee.url }}) purchased {% unless coffee.used %}new {% endunless %} for ${{ coffee.price }}
  
{% endfor %}
