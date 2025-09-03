<script>
const jobs = [
  {
    org: 'Google Summer of Code (OWASP OWTF)',
    location: 'Remote, California',
    title: 'Contributor',
    date: 'June 2025 - Present',
    highlights: [
      'Modernizing OWASP Offensive Web Testing Framework (OWTF) MITM-proxy as a GSoC participant.',
      'Implemented TLS interception via Tornado/OpenSSL for live HTTP(S) request/response tampering.',
      'Developed robust, test-covered proxy component integrated with OWTF plugin/reporting infrastructure.'
    ],
    featured: true
  },
  {
    org: 'Intel',
    location: 'Bangalore, India',
    title: 'Software Development Engineer',
    date: 'July 2023 - February 2024',
    highlights: [
      'Modernized C# applications from .NET Framework to .NET 8, contributing to critical functionality.',
      'Achieved 300K+ man hours productivity savings via chatbot enhancements and data refinement.',
      'Earned Q4\'23 IT EOG Award for impact.'
    ]
  },
  {
    org: 'Intel',
    location: 'Bangalore, India',
    title: 'Undergraduate Technical Intern',
    date: 'January 2023 - June 2023',
    highlights: [
      'Resolved long-pending issues, reducing tickets by 100% for key applications.',
      'Delivered innovative solutions, exceeding expectations and driving business outcomes.'
    ]
  }
];
</script>

<section>
  <h2 class="exp-title">Experience</h2>
  <div class="exp-timeline">
    {#each jobs as job}
      <div class="exp-job {job.featured ? 'exp-featured' : ''}">
        <div class="exp-header">
          <span class="exp-org">{job.org}</span>
          <span class="exp-title-role">{job.title}</span>
          <span class="exp-date">{job.date}</span>
          <span class="exp-location">{job.location}</span>
        </div>
        <ul class="exp-highlights">
          {#each job.highlights as item}
            <li>{item}</li>
          {/each}
        </ul>
      </div>
    {/each}
  </div>
  <div class="exp-note">
    <span class="prompt">naveen@portfolio:~/experience$</span> <span>See also: <a href="/security">Security</a> for bug bounty & CVE work.</span>
  </div>
</section>

<style>
.exp-title {
  color: #00ff00;
  font-size: 2rem;
  margin-bottom: 1.5rem;
  font-family: 'Fira Mono', 'Consolas', 'Menlo', monospace;
}
.exp-timeline {
  display: flex;
  flex-direction: column;
  gap: 2.5rem;
}
.exp-job {
  background: #101412;
  border-left: 3px solid #00ff00;
  padding: 1.2rem 2rem;
  border-radius: 6px;
  box-shadow: 0 2px 8px #0f1a0f44;
  color: #eaffea;
  position: relative;
}
.exp-featured {
  border-left: 3px solid #39ff14;
  box-shadow: 0 0 12px #00ff0044;
}
.exp-header {
  display: flex;
  flex-wrap: wrap;
  gap: 1.5rem;
  align-items: baseline;
  margin-bottom: 0.7rem;
}
.exp-org {
  color: #00ff00;
  font-weight: bold;
  font-size: 1.1rem;
}
.exp-title-role {
  color: #b6ffb6;
  font-size: 1.1rem;
  font-style: italic;
}
.exp-date, .exp-location {
  color: #7fffd4;
  font-size: 1rem;
}
.exp-highlights {
  margin-top: 0.5rem;
  padding-left: 1.2rem;
  color: #eaffea;
  font-size: 1rem;
}
.exp-highlights li {
  margin-bottom: 0.4rem;
}
.exp-note {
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