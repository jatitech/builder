<template>
	<Dialog v-model="showTemplatesDialog" size="5xl" bare>
		<template #default>
			<FrappeDialog.Title class="sr-only">{{ __("Create a new page") }}</FrappeDialog.Title>
			<FrappeDialog.Description class="sr-only">
				{{ __("Start from a blank page or pick a page from a template.") }}
			</FrappeDialog.Description>
			<div class="relative flex h-[85vh] min-h-[660px] flex-col overflow-hidden">
				<TemplateGallery class="min-h-0 flex-1" />
				<Button
					icon="lucide-x"
					variant="subtle"
					class="absolute right-5 top-5"
					@click="showTemplatesDialog = false"></Button>
			</div>
		</template>
	</Dialog>
</template>
<script setup lang="ts">
import { __ } from "@/translation";
import Dialog from "@/components/Controls/Dialog.vue";
import { useDashboardState } from "@/composables/useDashboardState";
import { Button, Dialog as FrappeDialog } from "frappe-ui";
import { useTelemetry } from "@framework/ui/telemetry";
import { watch } from "vue";
import TemplateGallery from "./TemplateGallery.vue";

const { showTemplatesDialog } = useDashboardState();
const { capture } = useTelemetry();

watch(showTemplatesDialog, (open) => {
	if (!open) return;
});
</script>
