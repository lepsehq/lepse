<script setup lang="ts">
import { ChevronRight, Flame, HeartCrack, X } from '@lucide/vue'

const open = ref(false)

const router = useRouter()

router.afterEach(() => {
  open.value = false
})
</script>

<template>
  <div class="group/overview relative -m-2 flex">
    <Popover v-model:open="open">
      <!-- TODO: widen when hover -->
      <Motion
        v-if="!open"
        as="div"
        layout-id="overview-popover"
        :transition="popoverTransition.before()"
        :style="{ borderRadius: '18px', opacity: 40 }"
        class="bg-popover/40 absolute inset-0 backdrop-blur-sm"
      />

      <PopoverTrigger class="p-2">
        <Motion as="div" layout-id="overview-logo" :transition="popoverTransition.after()">
          <Logo />
        </Motion>
      </PopoverTrigger>

      <PopoverAnchor class="absolute top-0 left-0 ms-0.5 mt-0.5 size-0" />

      <PopoverContent
        align="start"
        :side-offset="0"
        force-mount
        unstyled
        aria-label="overview"
        class="w-md"
      >
        <Motion
          v-if="open"
          as="div"
          layout-id="overview-popover"
          :style="{ borderRadius: '16px', opacity: 100 }"
          :transition="popoverTransition.after()"
          class="bg-popover/60 border-border/40 relative flex size-full flex-col gap-3 border p-3 shadow-2xl backdrop-blur-3xl"
        >
          <div class="mb-2 flex">
            <Motion
              as="button"
              class="-m-1 p-1"
              @click="open = false"
              layout-id="overview-logo"
              :transition="popoverTransition.before()"
            >
              <Logo />
            </Motion>
          </div>

          <!-- Calendar week -->
          <div class="-mb-1 flex items-center justify-between">
            <p>Calendar</p>
            <!-- TODO: anchor -->
            <Button variant="link" size="xs" as-child>
              <NuxtLink to="/calendar">
                View all
                <ChevronRight />
              </NuxtLink>
            </Button>
          </div>
          <div class="bg-card/40 ring-foreground/10 grid grid-cols-7 rounded-lg ring">
            <div
              v-for="i in 7"
              class="flex aspect-square flex-col justify-between p-2 not-last:border-r"
            >
              <div class="flex justify-between">
                <p class="font-mono text-lg leading-none font-medium">{{ i + 14 }}</p>
                <component
                  :is="[HeartCrack, Flame][Math.round(Math.random())]"
                  class="text-muted-foreground size-3"
                />
              </div>
              <p class="text-muted-foreground text-xs leading-none">
                {{ Math.ceil(i * Math.random()) }}
              </p>
            </div>
          </div>

          <!-- TODO: anchor -->
          <div class="grid grid-cols-2 gap-3">
            <Button variant="outline" size="lg">
              Scribbles
              <ChevronRight />
            </Button>
            <Button variant="outline" size="lg">
              Habbits
              <ChevronRight />
            </Button>
          </div>
        </Motion>
      </PopoverContent>
    </Popover>
  </div>
</template>
