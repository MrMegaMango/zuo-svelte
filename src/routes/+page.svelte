<svelte:head>
	<title>Zuo — Interactive portfolio</title>
	<meta
		name="description"
		content="Explore Zuo’s interactive demos, browse the Project studio, or get in touch about web development and AI integrations."
	/>
</svelte:head>

<section class="hero">
	<p class="eyebrow">Independent product engineer</p>
	<h1>I build websites and AI tools <br /> for businesses.</h1>
	<p class="subtitle">Full-stack development, custom AI integrations, and workflow automation.</p>
	<a class="studio-link" id="products" href="https://zuohq.com/projects/">Browse the Project studio</a>
	<div class="links" aria-label="Contact links">
		<a href="mailto:amangoworks@gmail.com">amangoworks@gmail.com</a>
		<a href="https://github.com/MrMegaMango" target="_blank" rel="noopener noreferrer">GitHub</a>
		<a href="https://www.linkedin.com/in/mrmightymango/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
		<a href="https://calendar.app.google/1STzyF9tVjC4xBVX6" target="_blank" rel="noopener noreferrer">Schedule a call</a>
	</div>
</section>

<style>
	.hero {
		display: flex;
		min-height: 52vh;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		padding: 6rem 2rem 4rem;
		text-align: center;
	}

	.eyebrow {
		margin: 0 0 0.8rem;
		color: #525261;
		font-family: var(--font-mono);
		font-size: 0.72rem;
		font-weight: 700;
		letter-spacing: 0.12em;
		text-transform: uppercase;
	}

	h1 {
		margin: 0 0 1rem;
		color: var(--color-text, #222);
		font-size: clamp(2.15rem, 6vw, 3.7rem);
		font-weight: 500;
		letter-spacing: -0.045em;
		line-height: 1.08;
	}

	.subtitle {
		max-width: 520px;
		margin: 0 0 1.5rem;
		color: #5d5d6d;
		font-size: 1.15rem;
	}

	.links {
		display: flex;
		flex-wrap: wrap;
		justify-content: center;
		gap: 1rem 2rem;
	}

	.links a {
		color: #a52a08;
		font-weight: 600;
		text-decoration: none;
	}

	.links a:hover {
		text-decoration: underline;
		text-underline-offset: 0.25em;
	}

	.studio-link {
		margin-bottom: 2rem;
		padding: 0.65rem 1rem;
		border-radius: 0.5rem;
		background: #a52a08;
		color: white;
		font-weight: 600;
		text-decoration: none;
	}

	.studio-link:hover {
		background: #842106;
	}

	@media (max-width: 640px) {
		.hero {
			min-height: 48vh;
			padding: 6rem 1rem 3rem;
		}

		h1 br {
			display: none;
		}

		.subtitle {
			font-size: 1rem;
		}
	}
</style>
