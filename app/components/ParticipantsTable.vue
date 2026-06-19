<script setup>
defineProps({
    data: Array
})

// Helper function to normalize phone numbers
function normalizePhone(phone) {
    if (!phone || phone === 'VIP Guest' || phone.includes('Paid by')) return null

    // Remove any spaces, dashes, or plus signs
    let cleaned = String(phone).replace(/[\s\-+]/g, '')

    // If it starts with 2519 or 2517, add + prefix
    if (cleaned.startsWith('2519') || cleaned.startsWith('2517')) {
        return '+' + cleaned
    }

    // If it starts with 09 or 07, convert to +251 format
    if (cleaned.startsWith('09')) {
        return '+251' + cleaned.substring(1)
    }
    if (cleaned.startsWith('07')) {
        return '+251' + cleaned.substring(1)
    }

    // If it's 10 digits and starts with 9, assume +251 format
    if (cleaned.length === 10 && cleaned.startsWith('9')) {
        return '+251' + cleaned
    }

    // If it's 9 digits and starts with 9, assume +251 format
    if (cleaned.length === 9 && cleaned.startsWith('9')) {
        return '+251' + cleaned
    }

    // If it already starts with +251, return as is
    if (cleaned.startsWith('251') && cleaned.length >= 12) {
        return '+' + cleaned
    }

    return null
}
</script>

<template>
    <div class="table-container">
        <div class="table">
            <div class="row head">
                <div>Name</div>
                <div>Company</div>
                <div>Email</div>
                <div>Phone</div>
                <div>Business Type</div>
            </div>

            <div v-for="p in data" :key="p.email || p.full_name" class="row">
                <div data-label="Name">
                    <strong>{{ p.full_name }}</strong>
                </div>
                <div data-label="Company">{{ p.company || '-' }}</div>
                <div data-label="Email">
                    <a :href="'mailto:' + p.email"
                        v-if="p.email && p.email !== 'VIP Guest' && !p.email.includes('Paid by') && !p.email.includes('Paid by') && !p.email.includes('Vision Fund')">
                        {{ p.email }}
                    </a>
                    <span v-else class="muted">-</span>
                </div>
                <div data-label="Phone">
                    <a :href="'tel:' + normalizePhone(p.phone_number)" v-if="normalizePhone(p.phone_number)">
                        {{ normalizePhone(p.phone_number) }}
                    </a>
                    <span v-else class="muted">-</span>
                </div>
                <div data-label="Business Type">
                    <span class="badge">{{ p.assigned_category || 'Uncategorized' }}</span>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.table-container {
    margin-top: 0;
    overflow-x: auto;
    border-radius: 16px;
    background: #fff;
    border: 1px solid #eef2f6;
}

.table {
    min-width: 700px;
    width: 100%;
}

.row {
    display: grid;
    grid-template-columns: 1.2fr 1.2fr 1.5fr 1fr 1fr;
    padding: 14px 20px;
    font-size: 13px;
    border-bottom: 1px solid #f0f2f5;
    gap: 16px;
    align-items: center;
}

.row:last-child {
    border-bottom: none;
}

.row:hover:not(.head) {
    background: #fafbfc;
}

.head {
    background: #f8f9fc;
    font-weight: 600;
    color: #1e293b;
    border-bottom: 1px solid #e2e8f0;
    font-size: 12px;
    text-transform: uppercase;
    letter-spacing: 0.3px;
}

.badge {
    display: inline-block;
    padding: 4px 12px;
    background: #eef2ff;
    color: #4338ca;
    border-radius: 20px;
    font-size: 11px;
    font-weight: 500;
    white-space: nowrap;
}

.muted {
    color: #94a3b8;
}

a {
    color: #3b82f6;
    text-decoration: none;
    font-size: 12px;
}

a:hover {
    text-decoration: underline;
}

strong {
    font-weight: 600;
    color: #0f172a;
}

/* Mobile responsive */
@media (max-width: 768px) {
    .table-container {
        border-radius: 12px;
    }

    .row {
        grid-template-columns: 1fr;
        padding: 14px 16px;
        gap: 10px;
    }

    .row.head {
        display: none;
    }

    .row>div {
        padding-left: 100px;
        position: relative;
        min-height: 28px;
        display: flex;
        align-items: center;
        word-break: break-word;
    }

    .row>div::before {
        content: attr(data-label);
        position: absolute;
        left: 0;
        font-weight: 600;
        color: #64748b;
        font-size: 11px;
        text-transform: uppercase;
        letter-spacing: 0.3px;
    }

    .badge {
        white-space: normal;
        word-break: break-word;
    }

    a {
        word-break: break-all;
    }
}
</style>