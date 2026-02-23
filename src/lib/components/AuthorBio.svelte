<script>
  import { base } from '$app/paths';
  let { photo, name, title, socialUrl } = $props();
</script>

<aside class="author-bio">
  {#if photo}
    <img src={base + photo} alt={name} class="author-photo" />
  {/if}
  <div class="author-content">
    <h4 class="author-name">{name}</h4>
    <p class="author-title">{title}</p>
    {#if socialUrl}
      <a href={socialUrl} class="author-link" target="_blank" rel="noopener noreferrer">
        Visit website
      </a>
    {/if}
  </div>
</aside>

<style>
  .author-bio {
    background-color: var(--color-light-gray);
    padding: var(--spacing-md);
    border-radius: 8px;
    margin: var(--spacing-lg) 0;
    display: flex;
    gap: var(--spacing-md);
    align-items: flex-start;
  }

  .author-photo {
    width: 100px;
    height: 100px;
    border-radius: 50%;
    object-fit: cover;
    flex-shrink: 0;
  }

  .author-content {
    flex: 1;
  }

  .author-name {
    margin: 0 0 var(--spacing-xs) 0;
    font-size: 1.125rem;
    color: var(--color-dark);
    font-weight: 700;
  }

  .author-title {
    margin: 0 0 var(--spacing-sm) 0;
    font-size: 0.9rem;
    color: var(--color-accent);
    text-transform: uppercase;
    letter-spacing: 0.05em;
    font-weight: 600;
  }

  .author-link {
    display: inline-block;
    color: var(--color-accent);
    text-decoration: none;
    font-weight: 600;
    transition: color 0.3s ease;
    border-bottom: 2px solid var(--color-accent);
  }

  .author-link:hover {
    color: var(--color-accent-hover);
    border-bottom-color: var(--color-accent-hover);
  }
</style>
