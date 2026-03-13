<script lang="ts">
  import "../app.css";
  import { base } from '$app/paths';
  import { fly, fade } from 'svelte/transition';
  
  const currentYear = new Date().getFullYear();
  let isDropdownOpen = false;
  
  function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
  function closeDropdown() { isDropdownOpen = false; }
  
  function clickOutside(node: HTMLElement) {
    const handleClick = (event: MouseEvent) => {
      if (node && !node.contains(event.target as Node)) {
        node.dispatchEvent(new CustomEvent('click_outside'));
      }
    };
    document.addEventListener('click', handleClick, true);
    return {
      destroy() { document.removeEventListener('click', handleClick, true); }
    };
  }
</script>

<header class="custom-navbar sticky-top shadow-sm bg-white">
  <nav class="container d-flex justify-content-between align-items-center py-3">
    
    <div class="d-flex align-items-center gap-3">
      <a href="{base}/" class="d-flex align-items-center text-decoration-none brand-group">
        <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="logo-img me-2" />
        <span class="fw-bold fs-4 brand-name">AxelBase</span>
      </a>

      <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
        <button 
          class="bmac-button d-flex align-items-center gap-2 border-0 px-3 py-2 rounded-pill shadow-sm"
          on:click={toggleDropdown}
        >
          <span class="d-none d-md-inline fw-semibold">Buy me a Coffee</span>
        </button>

        {#if isDropdownOpen}
          <div class="bmac-dropdown mt-2" transition:fly={{ y: -10, duration: 300 }}>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$3</span> <span>Espresso</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$5</span> <span>Latte</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
              <span class="amount">$10</span> <span>Double Shot</span>
            </a>
            <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown} class="custom-amount">
              Custom Amount
            </a>

            <a
              href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9?label=AxelBase&message=Buy%20me%20a%20coffee"
              on:click={closeDropdown}
              class="custom-amount"
            >
              via Bitcoin?
            </a>


          </div>
        {/if}
      </div>
    </div>

    <ul class="d-none d-lg-flex align-items-center gap-4 m-0 list-unstyled">
      <li><a class="nav-link-custom" href="{base}/">Home</a></li>
      <li><a class="nav-link-custom" href="{base}/#about">About</a></li>
      <li><a class="nav-link-custom" href="{base}/#how-to-use">How to Use</a></li>
      <li><a class="nav-link-custom" href="{base}/#faq">FAQ</a></li>
      <li><a class="nav-link-custom" href="{base}/blog">Blog</a></li>
    </ul>
  </nav>
</header>

<main class="container py-4">
  <slot />
</main>

<footer class="releative border-top py-3 shadow-lg">
  <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center text-muted small">
    <p class="m-0 fw-medium">© {currentYear} AxelBase Accurate Byte Size Converter</p>
    <div class="d-flex gap-4 mt-2 mt-md-0">
      <a href="{base}/privacy" class="footer-link text-decoration-none">Privacy Policy</a>
      <a href="{base}/terms" class="footer-link text-decoration-none">Terms & Conditions</a>
    </div>
  </div>
</footer>

<style>
  .logo-img { height: 35px; transition: transform 0.3s ease; }
  .brand-group:hover .logo-img { transform: rotate(15deg) scale(1.1); }
  .brand-name { color: #2d3436; }

  .nav-link-custom {
    color: #636e72;
    font-weight: 500;
    text-decoration: none;
    transition: var(--transition-smooth);
    padding: 5px 10px;
    border-radius: 10px;
  }
  .nav-link-custom:hover {
    color: var(--text-dark);
    background: var(--brand-green-light);
  }

  .bmac-button {
    background: var(--brand-green);
    color: var(--text-dark);
    transition: var(--transition-smooth);
  }
  .bmac-button:hover {
    background: var(--brand-green-dark);
    transform: scale(1.05);
  }

  .bmac-dropdown {
    position: absolute;
    width: 220px;
    background: white;
    border-radius: 20px;
    box-shadow: 0 10px 25px rgba(0,0,0,0.1);
    overflow: hidden;
    z-index: 1000;
    border: 1px solid var(--brand-green-light);
  }
  .bmac-dropdown a {
    display: flex;
    justify-content: space-between;
    padding: 12px 20px;
    color: var(--text-dark);
    text-decoration: none;
    transition: background 0.2s;
  }
  .bmac-dropdown a:hover { background: var(--brand-green-light); }
  .amount { font-weight: bold; color: #4b7a43; }

  .footer-link { color: #636e72; transition: color 0.3s; }
  .footer-link:hover { color: var(--brand-green-dark); }
</style>