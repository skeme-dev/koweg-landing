<script lang="ts">
	const socialLinks = [
		{ service: 'facebook', url: '#' },
		{ service: 'instagram', url: '#' }
	];

	const navItems = [
		{ label: 'Startseite', href: '#' },
		{ label: 'Abteilungen', href: '#' },
		{ label: 'Veranstaltungen', href: '#' },
		{ label: 'Blog', href: '#' },
		{ label: 'Kontakt', href: '#' }
	];
</script>

<svelte:head>
	<title>SV Koweg Görlitz e.V.</title>
	<link rel="icon" type="image/x-icon" href="/images/favicon.ico">
	<meta
		name="description"
		content="Wir betreiben Leistungssport mit unserer Homepage und machen sie fit für die Zukunft"
	/>
</svelte:head>

<div class="flex min-h-screen flex-col bg-background text-foreground">
	<!-- Navigation -->
	<!-- <header class="sticky top-0 z-50 border-b border-accent/10 bg-white/90 backdrop-blur-md">
		<div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-3 sm:px-6 lg:px-16">
			<a href="/" class="flex-shrink-0">
				<img
					src="/images/koweg-logo.png"
					alt="SV Koweg e.V."
					class="h-auto w-[80px] sm:w-[100px]"
				/>
			</a>
			<nav class="hidden items-center gap-1 md:flex">
				{#each navItems as item}
					<a
						href={item.href}
						class="px-3 py-2 font-heading text-sm font-semibold uppercase tracking-wide text-foreground/70 transition-colors hover:text-accent"
					>
						{item.label}
					</a>
				{/each}
			</nav>
			<div class="flex items-center gap-3 md:hidden">
				<span class="font-heading text-xs font-semibold uppercase tracking-widest text-accent"
					>Bald verfügbar</span
				>
			</div>
		</div>
	</header> -->

	<!-- Hero -->
	<main class="flex-1">
		<section class="relative overflow-hidden">
			<!-- Hintergrund -->
			<div class="absolute inset-0 bg-accent">
				<!-- Geometrische Deko -->
				<div class="absolute -right-32 -top-32 h-[500px] w-[500px] rotate-12 bg-white/[0.04]"></div>
				<div class="absolute -bottom-24 -left-24 h-[400px] w-[400px] -rotate-6 bg-white/[0.04]"></div>
				<div class="absolute left-1/3 top-1/4 h-64 w-64 rotate-45 bg-white/[0.02]"></div>
				<div class="absolute bottom-1/3 right-1/4 h-48 w-48 -rotate-12 bg-white/[0.03]"></div>
			</div>

			<div
				class="relative flex min-h-[70vh] flex-col items-center justify-center px-4 py-24 text-center sm:min-h-[75vh] sm:py-32"
			>
				<!-- Logo -->
				<div class="mb-14 p-8 sm:p-10 md:p-12">
					<img
						src="/images/koweg-logo.png"
						alt="SV Koweg e.V."
						class="mx-auto h-auto w-[140px] sm:w-[200px] md:w-[260px]"
					/>
				</div>

				<!-- Text -->
				<div class="max-w-4xl space-y-6 sm:space-y-8">
					<h1
						class="font-heading text-3xl font-bold leading-tight tracking-tight text-white sm:text-4xl md:text-5xl lg:text-6xl"
					>
						Wir betreiben
						<span class="text-white/70">Leistungssport</span>
						<br class="hidden sm:block" />
						mit unserer Homepage
					</h1>

					<div class="mx-auto h-[3px] w-20 bg-white/30 sm:w-28"></div>

					<p
						class="font-heading text-lg font-medium leading-relaxed text-white/60 sm:text-xl md:text-2xl"
					>
						und machen sie fit für die Zukunft
					</p>
				</div>

				<!-- Social Links -->
				<!-- <div class="mt-16 flex items-center gap-6 sm:mt-20">
					{#each socialLinks as social}
						<a
							href={social.url}
							target="_blank"
							rel="noopener noreferrer"
							class="flex h-10 w-10 items-center justify-center border border-white/20 text-white/50 transition-all hover:border-white/50 hover:text-white"
							aria-label={social.service}
						>
							<img
								src="/icons/social/{social.service}.svg"
								alt={social.service}
								width="18"
								height="18"
								class="invert opacity-60"
							/>
						</a>
					{/each}
				</div> -->
			</div>

			<!-- Diagonaler Übergang -->
			<div class="absolute -bottom-1 left-0 right-0">
				<svg viewBox="0 0 1440 60" fill="none" xmlns="http://www.w3.org/2000/svg" class="w-full">
					<path d="M0 60L1440 0V60H0Z" fill="white" />
				</svg>
			</div>
		</section>

		<!-- Status-Bereich -->
		<section class="bg-white py-20 sm:py-28">
			<div class="mx-auto max-w-3xl px-4 text-center">
				<!-- Pulsierender Indikator -->
				<div class="mb-8 flex items-center justify-center gap-3">
					<span class="relative flex h-3 w-3">
						<span
							class="absolute inline-flex h-full w-full animate-ping bg-accent/40"
						></span>
						<span class="relative inline-flex h-3 w-3 bg-accent"></span>
					</span>
					<p
						class="font-heading text-sm font-bold uppercase tracking-[0.2em] text-accent"
					>
						Website im Aufbau
					</p>
					<span class="relative flex h-3 w-3">
						<span
							class="absolute inline-flex h-full w-full animate-ping bg-accent/40"
						></span>
						<span class="relative inline-flex h-3 w-3 bg-accent"></span>
					</span>
				</div>

				<h2 class="font-heading text-2xl font-bold text-foreground sm:text-3xl">
					Unsere neue Website entsteht
				</h2>
				<p class="mx-auto mt-4 max-w-xl font-heading text-base leading-relaxed text-foreground/60 sm:text-lg">
					Wir arbeiten gerade an einem modernen Webauftritt für unseren Verein.
					Schaut bald wieder vorbei!
				</p>

				<!-- Feature-Karten -->
				<div class="mt-14 grid grid-cols-1 gap-4 sm:grid-cols-3 sm:gap-6">
					<div class="bg-gray-light p-6 text-left sm:p-8">
						<div class="mb-3 text-2xl">&#9917;</div>
						<h3 class="font-heading text-base font-bold text-foreground">Abteilungen</h3>
						<p class="mt-1 text-sm leading-relaxed text-foreground/50">
							Alle Sportarten und Mannschaften auf einen Blick
						</p>
					</div>
					<div class="bg-gray-light p-6 text-left sm:p-8">
						<div class="mb-3 text-2xl">&#128197;</div>
						<h3 class="font-heading text-base font-bold text-foreground">Veranstaltungen</h3>
						<p class="mt-1 text-sm leading-relaxed text-foreground/50">
							Turniere, Events und Trainingszeiten im Kalender
						</p>
					</div>
					<div class="bg-gray-light p-6 text-left sm:p-8">
						<div class="mb-3 text-2xl">&#128240;</div>
						<h3 class="font-heading text-base font-bold text-foreground">Neuigkeiten</h3>
						<p class="mt-1 text-sm leading-relaxed text-foreground/50">
							Aktuelle Berichte und Vereinsnews im Blog
						</p>
					</div>
				</div>
			</div>
		</section>
	</main>

	<!-- Footer -->
	<footer class="border-t border-foreground/10 bg-gray-light py-8">
		<div class="mx-auto flex max-w-7xl flex-col items-center gap-4 px-4 sm:flex-row sm:justify-between sm:px-6 lg:px-16">
			<div class="flex items-center gap-3">
				<img src="/images/koweg-logo.png" alt="SV Koweg e.V." class="h-auto w-[60px]" />
				<span class="font-heading text-sm font-semibold text-foreground/70"
					>SV Koweg Görlitz e.V.</span
				>
			</div>
			<p class="font-heading text-xs text-foreground/40">
				&copy; {new Date().getFullYear()} SV Koweg Görlitz e.V. &mdash; Alle Rechte vorbehalten.
			</p>
		</div>
	</footer>
</div>
