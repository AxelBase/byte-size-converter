<script lang="ts">
  import { base } from '$app/paths';
</script>

<svelte:head>
  <title>Privacy Policy | Storage Size Converter</title>
  <meta name="description" content="Read how the Storage Size Converter protects your privacy by processing everything locally in your browser with zero data collection." />
  <meta property="og:title" content="Privacy Policy | Storage Size Converter" />
  <meta property="og:description" content="Read how the Storage Size Converter protects your privacy by processing everything locally in your browser with zero data collection." />
  <meta property="og:url" content="{base}/privacy" />
  <meta property="og:type" content="website" />
  <meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="container fade-in post-layout">
  <div class="breadcrumbs">
    <a href="{base}/">Home</a>
    <span>/</span>
    <p>Privacy Policy</p>
  </div>

  <article class="prose">
    <h1>Privacy Policy</h1>

    <p class="post-meta">Effective Date: March 10, 2026</p>

    <h2>1. Introduction</h2>
    <p>Welcome to the <strong>Storage Size Converter</strong>, a simple, client-side web utility for converting digital storage units (bits to exabytes) with bit-level accuracy. We are deeply committed to user privacy. This tool runs <strong>entirely in your browser</strong> using JavaScript and BigInt — <strong>no data is ever sent to us or any third party</strong>. Because nothing is collected, transmitted, or stored on our side, this Privacy Policy is short and straightforward.</p>

    <h2>2. Information We Do Not Collect</h2>
    <p>We do <strong>not</strong> collect, store, or have access to:</p>
    <ul>
      <li>Any personal information (name, email, IP address, location, device details)</li>
      <li>Any input values you enter (kilobytes, gigabytes, decimals, etc.)</li>
      <li>Any usage statistics, timestamps, or session data</li>
      <li>Any analytics, tracking pixels, or telemetry</li>
    </ul>
    <p>All conversions happen locally. Your numbers never leave your device.</p>

    <h2>3. How the Tool Operates</h2>
    <p>When you type a value into any field:</p>
    <ul>
      <li>The input is processed using <strong>client-side JavaScript</strong> and <strong>BigInt arithmetic</strong></li>
      <li>Results are calculated and displayed instantly in the browser</li>
      <li>No network requests are made (except to load static assets like CSS/JS on page load)</li>
      <li>The browser may temporarily hold your typed values in memory during the session — this data is cleared when you close or refresh the tab</li>
    </ul>
    <p>There is <strong>no server interaction</strong>, <strong>no backend</strong>, and <strong>no persistent storage</strong>.</p>

    <h2>4. Third-Party Services & Dependencies</h2>
    <p>We use only static, open-source libraries (Svelte, Bootstrap) and no third-party services that collect data. CDNs may be used for Bootstrap files, but these do not track users or log requests in a personally identifiable way.</p>

    <h2>5. Cookies and Tracking</h2>
    <p>This site uses <strong>no cookies</strong>, <strong>no localStorage</strong> for tracking, and <strong>no analytics tools</strong>. Your visit is completely anonymous and stateless beyond the current page session.</p>

    <h2>6. Security & Responsibility</h2>
    <p>Since we collect nothing, there is no risk of data breach from our side. We recommend using a modern, up-to-date browser and avoiding entering sensitive numbers if the device is shared or untrusted.</p>

    <h2>7. Children’s Privacy</h2>
    <p>The tool is not directed at children under 13. We do not knowingly collect data from anyone under 13.</p>

    <h2>8. Changes to This Policy</h2>
    <p>We may revise this policy to reflect changes in the tool. Updates will be posted here with a new effective date.</p>

    <h2>9. Contact</h2>
    <p>For questions about this Privacy Policy, use the contact information provided on the site (if any).</p>

    <p class="italic-note">By using the Storage Size Converter, you acknowledge that <strong>no personal data is collected</strong> and your conversions remain private on your device.</p>
  </article>
</div>

<style>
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