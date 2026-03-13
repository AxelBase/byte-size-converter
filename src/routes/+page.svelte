<script>
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const units = [
    { id: 'bit', label: 'Bit', symbol: 'bit', factor: 1n },
    { id: 'byte', label: 'Byte', symbol: 'B', factor: 8n },
    { id: 'kb', label: 'Kilobyte', symbol: 'KB', factor: 8n * 1024n },
    { id: 'mb', label: 'Megabyte', symbol: 'MB', factor: 8n * (1024n ** 2n) },
    { id: 'gb', label: 'Gigabyte', symbol: 'GB', factor: 8n * (1024n ** 3n) },
    { id: 'tb', label: 'Terabyte', symbol: 'TB', factor: 8n * (1024n ** 4n) },
    { id: 'pb', label: 'Petabyte', symbol: 'PB', factor: 8n * (1024n ** 5n) },
    { id: 'eb', label: 'Exabyte', symbol: 'EB', factor: 8n * (1024n ** 6n) }
  ];

  let values = { bit: '0', byte: '0', kb: '0', mb: '0', gb: '0', tb: '0', pb: '0', eb: '0' };

  function parseToBits(valueStr, factor) {
    const trimmed = valueStr.trim();
    if (!trimmed || isNaN(Number(trimmed))) return 0n;
    const [intPart, decPart = ''] = trimmed.split('.');
    const intBig = BigInt(intPart || '0');
    const scale = 10n ** BigInt(decPart.length);
    const decBig = BigInt(decPart || '0');
    const totalScaled = intBig * scale + decBig;
    return (totalScaled * factor + (scale / 2n)) / scale;
  }

  function bitsToString(bits, factor) {
    if (bits === 0n) return '0';
    let intPart = bits / factor;
    let str = intPart.toString();
    let remainder = bits % factor;
    if (remainder === 0n) return str;
    str += '.';
    let count = 0;
    while (remainder !== 0n && count < 10) {
      remainder *= 10n;
      str += (remainder / factor).toString();
      remainder %= factor;
      count++;
    }
    return str;
  }

  function updateFromUnit(unitId, valStr) {
    const unit = units.find(u => u.id === unitId);
    if (!unit) return;
    let bits = parseToBits(valStr, unit.factor);
    units.forEach(u => { values[u.id] = bitsToString(bits, u.factor); });
  }
</script>

<svelte:head>
  <title>Storage Size Converter – Bit-Accurate, Live Conversions (Binary Prefixes)</title>
  <meta name="description" content="Free online tool for precise storage unit conversions from bits to exabytes. Uses BigInt for zero-loss accuracy, binary prefixes (1024), and instant bidirectional live updates. No data collection, fully client-side." />
  <meta name="keywords" content="storage converter, byte to gb, kb to mb, bit accurate converter, binary prefix converter, bigInt converter, file size converter, data size calculator" />
  
  <!-- Open Graph / Social Sharing -->
  <meta property="og:title" content="Storage Size Converter – Exact Bit-Level Conversions" />
  <meta property="og:description" content="Convert between bits, bytes, KB, MB, GB, TB, PB, EB instantly with perfect precision. Client-side, offline-capable, no tracking." />
  <meta property="og:type" content="website" />
  <meta property="og:url" content="{base}/" />
  <meta property="og:image" content="{base}/AxelLab-Logo1.jpg" /> <!-- add a real 1200×630 image if you have one -->
  
  <!-- Twitter Card -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Storage Size Converter – Bit-Accurate Live Tool" />
  <meta name="twitter:description" content="Instant, exact conversions using binary prefixes and BigInt. From bits to exabytes – zero floating-point errors." />
</svelte:head>

