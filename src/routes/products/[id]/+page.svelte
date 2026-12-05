<script lang="ts">
    import type { PageData } from './$types';
    import ItemDetail from '$lib/components/Productdetail.svelte';
    import { hsChapters, hsSubcategories, hsDetails } from '$lib/data/hsData';
    
    let { data } = $props();
    // const { product, isOwner, owner, currentUserId } = data;
    
    // HS Code description function
    function getHSDescription(code: string): string {
        if (!code) return 'Not Classified';
        const cleanCode = code.replace(/\D/g, '');
        const chapter = cleanCode.substring(0, 2);
        const subcategory = cleanCode.substring(0, 4);
        
        if (hsDetails[subcategory]?.[code]) return hsDetails[subcategory][code];
        if (hsSubcategories[chapter]?.[subcategory]) return hsSubcategories[chapter][subcategory];
        if (hsChapters[chapter]) return hsChapters[chapter];
        return 'Unknown Category';
    }
</script>

<ItemDetail 
    item={data.product}
    isOwner={data.isOwner}
    owner={data.owner}
    currentUserId={data.currentUserId}
    itemType="product"
    backLink="/products"
    deleteAction="?/deleteProduct"
    editLink={`/products/${data.product.id}/edit`}
    getDescription={getHSDescription}
/>
