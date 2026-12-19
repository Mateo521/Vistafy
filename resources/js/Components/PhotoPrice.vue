<script setup>
import { computed } from 'vue';

const props = defineProps({
    price: {
        type: [Number, String],
        required: true,
    },
    eventId: {
        type: [Number, String],
        default: null,
    },
    variant: {
        type: String,
        default: 'inline',
    },
});


const PROMO_EVENTS = {
    18: 5000,
    19: 5000,
};

const numericPrice = computed(() => Number(props.price));

const originalPrice = computed(() => {
    const id = Number(props.eventId);
    return id && Object.prototype.hasOwnProperty.call(PROMO_EVENTS, id)
        ? PROMO_EVENTS[id]
        : null;
});

const hasDiscount = computed(() => {
    return (
        originalPrice.value !== null &&
        numericPrice.value > 0 &&
        numericPrice.value < originalPrice.value
    );
});
</script>

<template>
    <span
        v-if="variant === 'badge'"
        class="bg-[#E30613] text-white font-bold text-[10px] px-2 py-1 rounded-md shadow-sm inline-flex items-center gap-1.5"
    >
        <span v-if="hasDiscount" class="line-through opacity-75 font-normal">
            ${{ originalPrice }}
        </span>
        <span>${{ price }}</span>
    </span>

    <span v-else-if="variant === 'large'" class="flex flex-col items-center gap-2 mr-2">
        <span v-if="hasDiscount" class="text-gray-400 line-through text-2xl font-flux leading-none">
            ${{ originalPrice }}
        </span>
        <span class="text-[#E30613] font-flux text-4xl leading-none">
            ${{ price }}
        </span>
    </span>

    <span v-else class="inline-flex items-baseline gap-1.5">
        <span v-if="hasDiscount" class="line-through opacity-60 text-[0.85em]">
            ${{ originalPrice }}
        </span>
        <span>${{ price }}</span>
    </span>
</template>