<script>
  let { headline, url } = $props();
</script>

<div class="breaking-alert">
  <span class="breaking-label">BREAKING</span>
  <span class="headline">{headline}</span>
  <a href={url} class="alert-link">Read more →</a>
</div>

<style>
  .breaking-alert {
    background: linear-gradient(135deg, var(--color-accent) 0%, var(--color-cuny-blue-dark) 100%);
    color: var(--color-white);
    padding: var(--spacing-md) var(--spacing-lg);
    display: flex;
    align-items: center;
    gap: var(--spacing-md);
    font-weight: 600;
    box-shadow: 0 2px 8px var(--color-shadow);
    position: sticky;
    top: 0;
    z-index: 50;
  }

  .breaking-label {
    background-color: rgba(255, 255, 255, 0.2);
    padding: 0.25rem 0.75rem;
    border-radius: 3px;
    font-size: 0.75rem;
    font-weight: 900;
    letter-spacing: 0.1em;
    flex-shrink: 0;
    text-transform: uppercase;
  }

  .headline {
    flex: 1;
    font-size: 0.95rem;
    line-height: 1.4;
  }

  .alert-link {
    color: var(--color-white);
    text-decoration: none;
    font-weight: 700;
    white-space: nowrap;
    padding: 0.5rem 1rem;
    border: 1px solid rgba(255, 255, 255, 0.3);
    border-radius: 4px;
    transition: all 0.3s ease;
    flex-shrink: 0;
  }

  .alert-link:hover {
    background-color: rgba(255, 255, 255, 0.1);
    border-color: var(--color-white);
  }

  @media (max-width: 768px) {
    .breaking-alert {
      flex-direction: column;
      gap: var(--spacing-sm);
      align-items: flex-start;
    }

    .alert-link {
      align-self: flex-start;
    }
  }
</style>
