<script setup>
import participants from '../data/participants.json'
import categories from '../data/categories.json'

const selected = ref([])

const filtered = computed(() => {
    if (selected.value.length === 0) return []

    return participants.filter(p =>
        selected.value.includes(p.assigned_category)
    )
})
</script>

<template>
    <div class="page">
        <!-- Hero Banner - Smaller -->
        <div class="hero-banner">
            <div class="hero-content">
                <div class="hero-text">
                    <h1>Welcome to EBN Ethiopia</h1>
                    <p class="hero-subtitle">Networking Hub</p>
                    <p class="hero-description">Connect, collaborate, and grow your network
                    </p>
                </div>
                <div class="hero-stats">
                    <div class="stat">
                        <span class="stat-number">250+</span>
                        <span class="stat-label">Participants</span>
                    </div>
                    <div class="stat">
                        <span class="stat-number">8</span>
                        <span class="stat-label">Business Types</span>
                    </div>
                </div>
            </div>
        </div>

        <div class="container">
            <div class="main-layout">
                <!-- Poster Section - Moves to top on mobile -->
                <div class="poster-section">
                    <div class="poster-card">
                        <img src="/poster.jpg" alt="Heaven on Business Event Poster" class="poster-image" />
                    </div>
                </div>

                <!-- Left Column - Participants Section -->
                <div class="participants-section">
              
                    <div class="filter-section">
                        <div class="filter-info">
                            <span class="info-text">
                                <svg width="20" height="20" viewBox="0 0 24 24" fill="none"
                                    xmlns="http://www.w3.org/2000/svg">
                                    <circle cx="12" cy="12" r="10" stroke="currentColor" stroke-width="1.5" />
                                    <path d="M12 10V16" stroke="currentColor" stroke-width="1.5"
                                        stroke-linecap="round" />
                                    <path d="M12 7H12.01" stroke="currentColor" stroke-width="2"
                                        stroke-linecap="round" />
                                </svg>
                                You can select up to 3 categories maximum
                            </span>
                        </div>
                        <MultiSelectFilter v-model="selected" :options="categories" />
                    </div>

                    <div v-if="selected.length > 0" class="results-section">
                        <div class="results-header">
                            <h3>Participants</h3>
                            <div class="results-count">
                                {{ filtered.length }} participant{{ filtered.length !== 1 ? 's' : '' }} found
                                <span class="filter-badge">
                                    Filtering by {{ selected.length }} categor{{ selected.length !== 1 ? 'ies' : 'y' }}
                                </span>
                            </div>
                        </div>
                        <ParticipantsTable :data="filtered" />
                    </div>

                    <div v-else class="empty-state">
                        <div class="empty-icon">
                            <svg width="80" height="80" viewBox="0 0 24 24" fill="none"
                                xmlns="http://www.w3.org/2000/svg">
                                <path d="M4 7L12 3L20 7L12 11L4 7Z" stroke="currentColor" stroke-width="1.5"
                                    stroke-linejoin="round" />
                                <path d="M4 7V17L12 21L20 17V7" stroke="currentColor" stroke-width="1.5"
                                    stroke-linejoin="round" />
                                <path d="M12 11V21" stroke="currentColor" stroke-width="1.5" stroke-linejoin="round" />
                            </svg>
                        </div>
                        <h3>No categories selected</h3>
                        <p>Select at least 1 category above to view participants</p>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<style scoped>
.page {
    min-height: 100vh;
    background: #f8fafc;
}

