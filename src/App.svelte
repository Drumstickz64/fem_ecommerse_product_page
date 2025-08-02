<script lang="ts">
  import Header from "./lib/Header.svelte";
  import LightBox from "./lib/LightBox.svelte";
  import minusIcon from "/src/assets/icon-minus.svg";
  import plusIcon from "/src/assets/icon-plus.svg";

  let quantity = $state(0);

  $effect(() => {
    quantity = Math.max(0, quantity);
  });
</script>

<Header />
<LightBox />

<div class="p-5">
  <h2
    class="text-xs text-neutral-blue-700 font-bold tracking-[0.2em] uppercase"
  >
    Sneaker Company
  </h2>
  <h1 class="text-3xl text-neutral-blue-900 font-bold mt-2.5">
    Fall Limited Edition Sneakers
  </h1>
  <p class="text-neutral-blue-700 mt-4">
    These low-profile sneakers are your perfect casual wear companion. Featuring
    a durable rubber outer sole, they'll withstand everything the weather can
    offer.
  </p>
  <div class="flex mt-4 items-baseline">
    <p class="text-3xl text-neutral-blue-900 font-bold">$125.00</p>
    <p
      aria-label="Discount amount"
      class="bg-black text-white font-bold ml-4 px-3 py-1 rounded-md"
    >
      50%
    </p>
    <p
      aria-label="Previous Price"
      class="line-through font-bold text-neutral-blue-700 text-lg self-center ml-auto"
    >
      $250.00
    </p>
  </div>
  <div class="relative mt-6">
    <button
      aria-label="Decrease quantity"
      class="absolute left-1/12 top-1/2 -translate-1/2"
      onclick={() => quantity--}
    >
      <img src={minusIcon} alt="" />
    </button>
    <input
      aria-label="Quantity"
      type="number"
      name="quantity-input"
      id="quantity-input"
      class="block w-full py-4 bg-neutral-blue-300 font-bold rounded-xl text-center"
      bind:value={quantity}
    />
    <button
      aria-label="Increase quantity"
      class="absolute left-11/12 top-1/2 -translate-1/2"
      onclick={() => quantity++}
    >
      <img src={plusIcon} alt="" />
    </button>
  </div>
  <button
    class="w-full mt-4 py-4 bg-primary text-neutral-blue-900 font-bold rounded-xl shadow-xl/25 shadow-primary"
  >
    Add to cart</button
  >
</div>
