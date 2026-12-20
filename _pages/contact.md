---
layout: academic
title: "Contact"
classes: academic-site
permalink: /contact/
---

<div class="contact-details">
  <p><a href="mailto:soumak.maitra@tifr.res.in">soumak.maitra@tifr.res.in</a><br>
  <a href="mailto:{{ site.author.email | escape }}">{{ site.author.email | escape }}</a></p>
  <address>
    Department of Theoretical Physics<br>
    Tata Institute of Fundamental Research<br>
    Homi Bhabha Road, Mumbai 400005, India
  </address>
  <ul class="profile-links" role="list" aria-label="Scholarly profiles">
    {% for link in site.author.links %}
      <li><a href="{{ link.url | escape }}">{{ link.label | escape }}</a></li>
    {% endfor %}
  </ul>
</div>