/* Hero Banner - Consistent padding with container */
.hero-banner {
    background: linear-gradient(135deg, #0f172a 0%, #1e293b 50%, #0f172a 100%);
    color: white;
    padding: 32px 0;
    margin-bottom: 32px;
}

.hero-content {
    max-width: 1400px;
    margin: 0 auto;
    padding: 0 24px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 24px;
}

.hero-text {
    flex: 1;
}

.hero-text h1 {
    font-size: 32px;
    font-weight: 700;
    margin-bottom: 6px;
    letter-spacing: -0.02em;
    background: linear-gradient(135deg, #fff 0%, #94a3b8 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
}

.hero-subtitle {
    font-size: 18px;
    font-weight: 600;
    color: #60a5fa;
    margin-bottom: 6px;
}

.hero-description {
    font-size: 14px;
    color: #cbd5e1;
    line-height: 1.5;
    max-width: 500px;
}

.hero-stats {
    display: flex;
    gap: 32px;
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(10px);
    padding: 16px 32px;
    border-radius: 16px;
    border: 1px solid rgba(255, 255, 255, 0.2);
}

.stat {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 4px;
}

.stat-number {
    font-size: 28px;
    font-weight: 700;
    color: #60a5fa;
}

.stat-label {
    font-size: 12px;
    color: #cbd5e1;
}

.container {
    max-width: 1400px;
    margin: 0 auto;
    padding: 0 24px 48px 24px;
}

/* Main Layout - 2 Columns */
.main-layout {
    display: grid;
    grid-template-columns: 1fr 400px;
    gap: 32px;
    align-items: start;
}

.participants-section {
    min-width: 0;
}

/* Poster Section */
.poster-section {
    position: sticky;
    top: 24px;
}

.poster-card {
    background: #ffffff;
    border-radius: 20px;
    overflow: hidden;
    box-shadow: 0 20px 35px -10px rgba(0, 0, 0, 0.15);
    border: 1px solid #eef2f6;
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.poster-card:hover {
    transform: translateY(-5px);
    box-shadow: 0 25px 40px -12px rgba(0, 0, 0, 0.2);
}

.poster-image {
    width: 100%;
    height: auto;
    display: block;
}

/* Existing styles */
.header {
    margin-bottom: 24px;
}

.header h2 {
    font-size: 28px;
    font-weight: 700;
    color: #0f172a;
    margin-bottom: 8px;
}

.subtitle {
    font-size: 15px;
    color: #64748b;
    line-height: 1.5;
}

.filter-section {
    margin-bottom: 32px;
    max-width: 100%;
}

.filter-section :deep(.wrap) {
    max-width: 100%;
    width: 100%;
}

.filter-info {
    margin-bottom: 8px;
    width: 100%;
}

.info-text {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    font-size: 13px;
    color: #3b82f6;
    background: #eff6ff;
    padding: 8px 14px;
    border-radius: 8px;
    font-weight: 500;
    width:100%
}

.results-section {
    margin-top: 0;
}

.results-header {
    display: flex;
    justify-content: space-between;
    align-items: baseline;
    flex-wrap: wrap;
    gap: 12px;
    margin-bottom: 20px;
}

.results-header h3 {
    font-size: 20px;
    font-weight: 600;
    color: #0f172a;
}

.results-count {
    display: flex;
    align-items: center;
    gap: 12px;
    font-size: 13px;
    color: #64748b;
    background: #f1f5f9;
    padding: 4px 12px;
    border-radius: 20px;
}

.filter-badge {
    background: #e0e7ff;
    color: #4338ca;
    padding: 2px 8px;
    border-radius: 12px;
    font-size: 11px;
    font-weight: 500;
}

.empty-state {
    margin-top: 60px;
    text-align: center;
    padding: 48px 24px;
    background: #ffffff;
    border-radius: 24px;
    border: 1px solid #eef2f6;
}

.empty-icon {
    font-size: 48px;
    margin-bottom: 16px;
    opacity: 0.6;
}

.empty-state h3 {
    font-size: 18px;
    font-weight: 600;
    color: #1e293b;
    margin-bottom: 8px;
}

.empty-state p {
    font-size: 14px;
    color: #64748b;
}

/* Desktop: Poster on right side */
@media (min-width: 1025px) {
    .main-layout {
        grid-template-columns: 1fr 400px;
    }

    .poster-section {
        order: 2;
    }

    .participants-section {
        order: 1;
    }
}

/* Mobile and Tablet: Poster at top */
@media (max-width: 1024px) {
    .main-layout {
        grid-template-columns: 1fr;
        gap: 24px;
    }

    .poster-section {
        position: static;
        order: 1;
        margin-bottom: 0;
    }

    .participants-section {
        order: 2;
    }

    .poster-card {
        max-width: 100%;
        border-radius: 16px;
    }

    .poster-image {
        width: 100%;
        max-height: 500px;
        object-fit: cover;
    }
}

/* Mobile specific */
@media (max-width: 768px) {
    .hero-banner {
        padding: 20px 0;
        margin-bottom: 20px;
    }

    .hero-content {
        padding: 0 16px;
        flex-direction: row;
        justify-content: space-between;
        gap: 16px;
    }

    .hero-text h1 {
        font-size: 20px;
        margin-bottom: 4px;
    }

    .hero-subtitle {
        font-size: 14px;
        margin-bottom: 4px;
    }

    .hero-description {
        font-size: 11px;
        display: none;
    }

    .hero-stats {
        gap: 16px;
        padding: 10px 16px;
    }

    .stat-number {
        font-size: 18px;
    }

    .stat-label {
        font-size: 9px;
    }

    .container {
        padding: 0 16px 32px 16px;
    }

    .header {
        margin-bottom: 16px;
    }

    .header h2 {
        font-size: 20px;
        margin-bottom: 4px;
    }

    .subtitle {
        font-size: 12px;
    }

    .info-text {
        font-size: 10px;
        padding: 6px 10px;
        width: 100%;
        /* justify-content: center; */
    }

    .results-header {
        margin-bottom: 12px;
    }

    .results-header h3 {
        font-size: 16px;
    }

    .results-count {
        font-size: 11px;
    }

    .empty-state {
        margin-top: 30px;
        padding: 24px 16px;
    }

    .empty-state h3 {
        font-size: 14px;
    }

    .empty-state p {
        font-size: 12px;
    }

    .poster-card {
        border-radius: 12px;
    }

    .poster-image {
        max-height: none;
        width: 100%;
        height: auto;
        object-fit: contain;
    }
}

@media (max-width: 480px) {
    .hero-description {
        display: none;
    }

    .hero-stats {
        gap: 12px;
        padding: 8px 12px;
    }

    .stat-number {
        font-size: 16px;
    }

    .stat-label {
        font-size: 8px;
    }

    .hero-text h1 {
        font-size: 18px;
    }

    .hero-subtitle {
        font-size: 12px;
    }
}
</style>