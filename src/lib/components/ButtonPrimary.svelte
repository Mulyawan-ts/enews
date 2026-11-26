<script lang="ts">
  interface Props {
    name: string;
    onclick?: () => void;
  }
  // use props
  let { name, onclick = () => {} }: Props = $props();
</script>

<!-- this is html element -->
<button class="btn" {onclick}>{name}</button>

<style>
  /* styling use reference and apply*/
  @reference "../../app.css"

    .btn {
    @apply btn-neutral btn-xs sm:btn-sm md:btn-md lg:btn-lg xl:btn-xl;
  }
</style>
