<template>
    <div class="dbx-json-node leading-5">
        <div v-if="isExpandable && entries.length > 0" class="flex items-start gap-1">
            <button
                type="button"
                @click="isOpen = !isOpen"
                class="mt-0.5 inline-flex h-4 w-4 shrink-0 items-center justify-center rounded text-slate-500 hover:bg-slate-200/80 hover:text-slate-800"
                :aria-label="isOpen ? 'Collapse node' : 'Expand node'"
            >
                <svg
                    class="h-3 w-3 transition-transform duration-150"
                    :class="{ 'rotate-90': isOpen }"
                    viewBox="0 0 20 20"
                    fill="currentColor"
                >
                    <path
                        fill-rule="evenodd"
                        d="M7.21 14.77a.75.75 0 01.02-1.06L11.168 10 7.23 6.29a.75.75 0 111.04-1.08l4.5 4.25a.75.75 0 010 1.08l-4.5 4.25a.75.75 0 01-1.06-.02z"
                        clip-rule="evenodd"
                    />
                </svg>
            </button>

            <div class="min-w-0 flex-1">
                <span v-if="nodeKey !== null" class="text-indigo-700 font-medium">"{{ nodeKey }}"</span>
                <span v-if="nodeKey !== null" class="text-slate-500 mr-1">:</span>
                <button
                    type="button"
                    @click="isOpen = !isOpen"
                    class="text-slate-600 hover:text-slate-900"
                >
                    <span>{{ isArray ? '[' : '{' }}</span>
                    <span v-if="!isOpen" class="mx-1 rounded bg-slate-200/70 px-1.5 py-0.5 text-[11px] text-slate-600">
                        {{ summaryLabel }}
                    </span>
                    <span v-if="!isOpen">{{ isArray ? ']' : '}' }}{{ trailingComma }}</span>
                </button>

                <div v-if="isOpen" class="ml-4 border-l border-slate-200 pl-3">
                    <JsonTreeNode
                        v-for="(entry, idx) in entries"
                        :key="entry.key"
                        :node-key="isArray ? null : String(entry.key)"
                        :value="entry.val"
                        :is-last="idx === entries.length - 1"
                        :depth="depth + 1"
                        :expand-signal="expandSignal"
                    />
                </div>
                <div v-if="isOpen" class="text-slate-600">
                    {{ isArray ? ']' : '}' }}{{ trailingComma }}
                </div>
            </div>
        </div>

        <div v-else-if="isExpandable" class="flex items-start gap-1 pl-5">
            <span v-if="nodeKey !== null" class="shrink-0 text-indigo-700 font-medium">"{{ nodeKey }}"</span>
            <span v-if="nodeKey !== null" class="shrink-0 text-slate-500 mr-1">:</span>
            <span class="text-slate-500">{{ isArray ? '[]' : '{}' }}{{ trailingComma }}</span>
        </div>

        <div v-else class="flex items-start gap-1 pl-5">
            <span v-if="nodeKey !== null" class="shrink-0 text-indigo-700 font-medium">"{{ nodeKey }}"</span>
            <span v-if="nodeKey !== null" class="shrink-0 text-slate-500 mr-1">:</span>
            <span :class="primitiveClass" class="break-words whitespace-pre-wrap">{{ formattedPrimitive }}</span><span class="text-slate-500">{{ trailingComma }}</span>
        </div>
    </div>
</template>

<script setup>
import { computed, ref, watch } from 'vue';

const props = defineProps({
    nodeKey: {
        type: String,
        default: null,
    },
    value: {
        type: [Object, Array, String, Number, Boolean],
        default: null,
    },
    isLast: {
        type: Boolean,
        default: true,
    },
    depth: {
        type: Number,
        default: 0,
    },
    expandSignal: {
        type: Object,
        default: () => ({ version: 0, expand: true }),
    },
});

const isArray = computed(() => Array.isArray(props.value));
const isObject = computed(() => props.value !== null && typeof props.value === 'object' && !isArray.value);
const isExpandable = computed(() => isArray.value || isObject.value);

const isOpen = ref(props.depth < 2);

watch(
    () => props.expandSignal?.version,
    () => {
        if (props.expandSignal) {
            isOpen.value = Boolean(props.expandSignal.expand);
        }
    }
);

const entries = computed(() => {
    if (isArray.value) {
        return props.value.map((val, idx) => ({ key: idx, val }));
    }
    if (isObject.value) {
        return Object.entries(props.value).map(([key, val]) => ({ key, val }));
    }
    return [];
});

const summaryLabel = computed(() => {
    const count = entries.value.length;
    if (isArray.value) {
        return count === 1 ? '1 item' : `${count} items`;
    }
    return count === 1 ? '1 key' : `${count} keys`;
});

const trailingComma = computed(() => (props.isLast ? '' : ','));

const formattedPrimitive = computed(() => {
    if (props.value === null || props.value === undefined) {
        return 'null';
    }
    if (typeof props.value === 'string') {
        return JSON.stringify(props.value);
    }
    return String(props.value);
});

const primitiveClass = computed(() => {
    if (props.value === null || props.value === undefined) {
        return 'text-slate-400 italic';
    }
    if (typeof props.value === 'string') {
        return 'text-emerald-700';
    }
    if (typeof props.value === 'number') {
        return 'text-blue-600';
    }
    if (typeof props.value === 'boolean') {
        return 'text-amber-600 font-semibold';
    }
    return 'text-slate-700';
});
</script>
