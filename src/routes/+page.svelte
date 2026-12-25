<script>
	import { goto } from '$app/navigation';

	const title = 'Guess the Year, a history game';
	const description =
		'A history game. You see an event and guess the year it happened, between 1900 and 2021. Takes a minute or two.';
	const url = 'https://guess-the-year.alexcretu.com/';
	const jsonLd = JSON.stringify({
		"@context": "https://schema.org",
		"@type": "WebApplication",
		"name": "Guess the Year",
		"url": "https://guess-the-year.alexcretu.com/",
		"description": "A history game. You see an event and guess the year it happened, between 1900 and 2021. Takes a minute or two.",
		"image": "https://guess-the-year.alexcretu.com/og.jpg",
		"datePublished": "2021-09-07",
		"applicationCategory": "GameApplication",
		"operatingSystem": "Any",
		"author": {
			"@type": "Person",
			"@id": "https://alexcretu.com/#person",
			"name": "Alex Cretu",
			"url": "https://alexcretu.com"
		}
	});
</script>

<svelte:head>
	<title>{title}</title>
	<meta name="description" content={description} />
	<meta name="author" content="Alex Cretu" />
	<link rel="canonical" href={url} />
	<meta property="og:type" content="website" />
	<meta property="og:site_name" content="Guess the Year" />
	<meta property="og:url" content={url} />
	<meta property="og:title" content={title} />
	<meta property="og:description" content={description} />
	<meta property="og:image" content={`${url}og.jpg`} />
	<meta property="og:image:width" content="1280" />
	<meta property="og:image:height" content="720" />
	<meta name="twitter:card" content="summary_large_image" />
	{@html `<script type="application/ld+json">${jsonLd}</` + `script>`}
</svelte:head>

<main class="p-4 flex flex-col">
	<h1 class="text-3xl self-center font-bold my-16">Guess the year game</h1>
	<h2 class=" font-semibold mb-2">Instructions</h2>
	<p class="ml-4">
		Guess the year that the famous event happened. Answers range between 1900-2021.
	</p>

	<h2 class=" font-semibold mt-8 mb-2">Playing Time</h2>
	<p class="ml-4">1-2 minutes.</p>

	<button
		class=" font-semibold px-2 py-4 w-32 self-center mt-8 rounded-lg border-2 border-black"
		on:click={() => goto('/game')}>Start Game</button
	>
</main>
