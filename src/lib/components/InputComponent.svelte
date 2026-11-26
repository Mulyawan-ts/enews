<script lang="ts">
  import type { Component } from 'svelte';

  interface Props {
    type?: string;
    placeholder?: string;
    icon?: Component;
  }

  // use props for custom type here input component
  let { type = 'text', placeholder = '', icon: Icon }: Props = $props();
</script>

<!-- this is element html -->
<label class="input">
  {#if Icon}
    <Icon></Icon>
  {/if}
  <input {type} {placeholder} />
</label>

<style>
</style>
