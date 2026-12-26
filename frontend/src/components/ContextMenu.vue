<template>
	<FrappeContextMenu v-model:open="visible" :options="menuOptions">
		<span ref="triggerRef" />
	</FrappeContextMenu>
</template>
<script setup lang="ts">
import { ContextMenu as FrappeContextMenu } from "frappe-ui";
import { computed, ref, watch } from "vue";

// each caller types its own option list. A generic here would break
// InstanceType<typeof ContextMenu>, which all three callers use.
interface ContextMenuOption {
	label: string;
	action: (context: any) => void;
	condition?: (context: any) => boolean;
	disabled?: (context: any) => boolean;
}

const props = withDefaults(
	defineProps<{
		options?: ContextMenuOption[];
		// callers whose items close over their own scope pass nothing
		context?: unknown;
	}>(),
	{
		options: () => [],
	},
);

const emit = defineEmits({
	select: (action: (context: any) => void) => action,
	hide: () => true,
});

const visible = ref(false);
const triggerRef = ref<HTMLElement | null>(null);

watch(visible, (open) => {
	if (!open) emit("hide");
});

// callers set the context as they open the menu, so no option may read it before that
const menuOptions = computed(() => {
	if (!visible.value) return [];
	return props.options.map((option) => ({
		label: option.label,
		condition: () => !option.condition || option.condition(props.context),
		disabled: option.disabled?.(props.context),
		onClick: () => handleClick(option.action),
	}));
});

const handleClick = (action: (context: any) => void) => {
	action(props.context);
	emit("select", action);
};

// FrappeContextMenu opens at a right click on its own trigger, so pass this one on
const show = (event: MouseEvent) => {
	triggerRef.value?.dispatchEvent(
		new MouseEvent("contextmenu", { button: 2, clientX: event.clientX, clientY: event.clientY }),
	);
	event.preventDefault();
	event.stopPropagation();
};

const hide = () => {
	visible.value = false;
};

defineExpose({
	show,
	hide,
});
</script>
