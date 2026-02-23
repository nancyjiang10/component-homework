<script>
    let {quote, attribution        // The content passed between opening/closing tags
    } = $props();
</script>

<blockquote>
    <p>{quote}</p>
    <cite>{attribution}</cite>
</blockquote>

<style>
    blockquote {
        border-left: 4px solid var(--color-accent);
        padding-left: var(--spacing-md);
        margin-left: 0;
        margin-right: 0;
        font-style: italic;
        color: var(--color-dark);
    }

    blockquote p {
        margin: 0;
    }

    blockquote cite {
        display: block;
        margin-top: var(--spacing-sm);
        text-align: right;
        font-size: 0.875rem;
        color: var(--color-text);
    }
</style>