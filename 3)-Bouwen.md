Ik heb deze website gebouwd met Node, EJS en Directus.

Alle server logica staat in server.js. Hier heb ik twee routes aangemaakt, namelijk een favorieten pagina en een detail pagina. De detail pagina komt echter in latere sprints pas, dus het is de favorieten pagina waar ik deze sprint op gefocust heb.

Via EJS heb ik deze pagina vervolgens gebouwd. Eerst render ik een header uit een aparte partial:

```html
<header>
  <nav>
    <ul class="nav">
      <div class="nav-left">
        <li class="li-logo">
          <a href="/"><img src="./assets/logo.svg" class="logo" /></a>
        </li>
        <li><a href="/">Kopen</a></li>
        <li><a href="/about">Huren</a></li>
        <li><a href="/contact">Verkopen</a></li>
      </div>
      <div class="nav-right">
        <li>
          <a href="/users">
            <img src="./assets/icons/house.svg"/>
            <span>Mijn Huis</span>
          </a>
        </li>
        <li>
          <a href="/profile">
            <img src="./assets/icons/profile.svg"/>
            <span>Robin</span>
          </a>
        </li>
      </div>
    </ul>
  </nav>
</header>
```

Hierna render ik binnen een unordered list voor ieder huis een aparte `house-card` partial.
Deze partial ziet er als volgt uit:

```html
<li class="house-card">
  <a href="/house/<%= house.id %>">
    <img
      src="https://fdnd-agency.directus.app/assets/<%= house.poster_image %>"
      alt="<%= house.title %>"
    />
    <div>
      <h2><%= house.street %> <%= house.house_nr %></h2>
      <span>
        <% if (house.summary) { %> 
          <%= house.summary %> 
        <% } else { %> 
          Geen samenvatting beschikbaar 
        <% } %>
      </span>
      <span class="price">€<%= house.price %></span>
      <span class="underlined">Bekijken</span>
    </div>
  </a>
</li>
```

Ik toon hiermee voor ieder huis een card, waarin de belangrijkste informatie getoond wordt. Ook toon ik de foto via Directus die aan het huis gekoppeld is.