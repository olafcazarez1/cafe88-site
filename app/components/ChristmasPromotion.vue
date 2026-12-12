<script setup lang="ts">
const visible = ref(false)
const minimized = ref(false)

onMounted(() => {
    const now = Date.now()

    const startsAt = new Date(
        '2026-12-01T00:00:00-06:00'
    ).getTime()

    const expiresAt = new Date(
        '2027-01-01T00:00:00-06:00'
    ).getTime()

    if (now < startsAt || now >= expiresAt) {
        return
    }

    visible.value = true
    minimized.value = window.innerWidth < 768
})

function togglePromotion() {
    minimized.value = !minimized.value
}
</script>

<template>
    <ClientOnly>
        <Transition name="christmas-promotion">
            <aside v-if="visible" class="christmas-promotion" :class="{ 'is-minimized': minimized }"
                aria-label="Promoción navideña">
                <!-- Minimized -->
                <button v-if="minimized" class="promotion-trigger" type="button" @click="togglePromotion">
                    <i class="bi bi-gift"></i>
                    <span>Regalo navideño</span>
                    <i class="bi bi-chevron-up"></i>
                </button>

                <!-- Expanded -->
                <template v-else>
                    <div class="promotion-header">
                        <span>
                            <i class="bi bi-stars"></i>
                            Especial navideño
                        </span>

                        <div class="promotion-controls">
                            <button type="button" aria-label="Minimizar promoción" @click="togglePromotion">
                                <i class="bi bi-chevron-down"></i>
                            </button>
                        </div>
                    </div>

                    <div class="promotion-video">
                        <video src="/videos/christmas-promotion.mp4" autoplay muted loop playsinline preload="metadata"
                            aria-hidden="true"></video>
                    </div>

                    <div class="promotion-content">
                        <div class="promotion-eyebrow">
                            Un regalo para ti
                        </div>

                        <h3>¡Una taza sorpresa!</h3>

                        <p>
                            En la compra de
                            <strong>2 kg de café o más</strong>,
                            te regalamos una taza sorpresa.
                        </p>

                        <NuxtLink to="/products" class="promotion-button" @click="togglePromotion">
                            Aprovecha la promoción
                            <i class="bi bi-arrow-right"></i>
                        </NuxtLink>

                        <small class="promotion-validity">
                            Válida del 1 al 31 de diciembre.
                        </small>
                    </div>
                </template>
            </aside>
        </Transition>
    </ClientOnly>
</template>

<style scoped>
.christmas-promotion {
    position: fixed;
    bottom: 24px;
    left: 24px;
    z-index: 1035;

    width: 230px;
    max-width: calc(100vw - 32px);

    background: #fffaf0;
    border: 1px solid #d6b575;
    border-radius: 16px;
    overflow: hidden;

    box-shadow: 0 8px 32px rgba(49, 15, 8, 0.25);
}

/* Header */

.promotion-header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 0.5rem;

    padding: 0.65rem 0.75rem;

    background: linear-gradient(110deg,
            #204936,
            #570d15);

    color: #fff5df;
}

.promotion-header>span {
    display: flex;
    align-items: center;
    gap: 0.35rem;

    font-size: 0.7rem;
    font-weight: 600;
}

.promotion-header>span i {
    color: #e9c57f;
}

.promotion-controls {
    display: flex;
    align-items: center;
    gap: 0.5rem;
}

.promotion-controls button {
    display: flex;
    align-items: center;
    justify-content: center;

    padding: 0.25rem;
    border: 0;
    background: transparent;
    color: #fff5df;
    font-size: 0.8rem;
    cursor: pointer;
}

/* Video */

.promotion-video {
    background: #410e13;
    overflow: hidden;
}

.promotion-video video {
    display: block;
    width: 100%;
    height: 240px;
    object-fit: contain;
}

/* Content */

.promotion-content {
    padding: 1rem;
    text-align: center;
}

.promotion-eyebrow {
    margin-bottom: 0.35rem;

    color: #986d30;
    font-size: 0.65rem;
    font-weight: 700;
    letter-spacing: 1px;
    text-transform: uppercase;
}

.promotion-content h3 {
    margin-bottom: 0.5rem;
    color: #650d13;
    font-size: 1.05rem;
    font-weight: 700;
}

.promotion-content p {
    margin-bottom: 0.75rem;
    color: #543b30;
    font-size: 0.75rem;
    line-height: 1.5;
}

.promotion-button {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.35rem;

    padding: 0.65rem 0.5rem;
    border-radius: 6px;

    background: linear-gradient(110deg,
            #800000,
            #491b0c);

    color: #fff;
    font-size: 0.7rem;
    font-weight: 600;
    text-decoration: none;
}

.promotion-button:hover {
    color: #fff;
    filter: brightness(1.1);
}

.promotion-validity {
    display: block;
    margin-top: 0.65rem;

    color: #89796b;
    font-size: 0.6rem;
}

/* Minimized */

.christmas-promotion.is-minimized {
    width: auto;
    border-radius: 50px;
}

.promotion-trigger {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.65rem;

    padding: 0.8rem 1rem;
    border: 0;

    background: linear-gradient(110deg,
            #204936,
            #650d13);

    color: #fff5df;
    font-size: 0.75rem;
    font-weight: 600;
    cursor: pointer;
}

.promotion-trigger .bi-gift {
    color: #e9c57f;
    font-size: 1.2rem;
}

/* Animation */

.christmas-promotion-enter-active,
.christmas-promotion-leave-active {
    transition: opacity 0.35s ease,
        transform 0.35s ease;
}

.christmas-promotion-enter-from,
.christmas-promotion-leave-to {
    opacity: 0;
    transform: translateY(20px);
}

/* Mobile */

@media (max-width: 767.98px) {
    .christmas-promotion {
        bottom: 16px;
        left: 12px;
        width: 200px;
        max-height: calc(100dvh - 100px);
        overflow-y: auto;
    }

    .promotion-video video {
        height: 200px;
    }

    .promotion-content {
        padding: 0.75rem;
    }

    .promotion-trigger {
        padding: 0.65rem 0.85rem;
        font-size: 0.7rem;
    }
}

@media (prefers-reduced-motion: reduce) {

    .christmas-promotion-enter-active,
    .christmas-promotion-leave-active {
        transition: none;
    }
}
</style>