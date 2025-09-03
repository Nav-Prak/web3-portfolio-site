<script>
const email = 'vairapra@usc.edu';
const linkedin = 'https://www.linkedin.com/in/naveen-prakaasham';
</script>

<section>
  <h2 class="contact-title">Contact</h2>
  <div class="contact-info">
    <div><b>Email:</b> <a href={`mailto:${email}`}>{email}</a></div>
    <div><b>LinkedIn:</b> <a href={linkedin} target="_blank">naveen-prakaasham</a></div>
  </div>
  <form class="contact-form" on:submit|preventDefault={() => {}}>
    <label>
      Name
      <input type="text" name="name" autocomplete="off" required disabled />
    </label>
    <label>
      Email
      <input type="email" name="email" autocomplete="off" required disabled />
    </label>
    <label>
      Message
      <textarea name="message" rows="4" required disabled></textarea>
    </label>
    <button type="submit" disabled>Send (disabled)</button>
  </form>
  <div class="contact-note">
    <span class="prompt">naveen@portfolio:~/contact$</span> <span>Best way to reach me: email or LinkedIn DM.</span>
  </div>
</section>

<style>
.contact-title {
  color: #00ff00;
  font-size: 2rem;
  margin-bottom: 1.5rem;
  font-family: 'Fira Mono', 'Consolas', 'Menlo', monospace;
}
.contact-info {
  color: #b6ffb6;
  font-size: 1.1rem;
  margin-bottom: 2rem;
}
.contact-info a {
  color: #7fffd4;
  text-decoration: underline dotted;
}
.contact-form {
  background: #101412;
  border-left: 3px solid #00ff00;
  padding: 1.2rem 2rem;
  border-radius: 6px;
  box-shadow: 0 2px 8px #0f1a0f44;
  color: #eaffea;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  max-width: 400px;
  margin-bottom: 2.5rem;
}
.contact-form label {
  color: #b6ffb6;
  font-size: 1rem;
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}
.contact-form input,
.contact-form textarea {
  background: #181c1b;
  color: #eaffea;
  border: 1px solid #00ff00;
  border-radius: 4px;
  padding: 0.5rem;
  font-family: inherit;
  font-size: 1rem;
  margin-top: 0.2rem;
}
.contact-form button {
  background: #101412;
  color: #00ff00;
  border: 1px solid #00ff00;
  border-radius: 4px;
  padding: 0.5rem 1.2rem;
  font-family: inherit;
  font-size: 1rem;
  cursor: not-allowed;
  opacity: 0.7;
}
.contact-note {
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