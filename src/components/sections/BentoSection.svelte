<script lang="ts">
	import { onMount } from "svelte";

	type PersonType = "fisica" | "juridica";

	let formDonationAmount: number = 100;
	let formPersonValue: PersonType = "fisica";
	
	let donationAmount: number = 100;

	let savings: number = Math.round(calcSavings(donationAmount, formPersonValue));
	let realCost: number = donationAmount - savings;
	let isLoading: boolean = false;
	let isMobile: boolean = false;
	let isRetryScreen: boolean = false;

	function calcSavings(donation: number, personType: PersonType): number {
		if (!donation || donation <= 0) return 0;
		if (personType === "fisica") {
			if (donation <= 250) {
				return donation * 0.8;
			} else if (donation > 250) {
				return (250 * 0.8) + ((donation - 250) * 0.4);
			}
		}
		if (personType === "juridica") return donation * 0.4;
		return 0;
	}

	async function handleInput() {
		isLoading = true;
		await new Promise(resolve => setTimeout(resolve, 800));

		donationAmount = formDonationAmount;

		if (isMobile) isRetryScreen = true;
		savings = Math.round(calcSavings(donationAmount, formPersonValue));
		realCost = donationAmount - savings;
		isLoading = false;
	}

	function updateSize() { 
		isMobile = window.innerWidth < 1280;
	}

	onMount(() => {
		window.addEventListener("resize", updateSize);
		updateSize();
		return () => window.removeEventListener("resize", updateSize);
	});
</script>

