<script lang="ts">
  import { page } from '$app/state';
  import { onMount } from 'svelte';
  import '../styles/global.css';
  import { site } from '#lib/site.ts';
  let { children } = $props();

  onMount(() => {
    if (window.isSecureContext === false && !['/isc', '/isc/'].includes(window.location.pathname)) {
      window.location.replace('/isc/');
    }
  });
</script>

<svelte:head>
  <meta property="og:site_name" content="zskarchive" />
  <meta property="og:type" content="website" />
  <meta property="og:title" content={site.name} />
  <meta property="og:description" content={site.headline} />
</svelte:head>

<div class="site-shell">
  <div class="site-content">
    {@render children()}
  </div>
  {#if page.url.pathname !== '/idk/' && page.url.pathname !== '/idk'}
    <footer class="site-footer">
      <span>zsk @ 2026</span>
      <span>forked from: <a href="https://pearoo.dev" target="_blank" rel="noopener noreferrer">pearoo.dev</a></span>
    </footer>
  {/if}
</div>
