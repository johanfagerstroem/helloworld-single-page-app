<script lang="ts">
  interface Star {
    x: number
    y: number
    size: number
    delay: number
  }

  interface Burst {
    id: number
    x: number
    y: number
    dx: number
    dy: number
    emoji: string
  }

  const greeting: string = 'Hello World'
  const emojis: string[] = ['✨', '🎉', '🌟', '💫', '🚀', '🧡']

  const stars: Star[] = Array.from({ length: 80 }, () => ({
    x: Math.random() * 100,
    y: Math.random() * 100,
    size: Math.random() * 2 + 1,
    delay: Math.random() * 4,
  }))

  let glow = $state({ x: 50, y: 50 })
  let bursts: Burst[] = $state([])
  let nextId = 0

  function track(event: PointerEvent): void {
    glow = {
      x: (event.clientX / window.innerWidth) * 100,
      y: (event.clientY / window.innerHeight) * 100,
    }
  }

  function celebrate(event: MouseEvent): void {
    const pieces: Burst[] = Array.from({ length: 12 }, (_, i) => {
      const angle = (i / 12) * Math.PI * 2
      const distance = 80 + Math.random() * 60
      return {
        id: nextId++,
        x: event.clientX,
        y: event.clientY,
        dx: Math.cos(angle) * distance,
        dy: Math.sin(angle) * distance,
        emoji: emojis[Math.floor(Math.random() * emojis.length)],
      }
    })
    bursts = [...bursts, ...pieces]
    const ids = new Set(pieces.map((p) => p.id))
    setTimeout(() => {
      bursts = bursts.filter((b) => !ids.has(b.id))
    }, 1000)
  }
</script>

<svelte:window onpointermove={track} onclick={celebrate} />

<main
  style:--glow-x="{glow.x}%"
  style:--glow-y="{glow.y}%"
>
  {#each stars as star}
    <span
      class="star"
      style:left="{star.x}%"
      style:top="{star.y}%"
      style:width="{star.size}px"
      style:height="{star.size}px"
      style:animation-delay="{star.delay}s"
    ></span>
  {/each}

  <div class="content">
    <h1>
      <span class="wave" aria-hidden="true">👋</span>
      <span class="text">{greeting}</span>
    </h1>
    <p class="hint">Click anywhere to celebrate</p>
  </div>

  {#each bursts as b (b.id)}
    <span
      class="burst"
      aria-hidden="true"
      style:left="{b.x}px"
      style:top="{b.y}px"
      style:--dx="{b.dx}px"
      style:--dy="{b.dy}px"
    >{b.emoji}</span>
  {/each}
</main>

<style>
  main {
    position: relative;
    min-height: 100vh;
    display: grid;
    place-items: center;
    overflow: hidden;
    cursor: pointer;
    user-select: none;
    background:
      radial-gradient(
        circle at var(--glow-x) var(--glow-y),
        rgba(255, 62, 0, 0.25),
        transparent 35%
      ),
      radial-gradient(circle at 30% 20%, #2a1b4d, #0d0a1a 70%);
  }

  .star {
    position: absolute;
    border-radius: 50%;
    background: white;
    opacity: 0.2;
    animation: twinkle 4s ease-in-out infinite;
  }

  .content {
    position: relative;
    text-align: center;
  }

  h1 {
    display: flex;
    align-items: center;
    gap: 0.4em;
    margin: 0;
    font-size: clamp(2.5rem, 9vw, 6rem);
    font-weight: 800;
    letter-spacing: -0.02em;
    animation: rise 0.8s ease-out both, float 5s ease-in-out 0.8s infinite;
  }

  .text {
    background: linear-gradient(90deg, #ff3e00, #ffb800, #3ecfff, #ff3e00);
    background-size: 300% 100%;
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    filter: drop-shadow(0 0 24px rgba(255, 120, 0, 0.35));
    animation: shimmer 6s linear infinite;
  }

  .wave {
    display: inline-block;
    transform-origin: 70% 70%;
    animation: wave 2.4s ease-in-out infinite;
  }

  .hint {
    margin: 1.5rem 0 0;
    color: rgba(255, 255, 255, 0.55);
    font-size: 1rem;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    animation: rise 0.8s ease-out 0.4s both;
  }

  .burst {
    position: fixed;
    font-size: 1.5rem;
    pointer-events: none;
    transform: translate(-50%, -50%);
    animation: burst 1s ease-out forwards;
  }

  @keyframes rise {
    from { opacity: 0; transform: translateY(1rem); }
    to { opacity: 1; transform: none; }
  }

  @keyframes float {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-0.6rem); }
  }

  @keyframes shimmer {
    to { background-position: 300% 0; }
  }

  @keyframes twinkle {
    0%, 100% { opacity: 0.2; }
    50% { opacity: 0.9; }
  }

  @keyframes burst {
    from { opacity: 1; transform: translate(-50%, -50%) scale(0.6); }
    to {
      opacity: 0;
      transform: translate(calc(-50% + var(--dx)), calc(-50% + var(--dy))) scale(1.2) rotate(180deg);
    }
  }

  @keyframes wave {
    0%, 60%, 100% { transform: rotate(0deg); }
    10%, 30% { transform: rotate(14deg); }
    20% { transform: rotate(-8deg); }
    40% { transform: rotate(-4deg); }
    50% { transform: rotate(10deg); }
  }

  @media (prefers-reduced-motion: reduce) {
    h1, .text, .wave, .star, .hint, .burst { animation: none; }
    .burst { display: none; }
  }
</style>
