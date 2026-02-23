<script>
  let { thumbnail, headline, url } = $props();
</script>

<a href={url} class="story-card">
  {#if thumbnail}
    <img src={thumbnail} alt={headline} class="story-thumbnail" />
  {/if}
  <div class="story-content">
    <h3 class="story-headline">{headline}</h3>
    <span class="read-more">Read more →</span>
  </div>
</a>

<style>
  .story-card {
    display: flex;
    gap: var(--spacing-md);
    background-color: var(--color-white);
    border: 1px solid var(--color-border);
    border-radius: 8px;
    overflow: hidden;
    text-decoration: none;
    transition: all 0.3s ease;
    color: inherit;
  }

  .story-card:hover {
    border-color: var(--color-accent);
    box-shadow: 0 4px 12px var(--color-shadow);
    transform: translateY(-2px);
  }

  .story-thumbnail {
    width: 200px;
    height: 150px;
    object-fit: cover;
    flex-shrink: 0;
  }

  .story-content {
    padding: var(--spacing-md);
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    flex: 1;
  }

  .story-headline {
    margin: 0 0 var(--spacing-sm) 0;
    font-size: 1.1rem;
    font-weight: 700;
    line-height: 1.3;
    color: var(--color-dark);
  }

  .story-card:hover .story-headline {
    color: var(--color-accent);
  }

  .read-more {
    font-size: 0.875rem;
    color: var(--color-accent);
    font-weight: 600;
    display: inline-block;
    margin-top: auto;
  }

  @media (max-width: 768px) {
    .story-card {
      flex-direction: column;
    }

    .story-thumbnail {
      width: 100%;
      height: auto;
      aspect-ratio: 16 / 9;
    }
  }
</style>
