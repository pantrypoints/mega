<script lang="ts">
  import type { PageData } from './$types';
  import ItemDetail from '$lib/components/Servicedetail.svelte';
  
  let { data } = $props();
  const { service, isOwner, owner, currentUserId } = data;
</script>

<ItemDetail 
  item={service}
  isOwner={isOwner}
  owner={owner}
  currentUserId={currentUserId}
  itemType="service"
  backLink="/services"
  deleteAction="?/deleteService"
  editLink={`/services/${service.id}/edit`}
/>
