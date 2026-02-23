<script>
  let { title, text, buttonText, buttonUrl } = $props();
</script>

<aside class="promo-box">
  <h3>{title}</h3>
  <p>{text}</p>
  <a href={buttonUrl} class="cta-button">{buttonText}</a>
</aside>

<style>
  .promo-box {
    background-color: var(--color-light-gray);
    border-left: 4px solid var(--color-accent);
    padding: var(--spacing-md);
    margin: var(--spacing-lg) 0;
    border-radius: 4px;
  }

  .promo-box h3 {
    margin-top: 0;
    margin-bottom: var(--spacing-sm);
    color: var(--color-accent);
    font-size: 1.25rem;
  }

  .promo-box p {
    margin-bottom: var(--spacing-md);
    line-height: 1.6;
    color: var(--color-text);
  }

  .cta-button {
    display: inline-block;
    background-color: var(--color-accent);
    color: var(--color-white);
    padding: var(--spacing-sm) var(--spacing-lg);
    font-size: 1.125rem;
    text-decoration: none;
    border-radius: 4px;
    font-weight: 700;
    transition: background-color 0.3s ease;
  }

  .cta-button:hover {
    background-color: var(--color-accent-hover);
  }
</style>
