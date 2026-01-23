<script>
    import Button from '../components/Button.svelte';
	import TextBox from '../components/TextBox.svelte';
	let name = $state('');

	function init_player() {
		console.log(name.toUpperCase())
		alert(`Hi,  ${name}.  This svelte app has been ported to a React project rather.`)
	}


</script>
<h1 class="w-full mt-10 flex justify-center text-center text-[clamp(1.5rem,calc((100dvw+100dvh)/20),20dvw)] ">Welcome to Balderdash!</h1>
<div class="grow flex flex-col justify-center items-center">

	<p class="text-[clamp(1.5rem,calc((100dvw+100dvh)/40),4rem)]">What's your name?</p>
	<input type="text" maxlength="16" placeholder="Your Name / Alias" class="m-4 bg-[#F8F7F9] h-[clamp(1.5rem,calc((100dvw+100dvh)/20),4rem)] w-[clamp(1.5rem,calc((100dvw+100dvh)/2),80vw)] text-center uppercase tracking-wide border border-[#6C6F7F] rounded-md placeholder text-[clamp(1rem,calc((100dvw+100dvh)/60),2rem)] focus:border-[#157F1F] focus:outline-none focus:ring-0 focus:border-4 text-[#001524] font-bold"  bind:value={name} />
	
	<Button on:click={init_player} class="bg-[#157F1F] text-2xl pl-4 pr-4 p-1 mt-6 rounded-md">
		LOCK IN!
	</Button>
</div>