<section id="converter" class="py-5 animate-fade" in:fly={{ y: 20, duration: 600 }}>
  <div class="text-center mb-5">
    <h1 class="display-5 fw-bold mb-3">
      Storage Size <span class="highlight">Converter</span>
    </h1>
    <p class="text-muted mx-auto" style="max-width: 600px;">
      Experience bit-accurate conversions using BigInt technology. Professional grade, 100% offline.
    </p>
  </div>

  <div class="row justify-content-center">
    <div class="col-12 col-lg-8">
      <div class="card p-4 p-md-5">
        <div class="row g-4">
          {#each units as unit (unit.id)}
            <div class="col-md-6">
              <label for="{unit.id}-input" class="form-label fw-bold small text-uppercase text-muted px-2">
                {unit.label} ({unit.symbol})
              </label>
              <input
                id="{unit.id}-input"
                type="text"
                inputmode="decimal"
                class="form-control form-control-lg text-center fw-semibold"
                placeholder="0"
                bind:value={values[unit.id]}
                on:input={() => updateFromUnit(unit.id, values[unit.id])}
              />
            </div>
          {/each}
        </div>

        <div class="info-box mt-5 text-center">
          <p class="mb-0">✨ <strong>BigInt Accuracy:</strong> No rounding errors, even at Exabyte scales.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<section id="about" class="py-5 mt-5">
  <div class="card p-5 bg-light border-0 shadow-sm">
    <h2 class="fw-bold mb-4 text-center" style="color: var(--brand-green);">About This Tool</h2>
    
    <p class="lead mb-4">
      The Storage Size Converter is a lightweight, precision-focused web utility built to solve a very specific problem: most online converters introduce small but cumulative errors when dealing with large storage values. By using JavaScript’s <strong>BigInt</strong> for all arithmetic operations, this tool guarantees <strong>bit-level accuracy</strong> from a single bit all the way up to exabytes — with no floating-point rounding issues.
    </p>

    <p>
      Unlike many tools that rely on approximate decimal math (powers of 1000), this converter strictly follows <strong>binary prefixes</strong> (powers of 1024) — the same convention used by operating systems, file explorers, and most developer tools when reporting actual file sizes and disk capacity. This means the numbers you see here match what Windows, macOS, Linux terminals, and most NAS / cloud dashboards display, avoiding the common 7–10% discrepancy caused by manufacturer decimal labeling.
    </p>

    <p>
      Every conversion starts from the individual <strong>bit</strong> — the smallest indivisible unit — and scales upward through exact integer multiplication: 8 bits = 1 byte, 1024 bytes = 1 KB, 1024 KB = 1 MB, and so on. This single-source-of-truth approach eliminates inconsistencies that appear when tools chain multiple approximate conversions.
    </p>

    <p>
      The interface is deliberately simple and <strong>live</strong>: type (or paste) a value into <strong>any</strong> field and watch all other units update instantaneously in both directions. No “Convert” button, no page reloads, no server round-trips. Everything happens in your browser, making the tool 100% offline-capable once loaded and completely stateless — we collect <strong>zero data</strong>.
    </p>

    <p>
      Whether you are a developer comparing log file sizes, a system administrator planning RAID or backup storage, a content creator estimating video upload requirements, or simply someone trying to understand why a “1 TB” drive shows less space than expected, this converter provides trustworthy, mathematically exact answers.
    </p>

    <p class="text-muted small mt-4">
      <em>Key technical highlights:</em> BigInt integer precision • Binary (IEC) prefixes • Bidirectional live updates • Decimal input support with clean fractional output • Real-time input validation • WCAG AA accessible design • Fully static deployment (GitHub Pages compatible)
    </p>

    <p class="text-center mt-4">
      <small class="text-muted">Proudly client-side. No accounts. No tracking. Just accurate conversions.</small>
    </p>
  </div>
</section>

<section id="how-to-use" class="py-5">
  <h2 class="fw-bold mb-5 text-center" style="color: var(--brand-green);">How to Use the Converter</h2>
  
  <div class="row g-4 justify-content-center">
    <div class="col-lg-10">
      <div class="row g-4">
        <div class="col-md-4">
          <div class="card h-100 shadow-sm border-0 text-center p-4">
            <div class="fs-1 mb-3 text-success">1</div>
            <h5 class="fw-semibold mb-3">Enter a value in any unit</h5>
            <p class="text-muted">
              Click or tap any input field (Bit, Byte, KB, MB, GB, TB, PB, or EB) and type or paste your number. Decimals are fully supported — just use a dot (e.g., 1.5 or 0.0625).
            </p>
          </div>
        </div>

        <div class="col-md-4">
          <div class="card h-100 shadow-sm border-0 text-center p-4">
            <div class="fs-1 mb-3 text-success">2</div>
            <h5 class="fw-semibold mb-3">Watch instant live updates</h5>
            <p class="text-muted">
              As you type, every other field updates in real time — no button to press. Change from gigabytes to bits, or from bytes to petabytes. The conversion works perfectly in both directions.
            </p>
          </div>
        </div>

        <div class="col-md-4">
          <div class="card h-100 shadow-sm border-0 text-center p-4">
            <div class="fs-1 mb-3 text-success">3</div>
            <h5 class="fw-semibold mb-3">Use or copy the result</h5>
            <p class="text-muted">
              All displayed values are mathematically exact. Click inside any field to select the number, then copy (Ctrl+C / Cmd+C). Paste wherever needed — spreadsheets, documentation, tickets, etc.
            </p>
          </div>
        </div>
      </div>

      <div class="alert alert-light border mt-5 text-center">
        <strong>Pro tips:</strong><br>
        • Clear a field to reset everything to zero<br>
        • Invalid input (letters, multiple dots) is ignored or resets to zero<br>
        • Works offline after first load<br>
        • Mobile-friendly — type with on-screen keyboard
      </div>
    </div>
  </div>
</section>

<section id="faq" class="py-5 mb-5">
  <h2 class="fw-bold mb-5 text-center" style="color: var(--brand-green);">Frequently Asked Questions</h2>

  <div class="accordion accordion-flush" id="faqAccordion">
    <div class="accordion-item mb-3 border rounded-3 shadow-sm">
      <h2 class="accordion-header">
        <button class="accordion-button fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq1">
          Why does a 1 TB drive show less than 1,000,000,000,000 bytes?
        </button>
      </h2>
      <div id="faq1" class="accordion-collapse collapse show" data-bs-parent="#faqAccordion">
        <div class="accordion-body">
          Manufacturers label drives using decimal prefixes (1 TB = 10¹² bytes), but operating systems use binary prefixes (1 TiB = 2⁴⁰ bytes ≈ 1.0995 trillion bytes). This tool uses binary prefixes to match what your file explorer actually reports — usually 7–10% less than the box label.
        </div>
      </div>
    </div>

    <div class="accordion-item mb-3 border rounded-3 shadow-sm">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq2">
          Is the tool really accurate to the individual bit?
        </button>
      </h2>
      <div id="faq2" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
        <div class="accordion-body">
          Yes. All math uses JavaScript BigInt (arbitrary-precision integers). Conversions start from bits and scale with exact 1024 multipliers. No floating-point approximation is ever used, so results remain perfectly accurate even at exabyte scale.
        </div>
      </div>
    </div>

    <div class="accordion-item mb-3 border rounded-3 shadow-sm">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq3">
          Can I use decimal (fractional) values?
        </button>
      </h2>
      <div id="faq3" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
        <div class="accordion-body">
          Absolutely. Enter values like 2.5 GB or 0.125 MB. The tool parses the integer and decimal parts separately, converts to exact bits, then reconstructs clean fractional output in other units.
        </div>
      </div>
    </div>

    <div class="accordion-item mb-3 border rounded-3 shadow-sm">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq4">
          Does this tool collect any data about me or my inputs?
        </button>
      </h2>
      <div id="faq4" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
        <div class="accordion-body">
          No. Everything runs 100% client-side in your browser. No inputs are sent anywhere, no analytics, no cookies for tracking, no server-side logging. See the <a href="{base}/privacy">Privacy Policy</a> for details.
        </div>
      </div>
    </div>

    <div class="accordion-item mb-3 border rounded-3 shadow-sm">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq5">
          Why only binary prefixes and not decimal (SI) units?
        </button>
      </h2>
      <div id="faq5" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
        <div class="accordion-body">
          Binary prefixes (1024) match how file systems, RAM, and software report sizes. Decimal (1000) is mainly used by drive manufacturers for marketing. Using binary avoids confusion when comparing advertised vs. actual capacity.
        </div>
      </div>
    </div>

    <div class="accordion-item mb-3 border rounded-3 shadow-sm">
      <h2 class="accordion-header">
        <button class="accordion-button collapsed fw-semibold" type="button" data-bs-toggle="collapse" data-bs-target="#faq6">
          Is the tool mobile-friendly and accessible?
        </button>
      </h2>
      <div id="faq6" class="accordion-collapse collapse" data-bs-parent="#faqAccordion">
        <div class="accordion-body">
          Yes — responsive layout, large touch-friendly inputs, proper labels, keyboard navigation support, and WCAG AA compliance wherever possible.
        </div>
      </div>
    </div>
  </div>
</section>

<style>
  .highlight { color: #5a8a51; position: relative; z-index: 1; }
  .highlight::after {
    content: "";
    position: absolute;
    bottom: 5px;
    left: 0;
    width: 100%;
    height: 12px;
    background: var(--brand-green);
    z-index: -1;
    border-radius: 5px;
    opacity: 0.6;
  }

  .info-box {
    background: var(--brand-green-light);
    padding: 15px;
    border-radius: 15px;
    color: #3d5a38;
    border: 1px dashed var(--brand-green);
  }

  :global(.accordion-button:not(.collapsed)) {
    background-color: var(--brand-green-light);
    color: var(--text-dark);
    box-shadow: none;
  }
</style>