<section class="grid grid-cols-1 xl:grid-cols-3 xl:grid-rows-2 gap-6 items-stretch justify-center">
	{#if !isLoading && !isMobile}
		<form on:submit|preventDefault class="grid xl:col-span-2 xl:row-span-1 items-center h-full gap-6 p-10 border border-greyborder rounded-3xl shadow-[0_1px_3px_0_rgba(0,0,0,0.1)]">
			<h3 class="self-start text-secondary font-bold text-[32px]">Calcula tu ahorro en impuestos</h3>
			<div class="flex flex-col gap-4 justify-between">
				<div class="relative flex flex-col">
					<label class="absolute -top-2 left-3 bg-whitebg px-1 text-content-text text-[12px] font-medium leading-4" for="aportacion">Aportación</label>
					<input bind:value={formDonationAmount} class="border border-secondary rounded-lg p-4 text-content-text focus:border-secondary outline-none placeholder:text-content-text" id="aportacion" placeholder="" type="number" min="0" />
				</div>
				<div class="relative flex flex-col">
					<label class="absolute -top-2 left-3 bg-whitebg px-1 text-blackstrong text-[12px] font-medium leading-4" for="persona">Tipo de persona</label>
					<select bind:value={formPersonValue} class="appearance-none outline-none border border-secondary rounded-lg p-4 text-content-text focus:border-secondary" id="persona">
						<option value="fisica">Persona física</option>
						<option value="juridica">Persona jurídica</option>
					</select>
					<img src="./images/icons/arrow-down.svg" alt="Flecha abajo" class="pointer-events-none absolute right-4 top-1/2 -translate-y-1/2 object-fit size-5">
				</div>
				<button on:click={() => handleInput()} class="bg-primary text-secondary font-bold py-4 px-6 self-end rounded-3xl" type="button">Calcula tu ahorro</button>
			</div>
		</form>
		<article class="grid xl:col-start-3 items-center justify-between gap-7 p-10 border border-variant bg-softpurple rounded-3xl h-full shadow-[0_1px_3px_0_rgba(0,0,0,0.1)]">
			<div class="flex flex-col items-center justify-start text-secondary font-bold gap-2">
				<div class="self-start">
					<h3 class="text-[32px] leading-10">Si aportas {donationAmount}€ hacienda te devuelve*:</h3>
					  <h1 class="text-[56px] leading-16">{savings}<span class="text-[42px]">€</span></h1>
				</div>
				<p class="self-start text-2xl leading-8">Tu gasto real será de {realCost}€</p>
			</div>
			<p class="text-blackstrong text-[14px] font-normal leading-4"><strong class="font-bold">* Importante:</strong> Esta mejora fiscal no aplica fuera de España, ni tampoco al País Vasco ni a Navarra, que mantienen una deducción del 30% y del 25% respectivamente del total aportado.</p>
		</article>
	{/if}	
	{#if isLoading && !isMobile}
		<form on:submit|preventDefault class="grid xl:col-span-2 xl:row-span-1 items-center h-full gap-6 p-10 border border-greyborder rounded-3xl shadow-[0_1px_3px_0_rgba(0,0,0,0.1)]">
			<h3 class="self-start text-secondary font-bold text-[32px]">Calcula tu ahorro en impuestos</h3>
			<div class="flex flex-col gap-4 justify-between">
				<div class="relative flex flex-col">
					<label class="absolute -top-2 left-3 bg-whitebg px-1 text-content-text text-[12px] font-medium leading-4" for="aportacion">Aportación</label>
					<input bind:value={formDonationAmount} class="border border-secondary rounded-lg p-4 text-content-text focus:border-secondary outline-none placeholder:text-content-text" id="aportacion" placeholder="" type="number" min="0" />
				</div>
				<div class="relative flex flex-col">
					<label class="absolute -top-2 left-3 bg-whitebg px-1 text-blackstrong text-[12px] font-medium leading-4" for="persona">Tipo de persona</label>
					<select bind:value={formPersonValue} class="appearance-none outline-none border border-secondary rounded-lg p-4 text-content-text focus:border-secondary" id="persona">
						<option value="fisica">Persona física</option>
						<option value="juridica">Persona jurídica</option>
					</select>
					<img src="./images/icons/arrow-down.svg" alt="Flecha abajo" class="pointer-events-none absolute right-4 top-1/2 -translate-y-1/2 object-fit size-5">
				</div>
				<button on:click={() => handleInput()} class="bg-primary text-secondary font-bold py-4 px-6 self-end rounded-3xl" type="button">Calcula tu ahorro</button>
			</div>
		</form>
		<article class="grid xl:col-start-3 items-center justify-center gap-7 p-10 border border-variant bg-softpurple rounded-3xl h-full shadow-[0_1px_3px_0_rgba(0,0,0,0.1)]">
			<img src="./images/icons/loader.svg" alt="Cargando..." class="animate-spin object-fit size-[120px]" />
		</article>
	{/if}
	{#if !isLoading && isMobile && !isRetryScreen}
		<form on:submit|preventDefault class="grid xl:col-span-2 xl:row-span-1 items-center h-full gap-6 p-10 border border-greyborder rounded-3xl shadow-[0_1px_3px_0_rgba(0,0,0,0.1)]">
			<h3 class="self-start text-secondary font-bold text-[32px]">Calcula tu ahorro en impuestos</h3>
			<div class="flex flex-col gap-4 justify-between">
				<div class="relative flex flex-col">
					<label class="absolute -top-2 left-3 bg-whitebg px-1 text-content-text text-[12px] font-medium leading-4" for="aportacion">Aportación</label>
					<input bind:value={formDonationAmount} class="border border-secondary rounded-lg p-4 text-content-text focus:border-secondary outline-none placeholder:text-content-text" id="aportacion" placeholder="" type="number" min="0" />
				</div>
				<div class="relative flex flex-col">
					<label class="absolute -top-2 left-3 bg-whitebg px-1 text-blackstrong text-[12px] font-medium leading-4" for="persona">Tipo de persona</label>
					<select bind:value={formPersonValue} class="appearance-none outline-none border border-secondary rounded-lg p-4 text-content-text focus:border-secondary" id="persona">
						<option value="fisica">Persona física</option>
						<option value="juridica">Persona jurídica</option>
					</select>
					<img src="./images/icons/arrow-down.svg" alt="Flecha abajo" class="pointer-events-none absolute right-4 top-1/2 -translate-y-1/2 object-fit size-5">
				</div>
				<button on:click={() => handleInput()} class="bg-primary text-secondary font-bold py-4 px-6 self-end rounded-3xl" type="button">Calcula tu ahorro</button>
			</div>
		</form>
	{/if}
	{#if isLoading && isMobile}
		<form on:submit|preventDefault class="grid col-span-2 row-span-1 items-center h-full gap-6 p-10 border border-greyborder rounded-3xl shadow-[0_1px_3px_0_rgba(0,0,0,0.1)]">
			<h3 class="self-start text-secondary font-bold text-[32px]">Calcula tu ahorro en impuestos</h3>
			<div class="flex gap-4 justify-center items-center">
				<img src="./images/icons/loader.svg" alt="Cargando..." class="animate-spin object-fit size-[120px]" />
			</div>
		</form>
	{/if}
	{#if !isLoading && isMobile && isRetryScreen}
		<article class="grid xl:col-start-3 items-center justify-between gap-6 p-10 border border-variant bg-softpurple rounded-3xl h-full shadow-[0_1px_3px_0_rgba(0,0,0,0.1)]">
		<div class="flex flex-col items-center justify-start text-secondary font-bold gap-2">
			<div class="flex flex-col self-start">
				<h3 class="text-[32px] leading-10">Si aportas {donationAmount}€ hacienda te devuelve*:</h3>
  				<h1 class="text-[56px] leading-16">{savings}<span class="text-[42px]">€</span></h1>
			</div>
			<p class="self-start text-2xl leading-8">Tu gasto real será de {realCost}€</p>
		</div>
		<p class="text-blackstrong text-[14px] font-normal leading-4"><strong class="font-bold">* Importante:</strong> Esta mejora fiscal no aplica fuera de España, ni tampoco al País Vasco ni a Navarra, que mantienen una deducción del 30% y del 25% respectivamente del total aportado.</p>
		<button class="bg-primary text-secondary font-bold py-4 px-6 rounded-3xl" on:click={() => {isRetryScreen = false;}} type="reset">Realice un nuevo cálculo</button>
	</article>
	{/if}
	<article class="grid xl:col-span-2 xl:row-start-2 p-10 border border-variant bg-softpurple rounded-3xl h-fit shadow-[0_1px_3px_0_rgba(0,0,0,0.1)]">
		<div class="flex flex-col gap-2">
			<h1 class="text-content-text font-bold text-2xl leading-8">Cambios en la ley desde el 1 de enero de 2024.</h1>
			<p class="text-content-text font-normal text-[16px] leading-6">Hasta ahora lo que aportas a entidades benéficas y similares como lo son <a href="https://www.boe.es/diario_boe/txt.php?id=BOE-A-2012-2195" target="_blank">Fundación Platoniq</a> (gestora de goteo.org) desgrava según muestra la calculadora que facilitamos. Artículo 19 (Deducción de la cuota del Impuesto sobre la Renta de las Personas Físicas) de la ley 49/2002, de 23 de diciembre, de régimen fiscal de las entidades sin fines lucrativos y de los incentivos fiscales al mecenazgo. Serán las aportaciones realizadas a partir del 1 de enero de 2024 las que se beneficien de la elevación de 150€ a 250€ la base sobre la que se puede deducir el 80% de la donación del IRPF y por el resto habrá un 40% de deducción (en lugar del 35% vigente). En el caso de personas jurídicas, las deducciones en el impuesto sobre sociedades también pasan del 35 al 40%.</p>
		</div>
	</article>
	<article class="grid xl:col-start-3 xl:row-start-2 items-center justify-center gap-2 p-10 border border-variant bg-softpurple rounded-3xl h-fit shadow-[0_1px_3px_0_rgba(0,0,0,0.1)]">
		<div class="flex flex-col gap-2">
			<h1 class="text-content-text font-bold text-2xl leading-8">Repite con Goteo por 3 años.</h1>
			<p class="text-content-text font-normal text-[16px] leading-6">En ambos casos, para premiar el mecenazgo sostenido, la deducción aumenta al 45% en el caso de personas físicas y al 50% para las personas jurídicas (ambos ahora al 40%) si, en los dos años anteriores, se ha realizado la donación a la misma entidad al menos por el mismo importe.</p>
		</div>
	</article>
</section>