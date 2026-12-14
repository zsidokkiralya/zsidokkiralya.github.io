<script lang="ts">
  import Navbar from '#lib/Navbar.svelte';
  import { site } from '#lib/site.ts';
</script>

<svelte:head>
  <title>zsk | insecure connection</title>
  <meta name="description" content="Insecure connection notice." />
  <link rel="canonical" href={`${site.domain}/isc/`} />
</svelte:head>

<Navbar />
<main class="main inner-page">
  <div class="brand brand-inner" aria-label={site.name}><h1>{site.name}</h1></div>
  <h2 class="page-subtitle">insecure connection</h2>
  <img class="error-cat" src="https://http.cat/510" alt="HTTP 510 cat" />
  <p class="bio">This page is a warning, not proof of a security issue.</p>
</main>
<footer class="isc-note">
  If you opened <code>/isc</code> yourself while on HTTPS, your connection is probably safe. If this page appeared unexpectedly, something may be wrong.
</footer>
