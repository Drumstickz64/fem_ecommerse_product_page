<script lang="ts">
  // TODO: find a better way of doing this
  import nextIcon from "/src/assets/icon-next.svg";
  import previousIcon from "/src/assets/icon-previous.svg";
  import productImage1 from "/src/assets/image-product-1.jpg";
  import productImage2 from "/src/assets/image-product-2.jpg";
  import productImage3 from "/src/assets/image-product-3.jpg";
  import productImage4 from "/src/assets/image-product-4.jpg";

  const productImages = [
    productImage1,
    productImage2,
    productImage3,
    productImage4,
  ];

  let currImageIndex = $state(0);
  let imagesContainer: HTMLDivElement;

  $effect(() => {
    imagesContainer.children[currImageIndex].scrollIntoView({
      behavior: "smooth",
      block: "start",
    });
  });
</script>

<div class="lightbox relative aspect-square">
  <div
    bind:this={imagesContainer}
    class="overflow-x-scroll flex snap-x snap-mandatory"
  >
    {#each productImages as productImage, i}
      <img
        src={productImage}
        alt="Promotional photo {i}"
        class="snap-center shrink-0"
      />
    {/each}
  </div>

  <button
    onclick={() =>
      (currImageIndex = (currImageIndex - 1) % productImages.length)}
    class="absolute top-1/2 left-10 size-12 p-4 flex justify-center -translate-1/2 bg-white rounded-full"
    aria-label="Go to previous image"
  >
    <img src={previousIcon} alt="" />
  </button>
  <button
    onclick={() =>
      (currImageIndex = (currImageIndex + 1) % productImages.length)}
    class="absolute top-1/2 -right-2 size-12 p-4 flex justify-center -translate-1/2 bg-white rounded-full"
    aria-label="Go to next image"
  >
    <img src={nextIcon} alt="" />
  </button>
</div>
