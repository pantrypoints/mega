<script lang="ts">
  import CreateItem from '$lib/components/Servicecreate.svelte';
  import type { ActionData } from './$types';
  
  let form: ActionData;
</script>

<CreateItem 
  form={form}
  itemType="requests"
  redirectUrl="/requests"
/>


