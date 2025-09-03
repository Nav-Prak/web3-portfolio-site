<script>
// Navigation sections for the portfolio
const nav = [
  { name: 'About', href: '/' },
  { name: 'Skills', href: '/skills' },
  { name: 'Experience', href: '/experience' },
  { name: 'Projects', href: '/projects' },
  { name: 'Security', href: '/security' },
  { name: 'Education', href: '/education' },
  { name: 'Contact', href: '/contact' }
];
</script>

<div class="terminal-bg">
  <nav class="terminal-nav">
    <span class="terminal-title">naveen@portfolio:~$</span>
    {#each nav as item}
      <a class="terminal-link" href={item.href}>{item.name}</a>
    {/each}
  </nav>
  <main class="terminal-main">
    <slot />
  </main>
</div>

<style>
.terminal-bg {
  min-height: 100vh;
  background: #181c1b;
  color: #b6ffb6;
  font-family: 'Fira Mono', 'Consolas', 'Menlo', monospace;
  display: flex;
  flex-direction: column;
}
.terminal-nav {
  background: #101412;
  padding: 0.75rem 1.5rem;
  display: flex;
  align-items: center;
  gap: 1.5rem;
  border-bottom: 2px solid #2e3c2f;
  box-shadow: 0 2px 0 #0f1a0f;
}
.terminal-title {
  color: #00ff00;
  font-weight: bold;
  margin-right: 2rem;
  letter-spacing: 0.05em;
}
.terminal-link {
  color: #b6ffb6;
  text-decoration: none;
  padding: 0.25rem 0.75rem;
  border-radius: 4px;
  transition: background 0.2s, color 0.2s;
}
.terminal-link:hover {
  background: #223322;
  color: #00ff00;
}
.terminal-main {
  flex: 1;
  padding: 2rem 5vw 2rem 5vw;
  max-width: 900px;
  margin: 0 auto;
  width: 100%;
}
</style> 