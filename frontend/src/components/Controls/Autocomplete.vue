<template>
	<div class="group/autocomplete relative" ref="containerRef">
		<!-- the query stays ours: Combobox would write its own label for the value, and drop typed text on close -->
		<Combobox
			:open="isOpen && hasContent"
			:modelValue="modelValue"
			:query="searchQuery"
			:options="displayOptions"
			:filterable="false"
			openOnFocus
			:placeholder="placeholder"
			class="group w-full menu-max-w-80 [&_input]:w-full"
			:class="{ 'hover:!gap-[3px]': canShowArrows }"
			:style="inputStyle"
			@update:open="isOpen = $event"
			@update:query="() => {}"
			@update:modelValue="selectOption"
			@input="searchQuery = ($event.target as HTMLInputElement).value"
			@focus="handleFocus"
			@blur="handleBlur"
			@keydown.down="arrowedToOption = true"
			@keydown.up="arrowedToOption = true"
			@keydown.enter="handleEnter">
			<template #prefix>
				<slot name="prefix" />
			</template>
			<template #suffix>
				<span
					v-if="hasOverflow"
					class="pointer-events-none relative z-10 -ml-6 w-4 flex-shrink-0 self-stretch bg-gradient-to-r from-transparent to-surface-gray-2 group-focus-within:hidden group-hover:to-surface-gray-3"
					aria-hidden="true" />
				<div class="flex items-center gap-0.5">
					<NumberArrows
						v-if="canShowArrows"
						:modelValue="hasNumber"
						@increment="incrementValue"
						@decrement="decrementValue" />

					<button
						v-if="hasValue"
						class="flex-shrink-0 cursor-pointer text-ink-gray-4 hover:text-ink-gray-5"
						tabindex="-1"
						@click.stop="clearSelection"
						@mousedown.prevent>
						<span class="lucide-x size-3.5" />
					</button>
				</div>
			</template>
			<template #item="{ item }">
				<div :data-value="item.value" class="group flex w-full items-center gap-2 px-2 py-1.5 text-sm">
					<component v-if="item.prefix" :is="item.prefix" class="h-4 w-4 flex-shrink-0" />
					<MiddleTruncate :text="item.label" :style="resolveLabelStyle(item as Option)" />
					<component
						v-if="item.suffix"
						:is="item.suffix"
						class="h-4 min-w-4 flex-shrink-0 opacity-60 group-hover:opacity-100"
						@mousedown.stop.prevent
						@click.stop.prevent />
				</div>
			</template>
			<template v-if="actionButton" #footer>
				<div class="border-t border-outline-gray-2 bg-surface-gray-1">
					<component v-if="actionButton.component" :is="actionButton.component" @change="refreshOptions" />
					<Button
						v-else
						:icon-left="actionButton.icon"
						variant="ghost"
						class="w-full justify-start rounded-none text-sm"
						@click="actionButton.handler">
						{{ actionButton.label }}
					</Button>
				</div>
			</template>
		</Combobox>
	</div>
</template>

<script setup lang="ts">
import { __ } from "@/translation";
import NumberArrows from "@/components/Controls/NumberArrows.vue";
import { useNumberInput } from "@/utils/useNumberInput";
import { useResizeObserver } from "@vueuse/core";
import { Combobox } from "frappe-ui";
import type { Component, StyleValue } from "vue";
import { computed, nextTick, onMounted, ref, useAttrs, watch } from "vue";
import MiddleTruncate from "../MiddleTruncate.vue";

interface Option {
	label: string;
	value: string;
	prefix?: Component;
	suffix?: Component;
	disabled?: boolean;
	// a getter is resolved during render, so styles backed by a reactive source (such as
	// a font preview that is still loading) reapply once that source settles
	labelStyle?: StyleValue | (() => StyleValue | undefined);
}

interface OptionGroup {
	group: string;
	hideLabel?: boolean;
	options: Option[];
}

