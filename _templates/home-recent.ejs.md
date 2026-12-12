````{=html}
<!-- Homepage listing: Quarto passes the newest cross-section items here. -->
<section class="home-panel home-recent" aria-labelledby="home-recent-title">
  <h2 class="home-panel-title" id="home-recent-title">recent writing</h2>
  <div class="home-panel-links">
  <% for (const item of items) { %>
    <a class="home-panel-item" href="<%- item.path %>">
      <span class="home-panel-name"><%- item.title %></span>
      <span class="home-panel-meta home-recent-meta"><%- item["writing-type"] || "writing" %> · <%- item.date %></span>
    </a>
  <% } %>
  </div>
  <a class="home-panel-all" href="/writing.html">all writing →</a>
</section>
````
