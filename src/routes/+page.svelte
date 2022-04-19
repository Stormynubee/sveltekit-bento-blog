<main class="grid">
    <div class="tile intro">
        <h2>Welcome to my blog</h2>
        <p>A Bento Grid layout built with SvelteKit.</p>
    </div>
    <div class="tile posts">
        <h3>Recent Posts</h3>
        <p>No posts loaded yet.</p>
    </div>
</main>
<style>
    .grid {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 1.5rem;
        margin-top: 2rem;
    }
    .tile {
        background-color: #1c1917;
        border: 1px solid #292524;
        border-radius: 16px;
        padding: 2rem;
    }
</style>