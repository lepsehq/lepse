<script setup lang="ts">
import { X } from '@lucide/vue'
import { useLocalStorage } from '@vueuse/core'
import { DialogClose } from 'reka-ui'

const route = useRoute()

const ROUTES = ['calendar', 'scribbles'] as const
const current = computed(() => ROUTES.find((r) => route.path.startsWith('/' + r)))
const open = computed({
  get: () => !!current.value,
  set: (value) => {
    if (!value) {
      navigateTo('/')
    }
    return !value
  },
})
</script>

<template>
  <Dialog v-model:open="open">
    <DialogContent
      class="flex h-full max-h-[calc(100%-3rem)] overflow-hidden bg-transparent p-2 max-sm:mt-2 sm:h-160 md:max-w-2xl lg:max-w-4xl"
      :show-close-button="false"
    >
      <DialogClose data-slot="dialog-close" as-child>
        <Button variant="outline" class="absolute top-3 right-3" size="icon-sm">
          <X />
          <span class="sr-only">Close</span>
        </Button>
      </DialogClose>

      <Tabs :default-value="current" class="flex-1">
        <TabsList class="z-10 self-center">
          <TabsTrigger v-for="route in ROUTES" :value="route" as-child>
            <NuxtLink :to="'/' + route">{{ route }}</NuxtLink>
          </TabsTrigger>
        </TabsList>
        <TabsContent
          v-for="route in ROUTES"
          :value="route"
          class="bg-background/80 ring-foreground/5 grid place-content-center rounded-3xl p-4 shadow-[0_0_0_64px_color-mix(in_oklab,var(--color-sidebar)_80%,transparent)] ring"
        >
          <NuxtPage />
        </TabsContent>
      </Tabs>
    </DialogContent>
  </Dialog>
</template>
