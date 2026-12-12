<script lang="ts">
	import CopyToExcelButton from '#lib/CopyToExcelButton.svelte'
	import DisplayGroups from '#lib/DisplayGroups.svelte'
	import { createTableGroups, getTableGroupSizes } from '#lib/groupGenerator.ts'
	import { addToTableGroupsHistory, setTableGroups } from '#lib/persistence.svelte.ts'
	import ReadMore from '#lib/ReadMore.svelte'
	import { toaster } from '#lib/toaster.ts'
	import { groupsFromIds, studentsFromIds } from '#lib/utils.ts'
	import { Check, Download } from '@lucide/svelte'
	import { Switch } from '@skeletonlabs/skeleton-svelte'
	import Svelecte from 'svelecte'
	import type { PageProps } from './$types'
	import OutputTableHorizontal from './OutputTableHorizontal.svelte'

	let { data }: PageProps = $props()

	let tableGroups = $state() as TableGroups
	let intialManualGroupSizes = $state() as number[]

	const options = $derived.by(() => {
		console.log('Updating options')
		if (!tableGroups) return []
		const opts: Student[] = $state.snapshot(data.currentClass.students)
		const predefinedIds = tableGroups.predefinedGroups.flat()
		return opts.filter((s) => !predefinedIds.includes(s.id))
	})

	const displayGroups = $derived(
		!tableGroups.currentGroups ? [] : groupsFromIds(tableGroups.currentGroups, data.currentClass),
	)
	const manualGroupsDifference = $derived(
		!tableGroups ? 1 : tableGroups.manualGroupSizes.reduce((s, v) => s + v, 0) - data.currentClass.students.length,
	)
	const groupsConform = $derived(displayGroups.length <= 8 && displayGroups.every((g) => g.length <= 5))

	$effect.pre(() => {
		// needed for navigation between classes
		console.log('Reading in loaded data')

		// any invalid ids from predefined groups are set to null
		const studentIds = data.currentClass.students.map((s) => s.id)
		for (let i = 0; i < data.initialTableGroups.predefinedGroups.length; i++) {
			for (let j = 0; j < data.initialTableGroups.predefinedGroups[i].length; j++) {
				const id = data.initialTableGroups.predefinedGroups[i][j]
				if (id != null && !studentIds.includes(id)) {
					data.initialTableGroups.predefinedGroups[i][j] = null
				}
			}
		}

		// reset group sizes if needed
		let shouldResetManualGroupsSizes = !data.initialTableGroups.advanced
		shouldResetManualGroupsSizes &&=
			data.initialTableGroups.manualGroupSizes.reduce((s, v) => s + v, 0) != data.currentClass.students.length
		shouldResetManualGroupsSizes ||=
			data.initialTableGroups.predefinedGroups.reduce((s, e) => s + e.length, 0) != data.currentClass.students.length
		if (shouldResetManualGroupsSizes) {
			data.initialTableGroups.manualGroupSizes = getTableGroupSizes(data.currentClass.students.length)
			data.initialTableGroups.predefinedGroups = getPredefinedGroupsFromManualGroupSizes(data.initialTableGroups)
		}

		intialManualGroupSizes = data.initialTableGroups.manualGroupSizes
		tableGroups = data.initialTableGroups
	})

	$effect(() => {
		console.log('Storing table groups in DB')
		setTableGroups(data.currentClass.id, $state.snapshot(tableGroups))
	})

	function reset() {
		tableGroups.saved = false
		tableGroups.currentGroups = []
	}

	function getPredefinedGroupsFromManualGroupSizes(tableGroups: TableGroups) {
		let oldpg = $state.snapshot(tableGroups.predefinedGroups)
		let newpg = tableGroups.manualGroupSizes.map((gs) => Array(gs).fill(null))
		for (let i = 0; i < newpg.length && i < oldpg.length; i++) {
			for (let j = 0; j < newpg[i].length && j < oldpg[i].length; j++) {
				newpg[i][j] = oldpg[i][j]
			}
		}
		return newpg
	}

	function advancedToggled(checked: boolean) {
		tableGroups.advanced = checked
		if (checked) {
			if (
				manualGroupsDifference == 0
				&& !arraysEqual(
					tableGroups.manualGroupSizes,
					tableGroups.predefinedGroups.map((g) => g.length),
				)
			) {
				tableGroups.predefinedGroups = getPredefinedGroupsFromManualGroupSizes(tableGroups)
			}
		}

		const numStudents = data.currentClass.students.length
		if (!checked && !arraysEqual(tableGroups.manualGroupSizes, getTableGroupSizes(numStudents))) {
			tableGroups.manualGroupSizes = getTableGroupSizes(data.currentClass.students.length)
			tableGroups.predefinedGroups = getPredefinedGroupsFromManualGroupSizes(tableGroups)
		}
		reset()
	}

	function arraysEqual(a1: number[], a2: number[]) {
		return (
			a1.length === a2.length
			&& a1.every(function (value, index) {
				return value === a2[index]
			})
		)
	}

	function updateManualGroupSizes(input: string) {
		const parts = input.split(',')
		const groupSizes = []
		for (const p of parts) {
			const num = parseInt(p, 10)
			if (!isNaN(num)) {
				groupSizes.push(num)
			}
		}
		if (!arraysEqual(tableGroups.manualGroupSizes, groupSizes)) {
			tableGroups.manualGroupSizes = groupSizes
			reset()
			if (manualGroupsDifference == 0) {
				tableGroups.predefinedGroups = getPredefinedGroupsFromManualGroupSizes(tableGroups)
			}
		}
	}

	function getOptions(predefined: maybeIdNumber) {
		if (predefined === null) {
			return options
		}
		for (const student of data.currentClass.students) {
			if (student.id == predefined) {
				return options.concat(student)
			}
		}
		throw 'This line should never be executed. Bad state: Predefined student id not in the array of students.'
	}

	function clearPredefinedGroups() {
		// avoids changing group sizes
		for (let i = 0; i < tableGroups.predefinedGroups.length; i++) {
			for (let j = 0; j < tableGroups.predefinedGroups[i].length; j++) {
				tableGroups.predefinedGroups[i][j] = null
			}
		}
	}

	function createGroups() {
		try {
			tableGroups.saved = false

			const [groups, overMaxPredefined] = createTableGroups({
				history: data.history,
				studentIds: data.currentClass.students.map((s) => s.id),
				predefinedGroups: $state.snapshot(tableGroups.predefinedGroups),
				maxRecurring: $state.snapshot(tableGroups.maxRecurring),
				nLastGroups: $state.snapshot(tableGroups.nLastGroups),
			})

			tableGroups.currentGroups = groups
			tableGroups.errorText =
				groups.length ? '' : 'Grupper kunne ikke dannes. Justér evt. indstillingerne (så der er lavere krav).'

			if (overMaxPredefined.every((o) => o.length == 0)) {
				tableGroups.warningText = ''
			} else {
				let groupStrs = []
				for (let i = 0; i < overMaxPredefined.length; i++) {
					const overMaxEntries = overMaxPredefined[i]
					if (overMaxEntries.length > 0) {
						let warningsForGroup = []
						for (const overMaxEntry of overMaxEntries) {
							const students = studentsFromIds(overMaxEntry.pair, data.currentClass)
							const msg = `${students[0].name} og ${students[1].name} var i gruppe sammen for ${overMaxEntry.groupsAgo} gruppe(r) siden.`
							warningsForGroup.push(msg)
						}
						groupStrs.push(`\nGruppe ${i + 1}: ${warningsForGroup.join('\n                    ')}`)
					}
				}
				const warningStart = 'Grupper med forudbestemte medlemmer, der har for mange gengangere: '
				tableGroups.warningText = warningStart + groupStrs.join('')
			}
		} catch (error) {
			console.error(error)
			tableGroups.errorText = 'Uforventet fejl under gruppedannelse. Kontakt udvikleren hvis det fortsætter.'
		}
	}

	function saveGroups() {
		const newHistoryEntry = {
			createdAt: new Date().toISOString(),
			groups: $state.snapshot(tableGroups.currentGroups),
		}
		if (JSON.stringify(newHistoryEntry.groups) !== JSON.stringify(data.history.at(-1)?.groups)) {
			addToTableGroupsHistory(data.currentClass.id, newHistoryEntry).then(() => {
				data.history.push(newHistoryEntry)
				tableGroups.saved = true
			})
		} else {
			tableGroups.saved = true
			toaster.warning({
				description: 'Grupperne er allerede tilføjet til historikken.',
			})
		}
	}
