<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Terms and Conditions | Storage Size Converter</title>
  <meta name="description" content="Review the Terms and Conditions for using the Storage Size Converter – a free, client-side, no-data-collection tool." />
  <meta property="og:title" content="Terms and Conditions | Storage Size Converter" />
  <meta property="og:description" content="Review the Terms and Conditions for using the Storage Size Converter – a free, client-side, no-data-collection tool." />
  <meta property="og:url" content="{base}/terms" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Terms and Conditions</p>
  </div>

  <article class="prose">
    <h1>Terms and Conditions</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Acceptance of Terms</h2>
    <p>By accessing or using the <strong>Storage Size Converter</strong> (the "Service"), you agree to be bound by these Terms and Conditions ("Terms"). If you do not agree, do not use the Service. These Terms form a legally binding agreement between you and the operator of this static website.</p>

    <h2>2. Description of Service</h2>
    <p>The Service is a <strong>free, client-side web utility</strong> that converts between digital storage units (bit, byte, KB, MB, GB, TB, PB, EB) using exact binary prefixes and BigInt arithmetic. All processing occurs in your browser. <strong>No data is sent to any server</strong>, and the Service is provided <strong>as-is</strong> with no warranties.</p>

    <h2>3. Permitted Use</h2>
    <p>You may use the Service for:</p>
    <ul>
      <li>Personal, educational, or professional storage unit conversions</li>
      <li>Non-commercial purposes</li>
      <li>Linking to the tool from your own content</li>
    </ul>
    <p>You may <strong>not</strong>:</p>
    <ul>
      <li>Attempt to reverse-engineer, copy, or create derivative works of the code for commercial redistribution</li>
      <li>Use the Service in any unlawful manner</li>
      <li>Impersonate any person or misrepresent affiliation</li>
    </ul>

    <h2>4. No Data Collection</h2>
    <p>As stated in our <a href="{base}/privacy">Privacy Policy</a>, we collect <strong>no personal data</strong>, <strong>no usage statistics</strong>, and <strong>no input values</strong>. Your conversions remain private on your device. You acknowledge that we have <strong>no access</strong> to anything you type or calculate.</p>

    <h2>5. Accuracy & Reliability</h2>
    <p>We strive for mathematical precision using binary prefixes (1024-based) and BigInt. However, the Service is provided <strong>without warranty of any kind</strong>. Results are for informational purposes only. <strong>We are not liable</strong> for any decisions made based on converted values, including financial, legal, or operational choices.</p>

    <h2>6. Limitation of Liability</h2>
    <p>To the fullest extent permitted by law, we shall <strong>not be liable</strong> for any indirect, incidental, special, consequential, or punitive damages arising from use of the Service — even if advised of the possibility of such damages.</p>

    <h2>7. Changes to the Service or Terms</h2>
    <p>We may modify, suspend, or discontinue the Service at any time without notice. We may update these Terms; continued use after changes constitutes acceptance of the revised Terms.</p>

    <h2>8. Intellectual Property</h2>
    <p>The design, layout, and client-side code are owned by the operator or licensed appropriately. You may not reproduce or distribute the Service for commercial gain without permission.</p>

    <h2>9. Governing Law</h2>
    <p>These Terms are governed by the laws of the jurisdiction where the site operator is based, without regard to conflict of law principles.</p>

    <h2>10. Contact</h2>
    <p>Questions about these Terms should be directed through any contact method listed on the site (if provided).</p>

    <p class="italic-note">Thank you for using the Storage Size Converter. We hope it serves you well while keeping your data completely private.</p>
  </article>
</div>

<style>
  /* Identical style block as the Privacy page above */
  .post-layout {
    max-width: 800px;
    padding-top: 2rem;
    padding-bottom: 4rem;
  }

  .breadcrumbs {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    font-size: 0.9rem;
    color: var(--text-secondary);
  }
  .breadcrumbs a {
    color: var(--accent-secondary);
  }
  .breadcrumbs a:hover {
    text-decoration: underline;
  }
  .breadcrumbs p {
    margin: 0;
  }

  .prose {
    line-height: 1.8;
  }

  .prose .post-meta {
    color: var(--text-secondary);
    font-size: 0.9rem;
    margin-bottom: 2rem;
    border-bottom: 1px solid var(--border-color);
    padding-bottom: 1rem;
  }

  .prose h1, .prose h2 {
    color: var(--accent-secondary);
  }

  .prose h1 {
    font-size: 2.5rem;
    margin-bottom: 0.5rem;
  }

  .prose h2 {
    margin-top: 2.5rem;
    border-bottom: 1px solid var(--secondary-bg);
    padding-bottom: 0.5rem;
  }

  .prose p {
    color: var(--text-primary);
  }

  .prose ul {
    list-style-type: '→ ';
    padding-left: 1.5rem;
    color: var(--text-primary);
  }
  .prose ul li::marker {
    color: var(--accent-primary);
  }
  .prose ul li {
    padding-left: 0.5rem;
    margin-bottom: 0.5rem;
  }

  .prose .italic-note {
    font-style: italic;
    color: var(--text-secondary);
    text-align: center;
    margin-top: 3rem;
  }
</style>