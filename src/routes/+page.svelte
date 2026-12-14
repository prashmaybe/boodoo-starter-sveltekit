<script>
  import 'boodoo/css';
  import 'haticons/css';
  import { createDisclosureStore } from 'boodoo/svelte';

  const panel = createDisclosureStore();
</script>

<main class="container py-3">
  <div class="card p-2">
    <h1 class="fs-2xl mb-1">
      <i class="hi-bolt" aria-hidden="true"></i>
      <span>Boodoo + SvelteKit</span>
    </h1>
    <p class="text-muted mb-2">
      <span>SvelteKit starter with Boodoo CSS and boodoo/svelte stores.</span>
    </p>
    <div>
      <button type="button" class="btn btn-primary" onclick={panel.toggle}>
        <span>{$panel ? 'Hide' : 'Show'}</span>
      </button>
    </div>
    {#if $panel}
      <div class="alert alert-success mt-1">
        <span>Powered by boodoo/svelte createDisclosureStore()</span>
      </div>
    {/if}
  </div>
</main>
