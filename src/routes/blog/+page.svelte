<script lang="ts">
  import { base } from '$app/paths';
  import { fly } from 'svelte/transition';

  const posts = [
    { 
      href: '/blog/posts/post1', 
      title: 'Why This Storage Converter Uses Binary Prefixes', 
      category: 'Technical',
      description: 'Understand the difference between binary (1024-based) and decimal (1000-based) units and why it matters for accuracy.' 
    },
    { 
      href: '/blog/posts/post2', 
      title: 'Achieving Bit-Level Precision with BigInt', 
      category: 'Engineering',
      description: 'Explore how JavaScript BigInt enables exact integer math for conversions up to exabytes without precision loss.' 
    },
    { 
      href: '/blog/posts/post3', 
      title: 'Live Bidirectional Conversion Explained', 
      category: 'Features',
      description: 'See how the tool instantly updates all fields in both directions as you type, delivering seamless real-time results.' 
    },
    { 
      href: '/blog/posts/post4', 
      title: 'Handling Decimal Inputs and Fractional Results', 
      category: 'Math',
      description: 'Learn how the converter parses decimal values accurately, rounding to the nearest bit when needed.' 
    },
    { 
      href: '/blog/posts/post5', 
      title: 'Input Validation for Reliable Use', 
      category: 'Security',
      description: 'Discover the real-time validation that accepts only valid numbers and gracefully handles empty entries.' 
    },
    { 
      href: '/blog/posts/post6', 
      title: 'Common Use Cases for Storage Conversions', 
      category: 'Guides',
      description: 'Practical scenarios: comparing drive capacities, calculating bandwidth, and planning cloud storage.' 
    },
    { 
      href: '/blog/posts/post7', 
      title: 'Supported Units and Conversion Chain', 
      category: 'Reference',
      description: 'Full breakdown of the supported units (bit to exabyte) and the exact binary scaling factors used.' 
    }
  ];
</script>

<svelte:head>
  <title>Blog | AxelBase Insights</title>
  <meta name="description" content="In-depth articles and guides on digital storage units and binary prefixes." />
</svelte:head>

<div class="container py-5 blog-container">
  <header class="text-center mb-5 animate-fade">
    <span class="badge rounded-pill px-3 py-2 mb-3 cat-badge">THE AXELBASE BLOG</span>
    <h1 class="display-4 fw-bold mb-3 header-title">
      Storage Size <span class="text-green">Insights</span>
    </h1>
    <p class="lead text-muted mx-auto" style="max-width: 700px;">
      Deep dives into bit-accuracy, binary math, and practical guides for managing digital data sizes.
    </p>
  </header>

  <div class="posts-grid">
    {#each posts as post, i}
      <div in:fly={{ y: 20, duration: 600, delay: i * 100 }}>
        <a href="{base}{post.href}" class="card post-card h-100 text-decoration-none">
          <div class="card-body p-4 d-flex flex-column">
            <div class="d-flex justify-content-between align-items-center mb-3">
              <span class="post-category">{post.category}</span>
              <span class="post-date">5 min read</span>
            </div>
            
            <h2 class="post-title h5 fw-bold mb-3">{post.title}</h2>
            <p class="post-description text-muted mb-4">{post.description}</p>
            
            <div class="mt-auto d-flex align-items-center read-more-wrapper">
              <span class="read-more fw-bold">Read Article</span>
              <div class="arrow-circle ms-2">
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" viewBox="0 0 16 16">
                  <path fill-rule="evenodd" d="M1 8a.5.5 0 0 1 .5-.5h11.793l-3.147-3.146a.5.5 0 0 1 .708-.708l4 4a.5.5 0 0 1 0 .708l-4 4a.5.5 0 0 1-.708-.708L13.293 8.5H1.5A.5.5 0 0 1 1 8z"/>
                </svg>
              </div>
            </div>
          </div>
        </a>
      </div>
    {/each}
  </div>
</div>

<style>
  .blog-container {
    padding-bottom: 8rem;
  }

  .header-title {
    color: #2d3436;
  }

  .text-green {
    color: #5a8a51;
  }

  .cat-badge {
    background-color: var(--brand-green-light);
    color: #4b7a43;
    font-weight: 700;
    letter-spacing: 1px;
    font-size: 0.75rem;
  }

  .posts-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(340px, 1fr));
    gap: 2rem;
  }

  /* Bubbly Post Card */
  .post-card {
    background: #ffffff;
    border-radius: 24px;
    border: 1px solid rgba(189, 236, 182, 0.3);
    transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  }

  .post-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 20px 40px rgba(189, 236, 182, 0.25);
    border-color: var(--brand-green);
  }

  .post-category {
    font-size: 0.7rem;
    font-weight: 800;
    text-transform: uppercase;
    color: var(--brand-green-dark);
    background: var(--brand-green-light);
    padding: 4px 12px;
    border-radius: 50px;
  }

  .post-date {
    font-size: 0.8rem;
    color: #adb5bd;
  }

  .post-title {
    color: #2d3436;
    line-height: 1.4;
    transition: color 0.3s ease;
  }

  .post-card:hover .post-title {
    color: #4b7a43;
  }

  .post-description {
    font-size: 0.95rem;
    line-height: 1.6;
  }

  /* Read More Animation */
  .read-more {
    color: var(--text-dark);
    font-size: 0.9rem;
  }

  .arrow-circle {
    width: 32px;
    height: 32px;
    background: var(--brand-green-light);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    transition: all 0.3s ease;
    color: #4b7a43;
  }

  .post-card:hover .arrow-circle {
    background: var(--brand-green);
    color: white;
    transform: translateX(5px);
  }

  @media (max-width: 768px) {
    .posts-grid {
      grid-template-columns: 1fr;
    }
  }
</style>