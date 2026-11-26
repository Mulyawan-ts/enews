<script lang="ts">
  import { enhance } from '$app/forms';
  import type { ActionData } from './$types';

  let { form }: { form: ActionData } = $props();
  let isLoading = $state(false);
  let showPassword = $state(false);
  import { Eye, EyeOff } from '@lucide/svelte';
</script>

<!-- this is html element -->
<div class="flex min-h-screen items-center justify-center p-4">
  <form
    method="POST"
    use:enhance={() => {
      isLoading = true;
      return async ({ update }) => {
        await update();
        isLoading = false;
      };
    }}
  >
    <fieldset class="fieldset w-xs rounded-box border border-base-300 bg-base-200 p-4">
      <legend class="fieldset-legend">Login</legend>

      <label class="label" for="email">Email</label>
      <input
        id="email"
        name="email"
        type="email"
        class="input w-full"
        placeholder="Email"
        autocomplete="email"
        required
      />

      <!-- input password with toggle -->
      <label class="label" for="password">Password</label>
      <div class="relative w-full">
        <input
          id="password"
          name="password"
          type={showPassword ? 'text' : 'password'}
          class="input w-full pr-10"
          placeholder="Password"
          autocomplete="current-password"
          required
        />
        <button
          type="button"
          onclick={() => (showPassword = !showPassword)}
          class="btn absolute top-1/2 right-2 z-10 btn-circle -translate-y-1/2 btn-ghost text-base-content/60 btn-xs"
          aria-label={showPassword ? 'Sembunyikan password' : 'Lihat password'}
        >
          {#if showPassword}
            <EyeOff class="size-4" />
          {:else}
            <Eye class="size-4" />
          {/if}
        </button>
      </div>

      <button type="submit" class="btn mt-4 w-full btn-neutral" disabled={isLoading}>
        {#if isLoading}
          <span class="loading loading-xs loading-spinner"></span>
          Memproses...
        {:else}
          Login
        {/if}
      </button>
    </fieldset>
  </form>
</div>

<style>
</style>
