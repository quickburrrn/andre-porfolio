<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>


<svelte:head><link rel="icon" href={favicon} /></svelte:head>

<div class="text-right pr-2.5 pt-1">
	<a class="handwriting-light text-sm text-brown-light" href="/">Login</a>
</div>

{@render children()}


<style>
	:global(html){
		--background: #EEEBE8;
		background-color: var(--color-background);
	}

	:global(.handwriting-regular){
		font-family: 'BriemHand-Reguar', sans-serif;
	}

	:global(.handwriting-light){
		font-family: 'BriemHand-Light', sans-serif;
	}

	:global(.istok_web-regular) {
		font-family: 'Istok_Web-Regular', monospace;
	}
</style>