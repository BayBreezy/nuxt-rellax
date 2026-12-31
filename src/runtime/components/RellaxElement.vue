<script setup lang="ts">
  import { watch, useTemplateRef } from "vue";

  import { useRellax } from "../useRellax";

  const props = withDefaults(
    defineProps<{
      /** HTML tag to render. Defaults to 'div'. */
      tag?: string;
      speed?: number;
      center?: boolean;
      wrapper?: string;
      relativeToWrapper?: boolean;
      round?: boolean;
      vertical?: boolean;
      horizontal?: boolean;
      zindex?: number;
      /** Lazy-init: activate only when element enters the viewport. */
      observeIntersection?: boolean;
      intersectionThreshold?: number;
      intersectionRootMargin?: string;
    }>(),
    // Vue casts an absent boolean prop to `false`, which would turn off Rellax's `vertical`.
    {
      tag: "div",
      center: undefined,
      relativeToWrapper: undefined,
      round: undefined,
      vertical: undefined,
      horizontal: undefined,
      observeIntersection: undefined,
    },
  );

  const elRef = useTemplateRef<HTMLElement>("el");

  // Unset props are left out so they don't override the module or Rellax defaults.
  const resolveProps = () => {
    const { tag: _tag, ...rellaxProps } = props;
    return Object.fromEntries(
      Object.entries(rellaxProps).filter(([, value]) => value !== undefined),
    );
  };

  const { instance, refresh, destroy, reinitialize } = useRellax(elRef, resolveProps);

  // Reinitialize when any Rellax option prop changes
  watch(
    () => [
      props.speed,
      props.center,
      props.wrapper,
      props.relativeToWrapper,
      props.round,
      props.vertical,
      props.horizontal,
      props.zindex,
    ],
    reinitialize,
  );

  defineExpose({ instance, refresh, destroy, reinitialize });
</script>

<template>
  <component :is="tag" ref="el" v-bind="$attrs">
    <slot />
  </component>
</template>