interface ActionButton {
	// label/handler/icon drive the default button; omit them when supplying a `component`
	label?: string;
	handler?: () => void;
	icon?: string;
	component?: Component;
}

interface Props {
	options?: (Option | OptionGroup)[];
	getOptions?: (query: string) => Promise<(Option | OptionGroup)[]>;
	modelValue?: string | null;
	// what to show for the current value when it reads badly on its own, e.g. a
	// token's name instead of var(--id); the combobox still selects by value
	displayValue?: string | null;
	placeholder?: string;
	// styles the field's own text, for values that are worth rendering as a specimen
	// (a font family set in that family); the options keep using `labelStyle`
	inputStyle?: StyleValue;
	showInputAsOption?: boolean;
	actionButton?: ActionButton;
	allowArbitraryValue?: boolean;
	selectOnFocus?: boolean;
	disabled?: boolean;
}

const props = withDefaults(defineProps<Props>(), {
	options: () => [],
	placeholder: __("Search"),
	showInputAsOption: false,
	allowArbitraryValue: true,
});

const emit = defineEmits<{
	"update:modelValue": [value: string | null];
	focus: [];
	blur: [];
}>();

const containerRef = ref<HTMLElement | null>(null);
const isOpen = ref(false);
const searchQuery = ref("");
// Enter commits an option the user arrowed to, even over typed text; a highlight that only
// followed the typing leaves Enter to submit what was typed
const arrowedToOption = ref(false);
const asyncOptions = ref<(Option | OptionGroup)[]>([]);
const hasValue = computed(() => props.modelValue != null && props.modelValue !== "");
const optionEntries = computed(() => (props.getOptions ? asyncOptions.value : props.options));
const allOptions = computed(() =>
	optionEntries.value.flatMap((entry) => ("group" in entry ? entry.options : entry)),
);

const hasOverflow = ref(false);

const checkOverflow = () => {
	const input = containerRef.value?.querySelector("input");
	hasOverflow.value = !!input && input.scrollWidth > input.clientWidth;
};

useResizeObserver(containerRef, checkOverflow);
onMounted(checkOverflow);

const attrs = useAttrs();

const { hasNumber, incrementValue, decrementValue } = useNumberInput({
	getValue: () => props.modelValue,
	setValue: (v) => emit("update:modelValue", v),
	getAttrs: () => attrs,
});

const isStrictNumber = computed(() => {
	if (typeof props.modelValue !== "string") return false;
	const nonNumericValues = allOptions.value.map((opt) => opt.value);
	if (nonNumericValues.includes(props.modelValue)) return false;
	return /^\d*\.?\d+(px|%|em|rem)?$/.test(props.modelValue.trim());
});

const canShowArrows = computed(() => hasNumber.value && isStrictNumber.value);

const displayOptions = computed(() => {
	const query = searchQuery.value;
	let options = optionEntries.value;
	if (!isUntouched(query)) {
		const matches = (opt: Option) => opt.label.toLowerCase().includes(query.toLowerCase());
		options = options
			.map((entry) => ("group" in entry ? { ...entry, options: entry.options.filter(matches) } : entry))
			.filter((entry) => ("group" in entry ? entry.options.length : matches(entry)));
	}
	if (props.showInputAsOption && query && !allOptions.value.some((opt) => opt.value === query)) {
		options = [{ label: query, value: query }, ...options];
	}
	return options;
});

const hasContent = computed(() => displayOptions.value.length > 0 || Boolean(props.actionButton));

// Combobox sends null once the text is emptied, but only the clear button clears the value
const selectOption = (value?: string | number | null) => {
	if (value == null) return;
	emit("update:modelValue", String(value));
	nextTick(syncSearchQuery);
};

const getDisplayValue = (item: any): string => {
	if (typeof item === "object") return item?.label || item?.value || "";
	if (props.displayValue != null && item === props.modelValue) return props.displayValue;
	const found = allOptions.value.find((opt) => opt.value === item);
	return found?.label || item || "";
};

