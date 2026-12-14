<script lang="ts">
  import Navbar from '#lib/Navbar.svelte';
  import { site } from '#lib/site.ts';
</script>

<svelte:head>
  <title>zsk | HTTP 510 test</title>
  <meta name="description" content="An HTTP 510 cat test page." />
  <link rel="canonical" href={`${site.domain}/asd/`} />
</svelte:head>

<Navbar />
<main class="main inner-page">
  <div class="brand brand-inner" aria-label={site.name}><h1>{site.name}</h1></div>
  <h2 class="page-subtitle">HTTP 510 test</h2>
  <img class="error-cat" src="https://http.cat/510" alt="HTTP 510 cat" />
  <p class="bio">HTTP 510 — Not Extended.</p>
</main>
