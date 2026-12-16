<template>
    <div v-if="isEmpty" class="inline-flex items-center rounded-md border border-slate-200 bg-slate-50 px-2.5 py-1 font-mono text-xs text-slate-500">
        {{ Array.isArray(parsed) ? '[]' : '{}' }}
    </div>

    <div v-else class="rounded-lg border border-slate-200 bg-slate-50/70 overflow-hidden">
        <!-- Toolbar -->
        <div class="flex flex-wrap items-center justify-between gap-2 border-b border-slate-200 bg-white/80 px-3 py-1.5">
            <div class="inline-flex items-center gap-1 rounded border border-slate-200 bg-slate-50 p-0.5">
                <button
                    type="button"
                    @click="mode = 'tree'"
                    class="rounded px-2 py-0.5 text-[11px] font-semibold transition"
                    :class="mode === 'tree' ? 'bg-white text-indigo-700 shadow-xs' : 'text-slate-600 hover:text-slate-900'"
                >
                    Pretty Tree
                </button>
                <button
                    type="button"
                    @click="mode = 'raw'"
                    class="rounded px-2 py-0.5 text-[11px] font-semibold transition"
                    :class="mode === 'raw' ? 'bg-white text-indigo-700 shadow-xs' : 'text-slate-600 hover:text-slate-900'"
                >
                    Raw
                </button>
            </div>

            <div class="flex items-center gap-1.5">
                <template v-if="mode === 'tree'">
                    <button
                        type="button"
                        @click="triggerAll(true)"
                        class="rounded border border-slate-200 bg-white px-2 py-0.5 text-[11px] font-medium text-slate-700 hover:border-indigo-300 hover:text-indigo-700"
                    >
                        Expand All
                    </button>
                    <button
                        type="button"
                        @click="triggerAll(false)"
                        class="rounded border border-slate-200 bg-white px-2 py-0.5 text-[11px] font-medium text-slate-700 hover:border-indigo-300 hover:text-indigo-700"
                    >
                        Collapse All
                    </button>
                </template>
                <button
                    type="button"
                    @click="copyJson"
                    class="rounded border border-slate-200 bg-white px-2 py-0.5 text-[11px] font-medium text-slate-700 hover:border-indigo-300 hover:text-indigo-700"
                >
                    {{ copied ? 'Copied!' : 'Copy JSON' }}
                </button>
            </div>
        </div>

        <!-- Body -->
        <div class="max-h-96 overflow-auto p-3 font-mono text-xs custom-scrollbar">
            <JsonTreeNode
                v-if="mode === 'tree' && parsed !== null"
                :value="parsed"
                :is-last="true"
                :depth="0"
                :expand-signal="expandSignal"
            />
            <pre v-else class="whitespace-pre-wrap break-words text-slate-700">{{ prettyRaw }}</pre>
        </div>
    </div>
</template>

<script setup>
import { computed, ref } from 'vue';
import JsonTreeNode from './JsonTreeNode.vue';

const props = defineProps({
    value: {
        type: [Object, Array, String],
        required: true,
    },
});

const mode = ref('tree');
const copied = ref(false);
const expandSignal = ref({ version: 0, expand: true });

const parsed = computed(() => {
    if (props.value !== null && typeof props.value === 'object') {
        return props.value;
    }
    if (typeof props.value === 'string') {
        try {
            const p = JSON.parse(props.value);
            return p !== null && typeof p === 'object' ? p : null;
        } catch {
            return null;
        }
    }
    return null;
});

const isEmpty = computed(() => {
    if (parsed.value === null) {
        return false;
    }
    if (Array.isArray(parsed.value)) {
        return parsed.value.length === 0;
    }
    return Object.keys(parsed.value).length === 0;
});

const prettyRaw = computed(() => {
    if (parsed.value !== null) {
        return JSON.stringify(parsed.value, null, 2);
    }
    return String(props.value ?? '');
});

const triggerAll = (expand) => {
    expandSignal.value = {
        version: expandSignal.value.version + 1,
        expand,
    };
};

const copyJson = async () => {
    try {
        await navigator.clipboard.writeText(prettyRaw.value);
        copied.value = true;
        window.setTimeout(() => {
            copied.value = false;
        }, 1500);
    } catch {
        // Ignore clipboard permission errors
    }
};
</script>
