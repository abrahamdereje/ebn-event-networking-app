<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

const props = defineProps({
    options: Array
})

const selected = defineModel()

const isOpen = ref(false)
const search = ref('')
const wrapper = ref(null)

const remaining = computed(() => 3 - selected.value.length)

const filtered = computed(() => {
    return props.options.filter(o =>
        o.toLowerCase().includes(search.value.toLowerCase()) &&
        !selected.value.includes(o)
    )
})

function select(option) {
    if (selected.value.length >= 3) return

    selected.value.push(option)
    search.value = ''
    // Don't close dropdown here - let user continue selecting
}

function remove(option) {
    selected.value = selected.value.filter(i => i !== option)
}

function close(e) {
    // Check if click is outside the wrapper element
    if (wrapper.value && !wrapper.value.contains(e.target)) {
        isOpen.value = false
    }
}

onMounted(() => document.addEventListener('click', close))
onBeforeUnmount(() => document.removeEventListener('click', close))
</script>

<template>
    <div class="wrap" ref="wrapper">

        <div class="box" @click="isOpen = true">

            <div class="left">

                <div class="tags">
                    <span v-for="t in selected" :key="t" class="tag">
                        {{ t }}
                        <b @click.stop="remove(t)">×</b>
                    </span>

                    <input v-model="search" :placeholder="selected.length ? '' : 'Search categories...'"
                        :disabled="selected.length >= 3" />
                </div>

            </div>

            <div class="meta">
                {{ selected.length }}/3
            </div>

        </div>

        <div v-if="isOpen" class="dropdown">
            <div v-for="o in filtered" :key="o" class="item" @click="select(o)">
                {{ o }}
            </div>

            <div v-if="filtered.length === 0" class="empty">
                No options
            </div>
        </div>

        <div class="hint" v-if="selected.length >= 3">
            Maximum 3 categories reached
        </div>

    </div>
</template>

<style scoped>
.wrap {
    position: relative;
    width: 100%;
    max-width: 900px;
}

.box {
    background: #fff;
    border: 1px solid #e6e8ee;
    border-radius: 14px;
    padding: 12px 14px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    min-height: 52px;
    cursor: text;
    transition: border-color 0.2s ease;
}

.box:hover {
    border-color: #cfd6e4;
}

.left {
    flex: 1;
}

.tags {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    align-items: center;
}

input {
    border: none;
    outline: none;
    font-size: 14px;
    flex: 1;
    min-width: 180px;
    background: transparent;
}

input:disabled {
    background: #f9fafb;
    cursor: not-allowed;
}

.tag {
    background: #111827;
    color: white;
    font-size: 12px;
    padding: 6px 10px;
    border-radius: 8px;
    display: flex;
    gap: 6px;
    align-items: center;
}

.tag b {
    cursor: pointer;
    opacity: 0.7;
    font-weight: normal;
    font-size: 16px;
}

.tag b:hover {
    opacity: 1;
}

.meta {
    font-size: 12px;
    color: #6b7280;
    font-weight: 500;
}

.dropdown {
    position: absolute;
    width: 100%;
    background: white;
    border: 1px solid #e6e8ee;
    border-radius: 12px;
    margin-top: 6px;
    overflow: hidden;
    z-index: 50;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    max-height: 280px;
    overflow-y: auto;
}

.item {
    padding: 10px 12px;
    cursor: pointer;
    transition: background 0.15s ease;
}

.item:hover {
    background: #f3f4f6;
}

.empty {
    padding: 10px 12px;
    color: #9ca3af;
    font-size: 13px;
}

.hint {
    margin-top: 8px;
    font-size: 12px;
    color: #ef4444;
}
</style>