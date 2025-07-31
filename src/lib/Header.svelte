<script lang="ts">
  import cardIcon from "/src/assets/icon-cart.svg";
  import closeIcon from "/src/assets/icon-close.svg";
  import menuIcon from "/src/assets/icon-menu.svg";
  import avatarImage from "/src/assets/image-avatar.png";
  import logo from "/src/assets/logo.svg";

  let isMenuToggled = $state(false);
</script>

<header class="flex justify-between p-5 group">
  <div class="flex">
    <button aria-label="Open navigation" onclick={() => (isMenuToggled = true)}>
      <img src={menuIcon} alt="" />
    </button>
    <img class="w-32 ml-4 -translate-y-0.5" src={logo} alt="Sneakers" />
    <nav
      class={[!isMenuToggled && "hidden", "absolute top-0 left-0 size-full"]}
    >
      <div class={["nav-content absolute w-4/6 h-full p-6 bg-white z-20"]}>
        <button
          aria-label="Close navigation"
          onclick={() => (isMenuToggled = false)}
        >
          <img src={closeIcon} alt="" />
        </button>
        <ul class="grid gap-6 mt-9">
          {#each ["Collections", "Men", "Women", "About", "Contact"] as menuItem}
            <li><a href="/#" class="font-bold text-xl">{menuItem}</a></li>
          {/each}
        </ul>
      </div>
      <div
        class="nav-background absolute size-full bg-black opacity-70 z-10"
      ></div>
    </nav>
  </div>
  <div class="flex">
    <button class="mr-5" aria-label="Open Cart">
      <img src={cardIcon} alt="" />
    </button>
    <img class="size-6" src={avatarImage} alt="" />
  </div>
</header>
