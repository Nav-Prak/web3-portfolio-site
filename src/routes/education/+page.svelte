<script>
const education = [
  {
    school: 'University of Southern California',
    location: 'Los Angeles, CA',
    degree: 'Master of Science in Computer Science',
    date: 'June 2024 - Present',
    coursework: [
      'CSCI-570: Analysis of Algorithms',
      'CSCI-522: Game Engine Development',
      'CSCI-572: Information Retrieval & Search Engines',
      'CSCI-526: Advanced Mobile Devices and Game Consoles',
      'CSCI-576: Multimedia Systems Design'
    ]
  },
  {
    school: 'College of Engineering Guindy',
    location: 'Chennai, India',
    degree: 'Bachelor of Technology in Information Technology',
    date: 'July 2019 - June 2023',
    roles: [
      'President, Schr0ding3r5 (Cybersecurity wing of ACM-CEG)',
      'Head of Tech, Anna University Student Entrepreneurship Club'
    ]
  }
];
</script>

<section>
  <h2 class="edu-title">Education</h2>
  <div class="edu-list">
    {#each education as edu}
      <div class="edu-card">
        <div class="edu-school">{edu.school}</div>
        <div class="edu-degree">{edu.degree}</div>
        <div class="edu-date">{edu.date}</div>
        <div class="edu-location">{edu.location}</div>
        {#if edu.coursework}
          <div class="edu-section">Relevant Coursework:</div>
          <ul class="edu-items">
            {#each edu.coursework as c}
              <li>{c}</li>
            {/each}
          </ul>
        {/if}
        {#if edu.roles}
          <div class="edu-section">Roles & Leadership:</div>
          <ul class="edu-items">
            {#each edu.roles as r}
              <li>{r}</li>
            {/each}
          </ul>
        {/if}
      </div>
    {/each}
  </div>
  <div class="edu-note">
    <span class="prompt">naveen@portfolio:~/education$</span> <span>Academic log complete.</span>
  </div>
</section>

<style>
.edu-title {
  color: #00ff00;
  font-size: 2rem;
  margin-bottom: 1.5rem;
  font-family: 'Fira Mono', 'Consolas', 'Menlo', monospace;
}
.edu-list {
  display: flex;
  flex-direction: column;
  gap: 2.5rem;
}
.edu-card {
  background: #101412;
  border-left: 3px solid #00ff00;
  padding: 1.2rem 2rem;
  border-radius: 6px;
  box-shadow: 0 2px 8px #0f1a0f44;
  color: #eaffea;
  position: relative;
}
.edu-school {
  color: #00ff00;
  font-weight: bold;
  font-size: 1.2rem;
}
.edu-degree {
  color: #b6ffb6;
  font-size: 1.1rem;
  font-style: italic;
}
.edu-date, .edu-location {
  color: #7fffd4;
  font-size: 1rem;
}
.edu-section {
  color: #39ff14;
  font-size: 1rem;
  margin-top: 0.7rem;
}
.edu-items {
  color: #b6ffb6;
  font-size: 1rem;
  padding-left: 1.2rem;
}
.edu-items li {
  margin-bottom: 0.3rem;
}
.edu-note {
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