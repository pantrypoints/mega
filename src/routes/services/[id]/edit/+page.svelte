<script lang="ts">
  import type { PageData } from './$types';
  import EditItem from '$lib/components/Serviceedit.svelte';
  
  let { data } = $props();
</script>

<EditItem 
  item={data.service}
  itemType="service"
  backLink={`/services/${data.service.id}`}
/>
