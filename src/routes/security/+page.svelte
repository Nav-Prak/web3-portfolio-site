<script>
const security = [
  {
    type: 'CVE',
    id: 'CVE-2022-0501',
    desc: 'Zero-day vulnerability discovered and reported.',
    img: null
  },
  {
    type: 'CVE',
    id: 'CVE-2024-25723',
    desc: 'Zero-day vulnerability discovered and reported.',
    img: null
  },
  {
    type: 'Hall of Fame',
    org: 'Google',
    desc: 'Critical security flaw reported. Listed in Google Hall of Fame.',
    img: '/img/google.png'
  },
  {
    type: 'Bug Bounty',
    org: 'Morgan Stanley',
    desc: 'Critical security flaw responsibly disclosed.',
    img: '/img/ms.png'
  },
  {
    type: 'Bug Bounty',
    org: 'Paytm',
    desc: 'Critical security flaw responsibly disclosed.',
    img: null
  },
  {
    type: 'Bug Bounty',
    org: 'Sony',
    desc: 'Critical security flaw responsibly disclosed.',
    img: null
  },
  {
    type: 'Bug Bounty',
    org: 'USPS',
    desc: 'Critical security flaw responsibly disclosed.',
    img: null
  },
  {
    type: 'Bug Bounty',
    org: 'Adobe',
    desc: 'Critical security flaw responsibly disclosed.',
    img: null
  },
  {
    type: 'Bug Bounty',
    org: 'Red Bull',
    desc: 'Critical security flaw responsibly disclosed.',
    img: null
  },
  {
    type: 'Bug Bounty',
    org: 'LibreOffice',
    desc: 'Critical security flaw responsibly disclosed.',
    img: '/img/h1.png'
  }
];
</script>

<section>
  <h2 class="security-title">Security & Responsible Disclosure</h2>
  <div class="security-log">
    {#each security as entry}
      <div class="security-entry {entry.type.toLowerCase().replace(' ', '-')}">
        <span class="security-type">[{entry.type}]</span>
        {#if entry.id}<span class="security-id">{entry.id}</span>{/if}
        {#if entry.org}<span class="security-org">{entry.org}</span>{/if}
        <span class="security-desc">{entry.desc}</span>
        {#if entry.img}
          <img class="security-img" src={entry.img} alt={entry.org + ' logo'} />
        {/if}
      </div>
    {/each}
  </div>
  <div class="security-note">
    <span class="prompt">naveen@portfolio:~/security$</span> <span>See also: <a href="/experience">Experience</a> for GSoC and engineering work.</span>
  </div>
</section>

<style>
.security-title {
  color: #00ff00;
  font-size: 2rem;
  margin-bottom: 1.5rem;
  font-family: 'Fira Mono', 'Consolas', 'Menlo', monospace;
}
.security-log {
  display: flex;
  flex-direction: column;
  gap: 1.2rem;
  margin-bottom: 2rem;
}
.security-entry {
  background: #101412;
  border-left: 3px solid #00ff00;
  padding: 1rem 1.5rem;
  border-radius: 6px;
  box-shadow: 0 2px 8px #0f1a0f44;
  color: #eaffea;
  font-size: 1rem;
  display: flex;
  gap: 1.2rem;
  align-items: center;
}
.security-type {
  color: #39ff14;
  font-weight: bold;
}
.security-id {
  color: #7fffd4;
  font-size: 1rem;
}
.security-org {
  color: #00ff00;
  font-size: 1rem;
}
.security-desc {
  color: #b6ffb6;
  font-size: 1rem;
}
.security-img {
  max-width: 48px;
  max-height: 48px;
  border: 2px solid #00ff00;
  border-radius: 4px;
  background: #181c1b;
  margin-left: 0.5rem;
}
.security-note {
  color: #00ff00;
  font-family: inherit;
  font-size: 1.1rem;
  margin-top: 2.5rem;
}
.prompt {
  font-weight: bold;
  letter-spacing: 0.03em;
}
</style> 