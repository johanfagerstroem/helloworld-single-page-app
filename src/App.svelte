<script lang="ts">
  const greeting: string = 'Hello World'
</script>

<main>
  <h1>
    <span class="wave" aria-hidden="true">👋</span>
    <span class="text">{greeting}</span>
  </h1>
</main>

<style>
  main {
    min-height: 100vh;
    display: grid;
    place-items: center;
    background: radial-gradient(circle at 30% 20%, #2a1b4d, #0d0a1a 70%);
  }

  h1 {
    display: flex;
    align-items: center;
    gap: 0.4em;
    margin: 0;
    font-size: clamp(2.5rem, 9vw, 6rem);
    font-weight: 800;
    letter-spacing: -0.02em;
    animation: rise 0.8s ease-out both;
  }

  .text {
    background: linear-gradient(90deg, #ff3e00, #ffb800, #3ecfff, #ff3e00);
    background-size: 300% 100%;
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    animation: shimmer 6s linear infinite;
  }

  .wave {
    display: inline-block;
    transform-origin: 70% 70%;
    animation: wave 2.4s ease-in-out infinite;
  }

  @keyframes rise {
    from { opacity: 0; transform: translateY(1rem); }
    to { opacity: 1; transform: none; }
  }

  @keyframes shimmer {
    to { background-position: 300% 0; }
  }

  @keyframes wave {
    0%, 60%, 100% { transform: rotate(0deg); }
    10%, 30% { transform: rotate(14deg); }
    20% { transform: rotate(-8deg); }
    40% { transform: rotate(-4deg); }
    50% { transform: rotate(10deg); }
  }

  @media (prefers-reduced-motion: reduce) {
    h1, .text, .wave { animation: none; }
  }
</style>
