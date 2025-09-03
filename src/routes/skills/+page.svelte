<script>
const skills = {
  'Programming Languages': [
    'Python', 'C', 'C++', 'C#', '.NET', 'Bash', 'Java', 'SQL', 'Lua', 'Swift', 'Angular', 'JavaScript'
  ],
  'Tools & Technologies': [
    'Burp Suite', 'Linux', 'OSINT Gathering', 'Bug Hunting', 'AWS', 'Azure', 'Kubernetes', 'Git', 'Docker', 'PyQT'
  ],
  'AI & ML Tools': [
    'Retrieval-Augmented Generation (RAG)', 'Large Language Models (LLMs)', 'Ollama', 'Numpy', 'Pandas', 'Matplotlib'
  ]
};
</script>

<section>
  <h2 class="skills-title">Skills</h2>
  <div class="skills-blocks">
    {#each Object.entries(skills) as [category, items]}
      <div class="skills-block">
        <div class="skills-cat">{category}</div>
        <ul class="skills-list">
          {#each items as skill}
            <li>{skill}</li>
          {/each}
        </ul>
      </div>
    {/each}
  </div>
  <div class="skills-note">
    <span class="prompt">naveen@portfolio:~/skills$</span> <span>System scan complete. All modules operational.</span>
  </div>
</section>

<style>
.skills-title {
  color: #00ff00;
  font-size: 2rem;
  margin-bottom: 1.5rem;
  font-family: 'Fira Mono', 'Consolas', 'Menlo', monospace;
}
.skills-blocks {
  display: flex;
  flex-wrap: wrap;
  gap: 2.5rem;
  margin-bottom: 2rem;
}
.skills-block {
  background: #101412;
  border-left: 3px solid #00ff00;
  padding: 1.2rem 2rem;
  border-radius: 6px;
  box-shadow: 0 2px 8px #0f1a0f44;
  color: #eaffea;
  min-width: 260px;
  flex: 1 1 260px;
}
.skills-cat {
  color: #00ff00;
  font-weight: bold;
  font-size: 1.1rem;
  margin-bottom: 0.7rem;
}
.skills-list {
  color: #b6ffb6;
  font-size: 1rem;
  padding-left: 1.2rem;
}
.skills-list li {
  margin-bottom: 0.3rem;
}
.skills-note {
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