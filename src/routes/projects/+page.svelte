<script>
const projects = [
  {
    name: 'LLM Simulator',
    org: 'Information Sciences Institute, USC',
    desc: 'Interactive LLM-based simulator to model social networks and agent interactions for behavioral research. GUI for custom simulations and scalable experimentation.',
    tech: ['Python', 'LLMs', 'GUI'],
    img: null
  },
  {
    name: 'Survival Puzzle Game',
    desc: '2D top-down survival game in Unity (C#). Players collect batteries to power a flashlight and avoid monsters. Custom UI, notifications, and win/game over logic.',
    tech: ['Unity', 'C#', '2D Physics'],
    img: '/img/bugc.png', // Placeholder for game screenshot
    video: null // Placeholder for game dev video
  },
  {
    name: 'Enhanced Game Engine Development',
    desc: 'Enhanced Prime Engine (CSCI-522) with refined physics, network-based asset loading, and navigation meshes for improved NPC pathfinding.',
    tech: ['Prime Engine', 'C++', 'Networking'],
    img: '/img/zeroday.png', // Example engine screenshot
    video: null // Placeholder for game dev video
  },
  {
    name: 'Search and Information Retrieval',
    desc: 'Multithreaded web crawlers, search engine evaluators, and inverted indices. Used LLMs and RAG frameworks to enhance query accuracy and scalability.',
    tech: ['Python', 'RAG', 'LLMs'],
    img: '/img/intigriti.png'
  },
  {
    name: 'Precision Agriculture with Drone Imagery',
    desc: 'Advanced crop and pasture monitoring using drone imagery and analysis techniques.',
    tech: ['Imaging', 'Python'],
    img: '/img/ms.png'
  }
];
</script>

<section>
  <h2 class="projects-title">Projects</h2>
  <div class="projects-list">
    {#each projects as project}
      <div class="project-card">
        <div class="project-name">{project.name}</div>
        {#if project.org}
          <div class="project-org">{project.org}</div>
        {/if}
        <div class="project-desc">{project.desc}</div>
        <div class="project-tech">{#each project.tech as t}<span>{t}</span>{/each}</div>
        {#if project.img}
          <img class="project-img" src={project.img} alt={project.name + ' screenshot'} />
        {/if}
        {#if project.video}
          <!-- Video placeholder for future game dev videos -->
        {/if}
      </div>
    {/each}
  </div>
  <div class="projects-note">
    <span class="prompt">naveen@portfolio:~/projects$</span> <span>Explore my game dev, engine, and research work.</span>
  </div>
</section>

<style>
.projects-title {
  color: #00ff00;
  font-size: 2rem;
  margin-bottom: 1.5rem;
  font-family: 'Fira Mono', 'Consolas', 'Menlo', monospace;
}
.projects-list {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}
.project-card {
  background: #101412;
  border-left: 3px solid #00ff00;
  padding: 1.2rem 2rem;
  border-radius: 6px;
  box-shadow: 0 2px 8px #0f1a0f44;
  color: #eaffea;
  position: relative;
}
.project-name {
  color: #00ff00;
  font-weight: bold;
  font-size: 1.2rem;
}
.project-org {
  color: #7fffd4;
  font-size: 1rem;
  margin-bottom: 0.3rem;
}
.project-desc {
  color: #b6ffb6;
  font-size: 1rem;
  margin-bottom: 0.5rem;
}
.project-tech {
  color: #39ff14;
  font-size: 0.95rem;
  display: flex;
  gap: 0.7rem;
  flex-wrap: wrap;
}
.project-tech span {
  background: #181c1b;
  border-radius: 3px;
  padding: 0.1rem 0.5rem;
  border: 1px solid #00ff00;
  margin-right: 0.3rem;
}
.project-img {
  margin-top: 1rem;
  max-width: 320px;
  width: 100%;
  border: 2px solid #00ff00;
  border-radius: 4px;
  background: #181c1b;
  box-shadow: 0 2px 8px #0f1a0f44;
  display: block;
}
.projects-note {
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