</script>

<!--================================================================================================================-->

<svelte:head>
	<title>Bordgrupper • {data.currentClass.name} • Dan grupper</title>
</svelte:head>

<h3 class="h3">Bordgrupper</h3>
<ReadMore>
	Her kan du oprette bordgrupper (normalt på højst 4 personer). Du kan indstille, at der ikke skal være for mange
	gengangere fra
	<a class="anchor" href="historik/">historikken</a> af tidligere grupper – og evt. vælge nogle forudbestemte medlemmer
	til nogle af grupperne.
	{#snippet expansion()}
		<ol class="ordered-list space-y-2">
			<li>
				Vælg det maksimale antal gengangere, og hvor mange grupper, der skal kigges tilbage i historikken, når der
				kigges på gengangere.
				<br /> Bemærk: hvis du sætter antal gengangere lavt (fx til 0), men sætter hvor langt der kigges tilbage højt (fx
				4 eller 5), så bliver kravene så restriktive, at der måske ikke kan dannes grupper (og der vises en fejlbjælke).
				Erfaringen viser, at 0 gengangere fra de sidste 3 grupper fungerer fint. Eksperimentér selv.
			</li>
			<li>
				Vælg eventuelt forudbestemte medlemmer.
				<br /> Under indstillinger ses antal grupper og antal medlemmer i hver gruppe – vist med inputfelter. Hvis der er
				nogle elever, som du gerne vil have i en bestemt gruppe (som makkerpar eller blot i samme 4-mandsgruppe).
			</li>
			<li>
				Klik på 'Dan grupper'. Klik igen for nye grupper.
				<br /> De forudbestemte medlemmer placeres præcist, som du placerede dem under indstillinger. Hvis forudbestemte
				medlemmer har været i gruppe sammen for nyligt, så kommer der en advarselsbjælke, men grupperne dannes alligevel.
			</li>
			<li>
				Klik på 'Gem grupper', når du er tilfreds med grupperne. Så gemmes de i historikken.
				<br /> Du kan se <a class="anchor" href="historik/">historikken</a> vha. linket ovenfor. Der kan du også slette et
				sæt af grupper fra historikken, hvis du skulle fortryde gruppeoprettelser.
			</li>
			<li>
				Under 'Eksportér grupper' har du nu to muligheder. Kopiér det viste billede, eller kopiér tekst som er klar til
				at blive indsat i celler i Excel (eller et andet regneark).
			</li>
			<li>
				Tag endelig en backup, da din browser kan vælge at slette app'ens database. Download en backup-fil vha. knappen
				<Download class="inline" size={20} /> øverst til højre på enhver side.
			</li>
			<li>Hvis du slår avancerede indstillinger til, så kan du manuelt vælge gruppestørrelserne.</li>
		</ol>
		Næste gang du laver bordgrupper, vil du nok rydde de forudbestemte medlemmer vha. knappen til det.
		<mark class="mark">Tip:</mark> Du kan bruge funktionen med forudbestemte medlemmer, hvis du vil oprette manuelle bordgrupper,
		som kommer i historikken, og hvor du undgår fejl med at skrive samme navn flere gange eller slet ikke.
	{/snippet}
</ReadMore>

<h4 class="mb-2 h4">Indstillinger</h4>
<p>
	Den enkelte elev skal opleve højst
	<input class="mx-2 input inline-block w-16" type="number" min="0" max="3" bind:value={tableGroups.maxRecurring} />
	gengangere fra sine
	<input class="mx-2 input inline-block w-16" type="number" min="0" max="10" bind:value={tableGroups.nLastGroups} />
	sidste grupper.
</p>

<div class="flex gap-2 align-middle">
	<Switch name="advanced" checked={tableGroups.advanced} onCheckedChange={(e) => advancedToggled(e.checked)} />
	<span>Avancerede indstillinger</span>
</div>
{#if tableGroups.advanced}
	<h6 class="h6">Gruppestørrelser</h6>
	<p>Skriv de ønskede gruppestørrelser adskilt af kommaer:</p>
	<input
		class="input w-80"
		type="text"
		value={intialManualGroupSizes}
		oninput={(e) => updateManualGroupSizes(e.currentTarget.value)}
	/>
	{#if manualGroupsDifference != 0}
		{@const numStudents = data.currentClass.students.length}
		Grupperne tæller tilsammen {numStudents + manualGroupsDifference} af holdets {numStudents} elever.
		{manualGroupsDifference < 0 ? `Tilføj ${-manualGroupsDifference}` : `Fjern ${manualGroupsDifference}`}
		elev(er) for at kunne danne grupper.
	{/if}
{/if}

{#if manualGroupsDifference == 0}
	<h5 class="h5">Forudbestemte medlemmer</h5>
	<div class="flex flex-wrap gap-3">
		{#each { length: tableGroups.predefinedGroups.length }, i}
			<div class="w-36 card">
				<header class="card-header pb-2"><h6 class="h6">Gruppe {i + 1}</h6></header>
				<section class="single-selection flex flex-col gap-2">
					{#each { length: tableGroups.predefinedGroups[i].length }, j}
						<Svelecte
							options={getOptions(tableGroups.predefinedGroups[i][j])}
							clearable={true}
							placeholder=""
							labelField="name"
							valueField="id"
							bind:value={tableGroups.predefinedGroups[i][j]}
						/>
					{/each}
				</section>
			</div>
		{/each}
	</div>
	<button class="mr-3 mb-4 btn preset-filled-primary-500" onclick={createGroups}> Dan grupper </button>
	<!-- TODO: Evt. "Er du sikker?" -->
	<button class="btn preset-outlined-primary-500" onclick={clearPredefinedGroups}> Ryd forudbestemte medlemmer </button>
{/if}

{#if tableGroups.errorText}
	<div class="mt-4 card preset-tonal-error p-4">{tableGroups.errorText}</div>
{/if}
{#if displayGroups.length && !tableGroups.errorText.length}
	<h4 class="h4">Nye grupper</h4>
	{#if tableGroups.warningText}
		<div class="mt-4 card preset-tonal-warning p-4 whitespace-pre-wrap">{tableGroups.warningText}</div>
	{/if}

	<DisplayGroups groups={displayGroups} />

	{#if !tableGroups.saved}
		<button class="btn preset-filled-primary-500" onclick={saveGroups}>Gem grupper</button>
	{:else}
		<button
			class="inline-flex min-h-9 cursor-default items-center gap-2 rounded-base preset-tonal-success px-4 py-1 base-line-height"
		>
			Grupper gemt <Check size={16} />
		</button>
		<h4 class="h4">Eksportér grupper</h4>
		{#if groupsConform}
			<OutputTableHorizontal groups={displayGroups} />
		{:else}
			<CopyToExcelButton groups={displayGroups} />
		{/if}
	{/if}
{/if}

<div style="height: 80vh"></div>
