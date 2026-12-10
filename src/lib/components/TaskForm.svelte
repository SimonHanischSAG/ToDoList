<!--
  TaskForm – modal for creating or editing a task
  Called with task prop → edit mode (pre-filled)
  Called without task prop → new task mode (empty)
-->
<script>
	import { onMount } from 'svelte';
	import { addTask, updateTask, setStatus, deleteTask, tasks } from '$lib/stores/taskStore.svelte.js';
	import RichTextEditor from './RichTextEditor.svelte';

	/**
	 * @type {{
	 *   task?: import('$lib/model/task.js').Task,
	 *   onclose: () => void
	 * }}
	 */
	let { task = undefined, onclose } = $props();

	/** @type {HTMLInputElement} */
	let titleEl;

	// Autofocus: focus programmatically – autofocus attribute does not work
	// reliably inside <dialog> elements across all browsers
	onMount(() => titleEl?.focus());


	// task prop is fixed when opening → one-time initialisation is correct
	const t      = task;
	/** After saving a new task, this holds the created task for subsequent saves */
	let savedTask = $state(/** @type {import('$lib/model/task.js').Task|undefined} */ (undefined));
	let isEdit = $state(!!t);

	let title       = $state(t?.title       ?? '');
	let description = $state(t?.description ?? '');
	let comments    = $state(t?.comments    ?? '');
	let priority    = $state(/** @type {import('$lib/model/task.js').TaskPriority} */ (t?.priority ?? 'critical'));
	let area        = $state(t?.area        ?? tasks.activeArea ?? '');
	let topic       = $state(t?.topic       ?? '');
	let dueDate     = $state(t?.dueDate     ?? '');
	let tags        = $state(/** @type {string[]} */ ([...(Array.isArray(t?.tags) ? t.tags : [])]));
	let tagInput    = $state('');
	let saving         = $state(false);
	let confirmDelete  = $state(false);

	/** Suggestions: all known tags, filtered by current input value */
	const tagSuggestions = $derived(
		tagInput.trim().length === 0
			? []
			: tasks.allTags.filter(
				tg => tg.toLowerCase().includes(tagInput.toLowerCase()) && !tags.includes(tg)
			)
	);

	// Area / Topic: custom dropdown (datalist is not supported on iOS)
	let areaFocused   = $state(false);
	let topicFocused  = $state(false);
	let areaIndex     = $state(-1);
	let topicIndex    = $state(-1);

	/** @type {HTMLUListElement} */
	let areaListEl;
	/** @type {HTMLUListElement} */
	let topicListEl;

	$effect(() => {
		if (areaIndex >= 0 && areaListEl) {
			const item = /** @type {HTMLElement|null} */ (areaListEl.querySelectorAll('li')[areaIndex] ?? null);
			if (item) scrollListToItem(areaListEl, item);
		}
	});

	$effect(() => {
		if (topicIndex >= 0 && topicListEl) {
			const item = /** @type {HTMLElement|null} */ (topicListEl.querySelectorAll('li')[topicIndex] ?? null);
			if (item) scrollListToItem(topicListEl, item);
		}
	});

	/**
	 * Scrollt den Container so, dass item sichtbar ist – ohne die Seite zu scrollen.
	 * @param {HTMLElement} container
	 * @param {HTMLElement} item
	 */
	function scrollListToItem(container, item) {
		const itemTop    = item.offsetTop;
		const itemBottom = itemTop + item.offsetHeight;
		const visTop     = container.scrollTop;
		const visBottom  = visTop + container.clientHeight;
		if (itemTop < visTop) {
			container.scrollTop = itemTop;
		} else if (itemBottom > visBottom) {
			container.scrollTop = itemBottom - container.clientHeight;
		}
	}

	const areaSuggestions = $derived(
		areaFocused
			? tasks.areas.filter(a => a.toLowerCase().includes(area.toLowerCase()))
			: []
	);

	const topicSuggestions = $derived(
		topicFocused
			? tasks.topics.filter(tp => tp.toLowerCase().includes(topic.toLowerCase()))
			: []
	);

	function handleAreaKeydown(e) {
		if (!areaSuggestions.length) return;
		if (e.key === 'ArrowDown') {
			e.preventDefault();
			areaIndex = (areaIndex + 1) % areaSuggestions.length;
		} else if (e.key === 'ArrowUp') {
			e.preventDefault();
			areaIndex = (areaIndex - 1 + areaSuggestions.length) % areaSuggestions.length;
		} else if (e.key === 'Enter' && areaIndex >= 0) {
			e.preventDefault();
			area = areaSuggestions[areaIndex];
			areaFocused = false;
			areaIndex = -1;
		} else if (e.key === 'Escape') {
			areaFocused = false;
			areaIndex = -1;
		}
	}

	function handleTopicKeydown(e) {
		if (!topicSuggestions.length) return;
		if (e.key === 'ArrowDown') {
			e.preventDefault();
			topicIndex = (topicIndex + 1) % topicSuggestions.length;
		} else if (e.key === 'ArrowUp') {
			e.preventDefault();
			topicIndex = (topicIndex - 1 + topicSuggestions.length) % topicSuggestions.length;
		} else if (e.key === 'Enter' && topicIndex >= 0) {
			e.preventDefault();
			topic = topicSuggestions[topicIndex];
			topicFocused = false;
			topicIndex = -1;
		} else if (e.key === 'Escape') {
			topicFocused = false;
			topicIndex = -1;
		}
	}

	/** Add a tag (prevent duplicates) */
	function addTag(value) {
		const v = value.trim().replace(/^#+/, '');
		if (v && !tags.includes(v)) tags = [...tags, v];
		tagInput = '';
	}

	function removeTag(tag) {
		tags = tags.filter(tg => tg !== tag);
	}

	function handleTagKeydown(e) {
		if (e.key === 'Enter' || e.key === ',') {
			e.preventDefault();
			addTag(tagInput);
		} else if (e.key === 'Backspace' && tagInput === '' && tags.length > 0) {
			tags = tags.slice(0, -1);
		}
	}
	let markAsDone = $state(false);

	/** Order: critical > high > medium-high > normal > low > verylow > someday */
	const PRIORITY_ORDER = ['critical', 'high', 'medium-high', 'normal', 'low', 'verylow', 'someday'];

	function raisePriority() {
		const idx = PRIORITY_ORDER.indexOf(priority);
		if (idx > 0) priority = /** @type {any} */ (PRIORITY_ORDER[idx - 1]);
	}

	function lowerPriority() {
		const idx = PRIORITY_ORDER.indexOf(priority);
		if (idx < PRIORITY_ORDER.length - 1) priority = /** @type {any} */ (PRIORITY_ORDER[idx + 1]);
	}

	/** Gibt true zurück, wenn der Nutzer etwas geändert hat */
	function isDirty() {
		if (!isEdit) {
			// Neuer Task: dirty wenn irgendetwas befüllt wurde
			return (
				title.trim() !== '' ||
				description.trim() !== '' ||
				comments.trim() !== '' ||
				priority !== 'critical' ||
				area.trim() !== (tasks.activeArea ?? '') ||
				topic.trim() !== '' ||
				dueDate !== '' ||
				tags.length > 0
			);
		}
		// Edit: dirty wenn sich etwas gegenüber dem Original geändert hat
		return (
			title.trim()       !== (t?.title       ?? '') ||
			description.trim() !== (t?.description ?? '') ||
			comments.trim()    !== (t?.comments    ?? '') ||
			priority           !== (t?.priority    ?? 'normal') ||
			area.trim()        !== (t?.area        ?? '') ||
			topic.trim()       !== (t?.topic       ?? '') ||
			dueDate            !== (t?.dueDate      ?? '') ||
			JSON.stringify(tags) !== JSON.stringify(t?.tags ?? [])
		);
	}

	/** Returns a date as a YYYY-MM-DD string */
	function toDateStr(date) {
		return date.toISOString().slice(0, 10);
	}

	const quickDates = [
		{
			label: 'Today',
			fn: () => toDateStr(new Date())
		},
		{
			label: 'This week',
			fn: () => {
				const d = new Date();
				const day = d.getDay(); // 0 = Sun
				const diff = day === 0 ? 0 : 7 - day;
				d.setDate(d.getDate() + diff);
				return toDateStr(d);
			}
		},
		{
			label: 'This month',
			fn: () => {
				const d = new Date();
				return toDateStr(new Date(d.getFullYear(), d.getMonth() + 1, 0));
			}
		},
		{
			label: 'This quarter',
			fn: () => {
				const d = new Date();
				const quarterEndMonth = Math.floor(d.getMonth() / 3) * 3 + 3;
				return toDateStr(new Date(d.getFullYear(), quarterEndMonth, 0));
			}
		}
	];

	/** Ctrl+S → Save and Close */
	function handleKeydown(e) {
		if (e.ctrlKey && e.key === 's') {
			e.preventDefault();
			handleSubmitAndClose();
		}
	}

	/** Speichert den Task, lässt den Dialog aber offen */
	async function handleSubmit(e) {
		e?.preventDefault();
		if (!title.trim()) return;
		// Prevent duplicate creation: once saved as new task, isEdit is set to true
		if (saving) return;
		saving = true;
		try {
			// Use the original task id (edit mode) or the id of the already-saved new task
			const existingId = (t ?? savedTask)?.id;
			if (existingId) {
					await updateTask(existingId, {
						title:       title.trim(),
						description: description.trim(),
						comments:    comments.trim(),
						priority,
						area:        area.trim(),
						topic:       topic.trim(),
						tags:        [...tags],
						dueDate:     dueDate || null
					});
					if (markAsDone && isEdit && t) {
						await setStatus(existingId, 'done');
					}
				} else {
					// First save of a new task — store the result to prevent duplicates
					savedTask = await addTask({
						title:       title.trim(),
						description: description.trim(),
						comments:    comments.trim(),
						priority,
						area:        area.trim(),
						topic:       topic.trim(),
						tags:        [...tags],
						dueDate:     dueDate || null
					});
				}
		} finally {
			saving = false;
		}
	}

	/** Speichert den Task und schließt den Dialog (Ctrl+S) */
	async function handleSubmitAndClose(e) {
		e?.preventDefault();
		await handleSubmit();
		onclose();
	}

	/** Löscht den Task nach Bestätigung und schließt den Dialog */
	async function handleDelete() {
		if (!t) return;
		await deleteTask(t.id);
		onclose();
	}
</script>

<!-- Natives dialog-Element: korrekte Accessibility + Escape-Taste -->
<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_noninteractive_element_interactions -->
<dialog
	class="fixed inset-0 bg-black/40 z-50 flex items-end sm:items-start justify-center p-4 pt-8 sm:pt-6 m-0 w-full h-full max-w-none max-h-none border-0"
	aria-label={isEdit ? 'Edit task' : 'New task'}
	onmousedown={(e) => { if (e.target === e.currentTarget && !isDirty()) onclose(); }}
	open
>
	<div class="relative bg-white rounded-t-2xl sm:rounded-xl w-full max-w-2xl p-8 space-y-4 shadow-xl max-h-[95vh] overflow-y-auto">
		<div class="flex flex-col gap-2">
			<div class="flex items-start justify-between gap-2">
				<div class="min-w-0">
					<h2 class="font-bold text-ibm-text">{isEdit ? 'Edit task' : 'New task'}</h2>
					{#if isEdit && t?.createdAt}
						<p class="text-xs text-ibm-text-muted mt-0.5">Created: {new Date(t.createdAt).toLocaleString()}</p>
					{/if}
				</div>
				<button onclick={onclose} tabindex="-1" class="text-ibm-text-muted hover:text-ibm-text shrink-0" aria-label="Close" title="Close window">✕</button>
			</div>
			<div class="flex items-center gap-2 flex-wrap">
				<button
					type="button"
					tabindex="-1"
					disabled={saving || !title.trim()}
					onclick={handleSubmit}
					class="border border-ibm-blue text-ibm-blue hover:bg-blue-50 disabled:opacity-50 font-semibold px-3 py-1 rounded-md text-xs transition-colors"
				>
					{saving ? '…' : 'Save'}
				</button>
				<button
					type="button"
					tabindex="-1"
					disabled={saving || !title.trim()}
					onclick={handleSubmitAndClose}
					title="Ctrl+S"
					class="bg-ibm-blue hover:bg-ibm-blue-dark disabled:opacity-50 text-white font-semibold px-3 py-1 rounded-md text-xs transition-colors"
				>
					{saving ? '…' : 'Save and Close'}
				</button>
				{#if isEdit}
					<button
						type="button"
						tabindex="-1"
						onclick={() => (confirmDelete = true)}
						class="border border-red-400 text-red-500 hover:bg-red-50 font-semibold px-3 py-1 rounded-md text-xs transition-colors"
					>
						Delete
					</button>
				{/if}
			</div>
		</div>

		<form onsubmit={handleSubmit} onkeydown={handleKeydown} class="space-y-3">
				<!-- Titel: autofocus + tabindex 1 -->
				<div>
					<label class="block text-xs font-semibold text-ibm-text-muted mb-1" for="task-title">Title *</label>
					<input
						id="task-title"
						type="text"
						bind:value={title}
						bind:this={titleEl}
						placeholder="What needs to be done?"
						required
						tabindex="1"
						autofocus
						class="w-full border border-ibm-gray-dark rounded-md px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-ibm-blue"
					/>
				</div>
		
				<!-- Beschreibung: tabindex 2 (im RichTextEditor) -->
				<div>
					<label class="block text-xs font-semibold text-ibm-text-muted mb-1">Details (optional)</label>
					<RichTextEditor bind:value={description} tabindex={2} />
				</div>
	
				<!-- Comments: tabindex 3 (im RichTextEditor) -->
				<div>
					<label class="block text-xs font-semibold text-ibm-text-muted mb-1">Comments (optional)</label>
					<RichTextEditor bind:value={comments} tabindex={3} placeholder="Internal notes, follow-ups, context..." />
				</div>
	
				<!-- Priority + Area (2 columns) -->
				<div class="grid grid-cols-2 gap-3">
					<div>
						<label class="block text-xs font-semibold text-ibm-text-muted mb-1" for="task-prio">Priority</label>
						<div class="flex items-center gap-1">
							<select
								id="task-prio"
								bind:value={priority}
								tabindex="4"
								class="flex-1 min-w-0 border border-ibm-gray-dark rounded-md px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-ibm-blue bg-white"
							>
								<option value="critical">🔴 Critical</option>
								<option value="high">🟠 High</option>
								<option value="medium-high">🟡 Medium-High</option>
								<option value="normal">🔵 Normal</option>
								<option value="low">🟢 Low</option>
								<option value="verylow">⚪ Very Low</option>
								<option value="someday">🩶 Someday</option>
							</select>
							<button
								type="button"
								tabindex="-1"
								onclick={raisePriority}
								disabled={priority === 'critical'}
								class="text-red-500 hover:text-red-700 disabled:opacity-25 leading-none text-xl px-0.5"
								title="Increase priority"
							>&#8679;</button>
							<button
								type="button"
								tabindex="-1"
								onclick={lowerPriority}
								disabled={priority === 'someday'}
								class="text-green-500 hover:text-green-700 disabled:opacity-25 leading-none text-xl px-0.5"
								title="Decrease priority"
							>&#8681;</button>
						</div>
					</div>
					<div class="relative">
						<label class="block text-xs font-semibold text-ibm-text-muted mb-1" for="task-area">Area</label>
						<input
							id="task-area"
							type="text"
							bind:value={area}
							tabindex="5"
							autocomplete="off"
							onfocus={() => { areaFocused = true; areaIndex = -1; }}
								onblur={() => setTimeout(() => { areaFocused = false; areaIndex = -1; }, 150)}
								onkeydown={handleAreaKeydown}
								class="w-full border border-ibm-gray-dark rounded-md px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-ibm-blue"
							/>
							{#if areaSuggestions.length > 0}
									<ul bind:this={areaListEl} class="absolute z-50 left-0 right-0 mt-0.5 bg-white border border-ibm-gray-dark rounded-md shadow-md max-h-96 overflow-y-auto text-sm">
									{#each areaSuggestions as suggestion, i}
										<li>
											<button
												type="button"
												class="w-full text-left px-3 py-2 hover:bg-blue-50 hover:text-ibm-blue {i === areaIndex ? 'bg-blue-50 text-ibm-blue' : ''}"
												onmousedown={() => { area = suggestion; areaFocused = false; areaIndex = -1; }}
											>{suggestion}</button>
										</li>
									{/each}
								</ul>
							{/if}
					</div>
				</div>
		
				<!-- Topic + Deadline (2 columns) -->
				<div class="grid grid-cols-2 gap-3">
					<div class="relative">
						<label class="block text-xs font-semibold text-ibm-text-muted mb-1" for="task-topic">Topic</label>
						<input
							id="task-topic"
							type="text"
							bind:value={topic}
							tabindex="6"
							autocomplete="off"
							onfocus={() => { topicFocused = true; topicIndex = -1; }}
								onblur={() => setTimeout(() => { topicFocused = false; topicIndex = -1; }, 150)}
								onkeydown={handleTopicKeydown}
								class="w-full border border-ibm-gray-dark rounded-md px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-ibm-blue"
							/>
							{#if topicSuggestions.length > 0}
									<ul bind:this={topicListEl} class="absolute z-50 left-0 right-0 mt-0.5 bg-white border border-ibm-gray-dark rounded-md shadow-md max-h-40 overflow-y-auto text-sm">
									{#each topicSuggestions as suggestion, i}
										<li>
											<button
												type="button"
												class="w-full text-left px-3 py-2 hover:bg-blue-50 hover:text-ibm-blue {i === topicIndex ? 'bg-blue-50 text-ibm-blue' : ''}"
												onmousedown={() => { topic = suggestion; topicFocused = false; topicIndex = -1; }}
										>{suggestion}</button>
									</li>
								{/each}
							</ul>
						{/if}
					</div>
					<div>
						<label class="block text-xs font-semibold text-ibm-text-muted mb-1" for="task-due">Due date</label>
						<div class="relative">
							<input
								id="task-due"
								type="date"
								bind:value={dueDate}
								tabindex="-1"
								class="w-full border border-ibm-gray-dark rounded-md px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-ibm-blue {dueDate ? 'pr-8' : ''}"
							/>
							{#if dueDate}
								<button
									type="button"
									tabindex="-1"
									onclick={() => (dueDate = '')}
									class="absolute right-2 top-1/2 -translate-y-1/2 text-ibm-text-muted hover:text-red-500 transition-colors leading-none text-base"
									aria-label="Clear due date"
									title="Clear due date"
								>×</button>
							{/if}
						</div>
						<div class="flex flex-wrap gap-1 mt-1.5">
							{#each quickDates as qd}
								<button
									type="button"
									tabindex="-1"
									onclick={() => (dueDate = qd.fn())}
									class="text-xs px-2 py-0.5 rounded border border-ibm-gray-dark text-ibm-text-muted hover:border-ibm-blue hover:text-ibm-blue transition-colors"
								>{qd.label}</button>
							{/each}
						</div>
					</div>
				</div>
		
				<!-- Tags -->
				<div>
					<label class="block text-xs font-semibold text-ibm-text-muted mb-1" for="task-tags">Tags (optional)</label>
					<!-- Hinzugefügte Tags als Pills -->
					{#if tags.length > 0}
						<div class="flex flex-wrap gap-1 mb-1.5">
							{#each tags as tag}
								<span class="inline-flex items-center gap-1 text-xs bg-blue-50 text-blue-700 border border-blue-200 px-2 py-0.5 rounded">
									#{tag}
									<button
										type="button"
										tabindex="-1"
										onclick={() => removeTag(tag)}
										class="text-blue-400 hover:text-blue-700 leading-none"
										aria-label="Tag entfernen"
									>×</button>
								</span>
							{/each}
						</div>
					{/if}
					<input
						id="task-tags"
						type="text"
						bind:value={tagInput}
						list="tag-suggestions"
						onkeydown={handleTagKeydown}
						onchange={() => { if (tagInput.trim()) addTag(tagInput); }}
						placeholder="Enter tag, press Enter or , to add…"
						tabindex="7"
						class="w-full border border-ibm-gray-dark rounded-md px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-ibm-blue"
					/>
					<datalist id="tag-suggestions">
						{#each tagSuggestions as tg}<option value={tg}></option>{/each}
					</datalist>
				</div>
	
				<!-- Mark as Done Checkbox (nur im Edit-Modus) -->
				{#if isEdit}
					<label class="flex items-center gap-2 cursor-pointer select-none text-sm text-ibm-text">
						<input
							type="checkbox"
							bind:checked={markAsDone}
							tabindex="8"
							class="w-4 h-4 rounded border-ibm-gray-dark accent-ibm-blue cursor-pointer"
						/>
						Mark as Done
					</label>
				{/if}
	
				<!-- Buttons: Save (offen lassen) + Save and Close (Ctrl+S) -->
				<div class="flex gap-2">
					<button
						type="submit"
						tabindex={isEdit ? 9 : 8}
						disabled={saving || !title.trim()}
						class="flex-1 border border-ibm-blue text-ibm-blue hover:bg-blue-50 disabled:opacity-50 font-semibold py-2.5 rounded-md text-sm transition-colors"
					>
						{saving ? 'Saving...' : 'Save'}
					</button>
					<button
						type="button"
						tabindex={isEdit ? 10 : 9}
						disabled={saving || !title.trim()}
						onclick={handleSubmitAndClose}
						title="Ctrl+S"
						class="relative group flex-1 bg-ibm-blue hover:bg-ibm-blue-dark disabled:opacity-50 text-white font-semibold py-2.5 rounded-md text-sm transition-colors"
					>
						{saving ? 'Saving...' : 'Save and Close'}
						<span class="pointer-events-none absolute -top-8 left-1/2 -translate-x-1/2 whitespace-nowrap rounded bg-gray-800 px-2 py-0.5 text-xs text-white opacity-0 group-hover:opacity-100 transition-opacity">
							Ctrl+S
						</span>
					</button>
					{#if isEdit}
						<button
							type="button"
							tabindex={isEdit ? 11 : -1}
							onclick={() => (confirmDelete = true)}
							class="flex-1 border border-red-400 text-red-500 hover:bg-red-50 font-semibold py-2.5 rounded-md text-sm transition-colors"
						>
							Delete
						</button>
					{/if}
				</div>
			</form>
	
			<!-- Bestätigungsdialog: Löschen -->
			{#if confirmDelete}
				<!-- svelte-ignore a11y_click_events_have_key_events a11y_no_noninteractive_element_interactions -->
				<div
					class="absolute inset-0 flex items-center justify-center bg-black/30 rounded-t-2xl sm:rounded-xl z-10"
					onmousedown={(e) => { if (e.target === e.currentTarget) confirmDelete = false; }}
				>
					<div class="bg-white rounded-xl shadow-xl p-6 mx-4 w-full max-w-sm space-y-4">
						<h3 class="font-bold text-ibm-text text-base">Delete task?</h3>
						<p class="text-sm text-ibm-text-muted">
							Are you sure you want to delete <span class="font-semibold text-ibm-text">"{title}"</span>? This cannot be undone.
						</p>
						<div class="flex gap-2">
							<button
								type="button"
								onclick={() => (confirmDelete = false)}
								class="flex-1 border border-ibm-gray-dark text-ibm-text hover:bg-gray-50 font-semibold py-2 rounded-md text-sm transition-colors"
							>
								Cancel
							</button>
							<button
								type="button"
								onclick={handleDelete}
								class="flex-1 bg-red-500 hover:bg-red-600 text-white font-semibold py-2 rounded-md text-sm transition-colors"
							>
								Delete
							</button>
						</div>
					</div>
				</div>
			{/if}
		</div>
	</dialog>
