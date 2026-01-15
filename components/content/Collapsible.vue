<template>
  <UiCollapsible
    v-if="variant === 'card'"
    v-model:open="isOpen"
    class="space-y-2"
  >
    <div class="flex items-center justify-between space-x-4">
      <UiCollapsibleTrigger as-child>
        <UiButton
          variant="ghost"
          class="flex justify-between w-full"
        >
          <h4 class="collapsible__title text-sm font-semibold">
            <ContentSlot
              :use="$slots.title"
              unwrap="p"
            />
            {{ title }}
          </h4>
          <NuxtIcon name="lucide:chevrons-up-down" />
          <span class="sr-only">Toggle</span>
        </UiButton>
      </UiCollapsibleTrigger>
    </div>

    <UiCollapsibleContent class="collapsible__content space-y-2">
      <div class="rounded-md border px-4 py-3 font-mono text-sm">
        <ContentSlot
          :use="$slots.content"
          unwrap="p"
        />
        <ContentSlot unwrap="p" />
      </div>
    </UiCollapsibleContent>
  </UiCollapsible>

  <UiCollapsible
    v-else-if="variant === 'simple'"
    v-model:open="isOpen"
  >
    <UiCollapsibleTrigger class="w-full text-left">
      <div class="collapsible__title flex w-full gap-1">
        <NuxtIcon
          name="lucide:chevron-down"
          class="self-center transition-all"
          :class="[!isOpen && '-rotate-90']"
        />
        <span>
          <ContentSlot
            :use="$slots.title"
            unwrap="p"
          />
          {{ title }}
        </span>
      </div>
    </UiCollapsibleTrigger>
    <UiCollapsibleContent class="collapsible__content">
      <div class="ml-2 border-l py-2 pl-4">
        <ContentSlot
          :use="$slots.content"
          unwrap="p"
        />
        <ContentSlot unwrap="p" />
      </div>
    </UiCollapsibleContent>
  </UiCollapsible>
</template>

<script setup lang="ts">
const { variant = 'simple', defaultOpen = false } = defineProps<{
  variant?: 'simple' | 'card'
  title?: string
  defaultOpen?: boolean
}>()

defineSlots()

const isOpen = ref(defaultOpen)
</script>