const refreshOptions = async (query = "") => {
	if (!props.getOptions) return;
	try {
		asyncOptions.value = await props.getOptions(query);
	} catch (error) {
		console.error("Failed to load options:", error);
	}
};

const resolveLabelStyle = (option: Option): StyleValue | undefined =>
	typeof option.labelStyle === "function" ? option.labelStyle() : option.labelStyle;

const clearSelection = () => emit("update:modelValue", null);

const getInputValue = (event: Event) => (event.target as HTMLInputElement)?.value?.trim();

const syncSearchQuery = () => (searchQuery.value = getDisplayValue(props.modelValue));

// select() also focuses, so skip it once a popover opened on this focus and took it
const handleFocus = (event: FocusEvent) => {
	const input = event.target as HTMLInputElement;
	if (props.selectOnFocus) setTimeout(() => document.activeElement === input && input.select());
	emit("focus");
};

// a rejected submission leaves the model as is, so the text resyncs to it
const submitArbitraryValue = (inputValue: string) => {
	if (!inputValue) return;
	const matchingOption = allOptions.value.find((opt) => opt.label.toLowerCase() === inputValue.toLowerCase());
	emit("update:modelValue", matchingOption?.value ?? inputValue);
	isOpen.value = false;
	nextTick(syncSearchQuery);
};

// the input still shows the current selection, i.e. nothing was typed over it
const isUntouched = (inputValue: string) =>
	!inputValue || inputValue === getDisplayValue(props.modelValue) || inputValue === (props.modelValue ?? "");

const handleEnter = (event: KeyboardEvent) => {
	if (!props.allowArbitraryValue) return;
	const highlightedItem = document.querySelector(
		"[data-slot='combobox-item'][data-highlighted] [data-value]",
	);
	const inputValue = getInputValue(event);
	// let the combobox commit what is highlighted: the user arrowed to it, nothing was
	// typed over the current value, or what was typed is that option
	if (highlightedItem && (arrowedToOption.value || isUntouched(inputValue))) return;
	if (highlightedItem && inputValue) {
		const highlightedValue = highlightedItem.getAttribute("data-value");
		const matchingOption = allOptions.value.find((opt) => opt.value === highlightedValue);
		if (matchingOption && matchingOption.label.toLowerCase() === inputValue.toLowerCase()) return;
	}
	event.preventDefault();
	event.stopPropagation();
	submitArbitraryValue(inputValue);
};

const handleBlur = (event: FocusEvent) => {
	const relatedTarget = event.relatedTarget as HTMLElement | null;
	if (
		relatedTarget &&
		(containerRef.value?.contains(relatedTarget) || relatedTarget.closest("[data-slot='combobox-content']"))
	) {
		emit("blur");
		return;
	}
	isOpen.value = false;
	// input still matches the selected value: skip the label lookup.
	// duplicate labels would otherwise resolve to the wrong option.
	const inputValue = getInputValue(event);
	if (props.allowArbitraryValue && inputValue !== getDisplayValue(props.modelValue)) {
		submitArbitraryValue(inputValue);
	}
	emit("blur");
};

watch(searchQuery, (query) => {
	arrowedToOption.value = false;
	if (props.getOptions) refreshOptions(query);
});
watch([searchQuery, () => props.modelValue, allOptions], () => nextTick(checkOverflow), { flush: "post" });
// seed the search term with the option's label, not the raw value: it is what the
// input shows, what filterOptions windows the list around, and what Enter compares
// against (a value like "700" would otherwise read as text typed over "Bold")
watch(() => props.modelValue, syncSearchQuery, { immediate: true });
// refreshed options must not clobber what is being typed
watch(allOptions, () => !isOpen.value && syncSearchQuery());

watch(isOpen, (val) => {
	if (!val) arrowedToOption.value = false;
});

if (props.getOptions) refreshOptions();

defineExpose({
	refreshOptions,
	clearSelection,
});
</script>
