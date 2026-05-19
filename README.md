<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Membership Details | Forum Fitness Club</title>
<link rel="stylesheet" href="style.css">
<style>
.breadcrumb { background:var(--dark);padding:1rem 0;border-bottom:1px solid var(--border); }
.breadcrumb-inner { max-width:1280px;margin:0 auto;padding:0 2.5rem;font-size:0.78rem;color:var(--muted); }
.breadcrumb-inner a { color:var(--muted);transition:color 0.2s; }
.breadcrumb-inner a:hover { color:var(--accent); }
.breadcrumb-inner span { margin:0 0.5rem; }

.detail-hero { background:var(--dark);padding:3rem 0;border-bottom:1px solid var(--border); }
.detail-hero-inner { max-width:1280px;margin:0 auto;padding:0 2.5rem;display:grid;grid-template-columns:1fr 380px;gap:4rem;align-items:start; }
.detail-gallery { position:relative;border-radius:6px;overflow:hidden; }
.detail-gallery img { width:100%;height:460px;object-fit:cover; }
.detail-gallery-badge { position:absolute;top:1.5rem;left:1.5rem;background:var(--accent);color:#fff;font-family:var(--fh);font-size:0.8rem;font-weight:800;letter-spacing:0.12em;text-transform:uppercase;padding:4px 14px;border-radius:2px; }
.detail-info {}
.detail-plan-tag { font-size:0.7rem;font-weight:800;letter-spacing:0.2em;text-transform:uppercase;color:var(--accent);margin-bottom:0.5rem; }
.detail-title { font-family:var(--fh);font-size:clamp(2.2rem,4vw,3.5rem);font-weight:900;text-transform:uppercase;line-height:1;margin-bottom:1rem; }
.detail-rating { display:flex;align-items:center;gap:0.75rem;margin-bottom:1.5rem; }
.detail-rating .stars span { color:var(--accent2);font-size:1rem; }
.detail-rating .count { font-size:0.83rem;color:var(--muted); }
.detail-price-block { background:var(--card);border:1px solid var(--border);border-radius:5px;padding:1.5rem;margin-bottom:1.5rem; }
.detail-price { font-family:var(--fh);font-size:3rem;font-weight:900;line-height:1; }
.detail-price sup { font-size:1.2rem;vertical-align:top;margin-top:0.4rem;display:inline-block; }
.detail-price .per { font-family:var(--ff);font-size:0.85rem;color:var(--muted);font-weight:400; }
.detail-price-note { font-size:0.8rem;color:var(--muted);margin-top:6px; }
.detail-price-annual { font-size:0.82rem;color:var(--accent2);margin-top:4px;font-weight:600; }
.detail-qty { display:flex;align-items:center;gap:1rem;margin-bottom:1rem; }
.detail-qty label { font-size:0.8rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;color:var(--muted); }
.qty-select { background:var(--steel);border:1px solid var(--border);color:var(--white);padding:0.5rem 1rem;border-radius:3px;font-family:var(--ff);font-size:0.9rem;cursor:pointer; }
.detail-add-btn { width:100%;padding:1.1rem;background:var(--accent);color:#fff;border:none;border-radius:3px;font-family:var(--fh);font-size:1.1rem;font-weight:800;text-transform:uppercase;letter-spacing:0.08em;cursor:pointer;transition:background 0.2s,transform 0.15s;margin-bottom:0.75rem; }
.detail-add-btn:hover { background:var(--accent-dark);transform:translateY(-1px); }
.detail-guest-btn { width:100%;padding:0.9rem;background:transparent;color:var(--white);border:1.5px solid rgba(255,255,255,0.25);border-radius:3px;font-family:var(--fh);font-size:0.95rem;font-weight:800;text-transform:uppercase;letter-spacing:0.08em;cursor:pointer;transition:border-color 0.2s;display:block;text-align:center; }
.detail-guest-btn:hover { border-color:rgba(255,255,255,0.6); }
.detail-guarantees { display:flex;flex-direction:column;gap:0.6rem;margin-top:1.5rem; }
.guarantee-line { display:flex;align-items:center;gap:0.6rem;font-size:0.82rem;color:rgba(255,255,255,0.6); }
.guarantee-line .g-icon { color:#4caf50;font-size:0.9rem; }

/* DETAIL BODY */
.detail-body { max-width:1280px;margin:0 auto;padding:4rem 2.5rem; }
.detail-tabs { display:flex;gap:0;border-bottom:1px solid var(--border);margin-bottom:3rem; }
.detail-tab { padding:1rem 1.8rem;background:none;border:none;color:var(--muted);font-size:0.82rem;font-weight:700;letter-spacing:0.1em;text-transform:uppercase;cursor:pointer;border-bottom:2px solid transparent;margin-bottom:-1px;transition:all 0.2s; }
.detail-tab:hover { color:var(--white); }
.detail-tab.active { color:var(--accent);border-bottom-color:var(--accent); }
.detail-tab-panel { display:none; }
.detail-tab-panel.show { display:block; }

/* FEATURES TAB */
.features-list { display:grid;grid-template-columns:1fr 1fr;gap:1rem; }
.feature-item { display:flex;align-items:flex-start;gap:1rem;padding:1.2rem;background:var(--card);border:1px solid var(--border);border-radius:4px; }
.feature-icon { width:40px;height:40px;background:rgba(214,58,31,0.1);color:var(--accent);border-radius:3px;display:flex;align-items:center;justify-content:center;font-size:1.1rem;flex-shrink:0; }
.feature-text h4 { font-size:0.9rem;font-weight:700; }
.feature-text p { font-size:0.8rem;color:var(--muted);margin-top:3px;line-height:1.5; }

/* REVIEWS TAB */
.reviews-header { display:flex;justify-content:space-between;align-items:center;margin-bottom:2rem;flex-wrap:wrap;gap:1rem; }
.review-summary { display:flex;align-items:center;gap:2rem; }
.review-big-num { font-family:var(--fh);font-size:4rem;font-weight:900;line-height:1; }
.review-breakdown { flex:1;max-width:280px; }
.review-bar-row { display:flex;align-items:center;gap:0.75rem;margin-bottom:6px; }
.review-bar-row span { font-size:0.78rem;color:var(--muted);width:36px;text-align:right; }
.review-bar-bg { flex:1;height:5px;background:var(--border);border-radius:3px;overflow:hidden; }
.review-bar-fill { height:100%;background:var(--accent2);border-radius:3px; }
.reviews-grid { display:flex;flex-direction:column;gap:1.5rem; }
.review-card { background:var(--card);border:1px solid var(--border);border-radius:5px;padding:1.5rem; }
.review-top { display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:1rem; }
.review-author { display:flex;align-items:center;gap:0.75rem; }
.review-avatar { width:42px;height:42px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-weight:800;font-size:0.88rem;flex-shrink:0; }
.review-name { font-weight:700;font-size:0.95rem; }
.review-date { font-size:0.75rem;color:var(--muted); }
.review-stars span { color:var(--accent2); }
.review-badge { font-size:0.68rem;font-weight:800;letter-spacing:0.1em;text-transform:uppercase;background:rgba(214,58,31,0.1);color:var(--accent);padding:2px 8px;border-radius:2px; }
.review-text { font-size:0.9rem;color:rgba(255,255,255,0.75);line-height:1.75; }
.review-helpful { font-size:0.75rem;color:var(--muted);margin-top:1rem; }
.review-helpful button { background:none;border:1px solid var(--border);color:var(--muted);padding:3px 10px;border-radius:2px;font-size:0.72rem;cursor:pointer;margin-left:6px;transition:all 0.2s; }
.review-helpful button:hover { border-color:rgba(255,255,255,0.3);color:var(--white); }

/* RELATED */
.related-section { background:var(--dark);padding:4rem 0;border-top:1px solid var(--border); }
.related-inner { max-width:1280px;margin:0 auto;padding:0 2.5rem; }
.related-grid { display:grid;grid-template-columns:repeat(3,1fr);gap:1.5rem;margin-top:2.5rem; }
.related-card { background:var(--card);border:1px solid var(--border);border-radius:5px;overflow:hidden;transition:transform 0.2s;cursor:pointer; }
.related-card:hover { transform:translateY(-3px); }
.related-card img { width:100%;height:160px;object-fit:cover; }
.related-card-body { padding:1.2rem; }
.related-card h4 { font-family:var(--fh);font-size:1.2rem;font-weight:800;text-transform:uppercase; }
.related-card .price { color:var(--accent);font-family:var(--fh);font-size:1.3rem;font-weight:900;margin-top:0.5rem; }
.related-card .price span { font-family:var(--ff);font-size:0.78rem;color:var(--muted);font-weight:400; }

@media(max-width:900px){ .detail-hero-inner{grid-template-columns:1fr;} .features-list{grid-template-columns:1fr;} .related-grid{grid-template-columns:1fr 1fr;} }
@media(max-width:600px){ .related-grid{grid-template-columns:1fr;} .detail-tabs{overflow-x:auto;} }
</style>
</head>
<body>

<nav class="navbar">
  <div class="navbar-inner">
    <a href="index.html" class="nav-logo">
      <img src="images/logo.png" alt="Forum Fitness" onerror="this.outerHTML='<span style=\'font-family:var(--fh);font-size:1.3rem;font-weight:900\'>FORUM<span style=\'color:var(--accent)\'>.</span>FITNESS</span>'">
    </a>
    <ul class="nav-links">
      <li><a href="index.html">Home</a></li>
      <li><a href="memberships.html">Memberships</a></li>
      <li><a href="classes.html">Classes</a></li>
      <li><a href="index.html#amenities">Amenities</a></li>
      <li><a href="index.html#contact">Contact</a></li>
    </ul>
    <div class="nav-right">
      <a href="cart.html" class="cart-link">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M6 2L3 6v14a2 2 0 002 2h14a2 2 0 002-2V6l-3-4z"/><line x1="3" y1="6" x2="21" y2="6"/><path d="M16 10a4 4 0 01-8 0"/></svg>
        Cart <span class="cart-badge" style="display:none">0</span>
      </a>
      <a href="https://form.jotform.com/forumfitness/be-our-guest" target="_blank" class="btn-nav-primary">Free Guest Pass</a>
    </div>
    <button class="hamburger"><span></span><span></span><span></span></button>
  </div>
</nav>
<div class="mobile-nav">
  <a href="index.html">Home</a><a href="memberships.html">Memberships</a>
  <a href="classes.html">Classes</a><a href="index.html#contact">Contact</a>
  <a href="cart.html" class="btn-nav-primary">View Cart</a>
</div>

<main class="page-wrap">

  <div class="breadcrumb">
    <div class="breadcrumb-inner">
      <a href="index.html">Home</a><span>/</span>
      <a href="memberships.html">Memberships</a><span>/</span>
      <span id="bc-plan">Plan Details</span>
    </div>
  </div>

  <section class="detail-hero">
    <div class="detail-hero-inner">
      <div class="detail-gallery">
        <img id="detail-img" src="images/hero-bg.jpg" alt="">
        <div class="detail-gallery-badge" id="detail-badge">Premium Plan</div>
      </div>
      <div class="detail-info">
        <div class="detail-plan-tag">Membership Plan</div>
        <h1 class="detail-title" id="detail-title">Premium Membership</h1>
        <div class="detail-rating">
          <div class="stars">
            <span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span>
          </div>
          <span class="count" id="detail-review-count">4.9 · 84 reviews</span>
        </div>
        <div class="detail-price-block">
          <div class="detail-price" id="detail-price"><sup>$</sup>49<span class="per">/month</span></div>
          <div class="detail-price-note" id="detail-price-note">$49 enrollment fee · waived first month</div>
          <div class="detail-price-annual" id="detail-price-annual">Pay annually: $470/yr — save $118 (20% off)</div>
        </div>
        <div class="detail-qty">
          <label>Billing</label>
          <select class="qty-select" id="billing-select" onchange="updateBilling(this.value)">
            <option value="monthly">Monthly</option>
            <option value="annual">Annual (Save 20%)</option>
          </select>
        </div>
        <button class="detail-add-btn" id="add-to-cart-btn" onclick="addCurrentPlan()">Add to Cart</button>
        <a href="https://form.jotform.com/forumfitness/be-our-guest" target="_blank" class="detail-guest-btn">Try Free — Get Guest Pass</a>
        <div class="detail-guarantees">
          <div class="guarantee-line"><span class="g-icon">✓</span> Cancel anytime — no long-term contract</div>
          <div class="guarantee-line"><span class="g-icon">✓</span> 30-day satisfaction guarantee</div>
          <div class="guarantee-line"><span class="g-icon">✓</span> Instant gym floor access upon enrollment</div>
          <div class="guarantee-line"><span class="g-icon">✓</span> Enrollment fee waived first month</div>
        </div>
      </div>
    </div>
  </section>

  <div class="detail-body">
    <div class="detail-tabs">
      <button class="detail-tab active" onclick="showTab('features',this)">What's Included</button>
      <button class="detail-tab" onclick="showTab('how-it-works',this)">How It Works</button>
      <button class="detail-tab" onclick="showTab('reviews',this)">Reviews</button>
      <button class="detail-tab" onclick="showTab('faq',this)">FAQ</button>
    </div>

    <div id="tab-features" class="detail-tab-panel show">
      <div class="features-list" id="features-grid">
        <!-- populated by JS -->
      </div>
    </div>

    <div id="tab-how-it-works" class="detail-tab-panel">
      <div style="max-width:680px">
        <h3 style="font-family:var(--fh);font-size:1.8rem;font-weight:900;text-transform:uppercase;margin-bottom:2rem">How Enrollment Works</h3>
        <div style="display:flex;flex-direction:column;gap:1.5rem">
          <div style="display:flex;align-items:flex-start;gap:1.5rem">
            <div style="width:48px;height:48px;background:var(--accent);border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:var(--fh);font-size:1.4rem;font-weight:900;flex-shrink:0">1</div>
            <div><h4 style="font-weight:700;margin-bottom:4px">Add to Cart &amp; Checkout</h4><p style="color:var(--muted);font-size:0.9rem;line-height:1.7">Select your plan, add to cart, and complete the secure checkout. Your enrollment fee is collected here.</p></div>
          </div>
          <div style="display:flex;align-items:flex-start;gap:1.5rem">
            <div style="width:48px;height:48px;background:var(--accent);border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:var(--fh);font-size:1.4rem;font-weight:900;flex-shrink:0">2</div>
            <div><h4 style="font-weight:700;margin-bottom:4px">Visit the Club</h4><p style="color:var(--muted);font-size:0.9rem;line-height:1.7">Come to 21-29 West 25th Street, Bayonne. Our team will get you set up with your key fob, welcome packet, and a brief orientation.</p></div>
          </div>
          <div style="display:flex;align-items:flex-start;gap:1.5rem">
            <div style="width:48px;height:48px;background:var(--accent);border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:var(--fh);font-size:1.4rem;font-weight:900;flex-shrink:0">3</div>
            <div><h4 style="font-weight:700;margin-bottom:4px">Start Training</h4><p style="color:var(--muted);font-size:0.9rem;line-height:1.7">Your access is activated immediately. Book your first class, explore the gym floor, or jump into the virtual studio — it's all yours.</p></div>
          </div>
          <div style="display:flex;align-items:flex-start;gap:1.5rem">
            <div style="width:48px;height:48px;background:var(--steel);border:1px solid var(--border);border-radius:50%;display:flex;align-items:center;justify-content:center;font-family:var(--fh);font-size:1.4rem;font-weight:900;flex-shrink:0">4</div>
            <div><h4 style="font-weight:700;margin-bottom:4px">Monthly Billing</h4><p style="color:var(--muted);font-size:0.9rem;line-height:1.7">Your membership auto-renews monthly. Cancel anytime with 30 days notice — no penalty, no hassle.</p></div>
          </div>
        </div>
      </div>
    </div>

    <div id="tab-reviews" class="detail-tab-panel">
      <div class="reviews-header">
        <div class="review-summary">
          <div>
            <div class="review-big-num" id="review-avg">4.9</div>
            <div class="stars" style="margin-top:4px"><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span></div>
            <div style="font-size:0.78rem;color:var(--muted);margin-top:4px" id="review-total-label">84 reviews</div>
          </div>
          <div class="review-breakdown">
            <div class="review-bar-row"><span>5★</span><div class="review-bar-bg"><div class="review-bar-fill" style="width:82%"></div></div><span style="width:auto;color:var(--muted);font-size:0.72rem">82%</span></div>
            <div class="review-bar-row"><span>4★</span><div class="review-bar-bg"><div class="review-bar-fill" style="width:13%"></div></div><span style="width:auto;color:var(--muted);font-size:0.72rem">13%</span></div>
            <div class="review-bar-row"><span>3★</span><div class="review-bar-bg"><div class="review-bar-fill" style="width:4%"></div></div><span style="width:auto;color:var(--muted);font-size:0.72rem">4%</span></div>
            <div class="review-bar-row"><span>2★</span><div class="review-bar-bg"><div class="review-bar-fill" style="width:1%"></div></div></div>
            <div class="review-bar-row"><span>1★</span><div class="review-bar-bg"><div class="review-bar-fill" style="width:0%"></div></div></div>
          </div>
        </div>
      </div>
      <div class="reviews-grid" id="reviews-container">
        <div class="review-card">
          <div class="review-top">
            <div class="review-author">
              <div class="review-avatar" style="background:#b02e15">MR</div>
              <div><div class="review-name">Michelle R.</div><div class="review-date">March 2026 · Bayonne, NJ</div></div>
            </div>
            <div><div class="review-stars"><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span></div><span class="review-badge">Verified Member</span></div>
          </div>
          <div class="review-text">"Forum Fitness completely changed my fitness routine. The group classes are incredible — the instructors are motivating and the energy is unlike any gym I've been to. The LES MILLS virtual studio is a game-changer. I've been a member for two years and I've seen real results. The facility is always clean, and the staff genuinely cares about you."</div>
          <div class="review-helpful">Helpful? <button onclick="this.textContent='👍 Liked'">👍 Yes</button><button>👎 No</button></div>
        </div>
        <div class="review-card">
          <div class="review-top">
            <div class="review-author">
              <div class="review-avatar" style="background:#1e40af">JR</div>
              <div><div class="review-name">James R.</div><div class="review-date">January 2026 · Jersey City, NJ</div></div>
            </div>
            <div><div class="review-stars"><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span></div><span class="review-badge">Verified Member</span></div>
          </div>
          <div class="review-text">"I travel constantly for work and the on-demand access through the Premium plan is a literal lifesaver. I can maintain my routine from a hotel room using the LES MILLS app. When I'm home, the live BODYCOMBAT classes are my absolute favorite. Best gym investment I've made. Worth every penny of the $49."</div>
          <div class="review-helpful">Helpful? <button onclick="this.textContent='👍 Liked'">👍 Yes</button><button>👎 No</button></div>
        </div>
        <div class="review-card">
          <div class="review-top">
            <div class="review-author">
              <div class="review-avatar" style="background:#065f46">DK</div>
              <div><div class="review-name">Diana K.</div><div class="review-date">February 2026 · Bayonne, NJ</div></div>
            </div>
            <div><div class="review-stars"><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span></div><span class="review-badge">Verified Member</span></div>
          </div>
          <div class="review-text">"As a total beginner I was nervous joining a gym. Forum Fitness welcomed me from day one. The Zumba class is my weekly therapy session — Maria is an incredible instructor. I've lost 22 pounds and made friends I genuinely look forward to seeing. The Premium plan gives me access to everything I need."</div>
          <div class="review-helpful">Helpful? <button onclick="this.textContent='👍 Liked'">👍 Yes</button><button>👎 No</button></div>
        </div>
        <div class="review-card">
          <div class="review-top">
            <div class="review-author">
              <div class="review-avatar" style="background:#7c3aed">TW</div>
              <div><div class="review-name">Thomas W.</div><div class="review-date">December 2025 · Bayonne, NJ</div></div>
            </div>
            <div><div class="review-stars"><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span style="color:#555">&#9733;</span></div><span class="review-badge">Verified Member</span></div>
          </div>
          <div class="review-text">"Upgraded from Classic to Premium and it was 100% worth it. The virtual studio runs classes every 30 minutes so I can always fit a workout in. Only reason for 4 stars is I wish there were more parking spots nearby, but the facility itself is excellent. BODYPUMP with Sarah is my weekly staple."</div>
          <div class="review-helpful">Helpful? <button onclick="this.textContent='👍 Liked'">👍 Yes</button><button>👎 No</button></div>
        </div>
        <div class="review-card">
          <div class="review-top">
            <div class="review-author">
              <div class="review-avatar" style="background:#b45309">AL</div>
              <div><div class="review-name">Andrea L.</div><div class="review-date">November 2025 · Bayonne, NJ</div></div>
            </div>
            <div><div class="review-stars"><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span><span>&#9733;</span></div><span class="review-badge">Verified Member</span></div>
          </div>
          <div class="review-text">"Been here 3 years and this place keeps getting better. They recently upgraded the virtual studio equipment and it is stunning. The instructors remember your name, the community feels real, and the class variety is something you won't find anywhere else in Hudson County. Forum Fitness is genuinely special."</div>
          <div class="review-helpful">Helpful? <button onclick="this.textContent='👍 Liked'">👍 Yes</button><button>👎 No</button></div>
        </div>
      </div>
    </div>

    <div id="tab-faq" class="detail-tab-panel">
      <div style="max-width:680px">
        <div style="display:flex;flex-direction:column">
          <div style="border-bottom:1px solid var(--border);padding:1.5rem 0">
            <h4 style="font-weight:700;margin-bottom:0.5rem">What's the difference between Premium and Classic?</h4>
            <p style="color:var(--muted);font-size:0.9rem;line-height:1.75">Classic includes all live group fitness classes and full gym access. Premium adds LES MILLS Virtual Studio, LES MILLS On Demand (700+ workout videos), 1 monthly guest pass, priority booking, and a 10% personal training discount.</p>
          </div>
          <div style="border-bottom:1px solid var(--border);padding:1.5rem 0">
            <h4 style="font-weight:700;margin-bottom:0.5rem">Can I cancel my membership after signing up?</h4>
            <p style="color:var(--muted);font-size:0.9rem;line-height:1.75">Yes. There are no long-term contracts. Simply provide 30 days written notice and your membership will be cancelled without any termination fees.</p>
          </div>
          <div style="border-bottom:1px solid var(--border);padding:1.5rem 0">
            <h4 style="font-weight:700;margin-bottom:0.5rem">Is there a free trial option before committing?</h4>
            <p style="color:var(--muted);font-size:0.9rem;line-height:1.75">Absolutely. Fill out the guest pass form for a complimentary visit to experience the facility. Premium and Elite members also get a 30-day free LES MILLS On Demand trial.</p>
          </div>
          <div style="border-bottom:1px solid var(--border);padding:1.5rem 0">
            <h4 style="font-weight:700;margin-bottom:0.5rem">When does billing start?</h4>
            <p style="color:var(--muted);font-size:0.9rem;line-height:1.75">Your first month's billing starts on enrollment day. The enrollment fee ($49) is collected at checkout but waived for your first month's membership. Monthly billing then renews on the same date each month.</p>
          </div>
          <div style="padding:1.5rem 0">
            <h4 style="font-weight:700;margin-bottom:0.5rem">Can I upgrade or downgrade my plan?</h4>
            <p style="color:var(--muted);font-size:0.9rem;line-height:1.75">Yes. Members can upgrade their plan at any time — the price difference is prorated for the current month. Downgrades take effect at the start of the next billing cycle.</p>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- RELATED PLANS -->
  <section class="related-section">
    <div class="related-inner">
      <p class="section-label">Also Consider</p>
      <h2 class="section-title" style="font-size:2.2rem">Other <span class="accent">Plans</span></h2>
      <div class="related-grid" id="related-grid">
        <div class="related-card" onclick="location.href='package-detail.html?plan=classic'">
          <img src="images/gym-floor.jpg" alt="Classic">
          <div class="related-card-body">
            <h4>Classic Membership</h4>
            <p style="font-size:0.82rem;color:var(--muted);margin:4px 0">Full gym + all live classes</p>
            <div class="price">$29<span>/mo</span></div>
          </div>
        </div>
        <div class="related-card" onclick="location.href='package-detail.html?plan=elite'">
          <img src="images/virtual-studio.jpg" alt="Elite">
          <div class="related-card-body">
            <h4>Elite Membership</h4>
            <p style="font-size:0.82rem;color:var(--muted);margin:4px 0">Premium + personal training</p>
            <div class="price">$89<span>/mo</span></div>
          </div>
        </div>
        <div class="related-card" onclick="location.href='package-detail.html?plan=pt-pack'">
          <img src="images/cycling-studio.jpg" alt="Personal Training">
          <div class="related-card-body">
            <h4>Personal Training Pack</h4>
            <p style="font-size:0.82rem;color:var(--muted);margin:4px 0">4 one-on-one sessions</p>
            <div class="price">$149<span>/ 4 sessions</span></div>
          </div>
        </div>
      </div>
    </div>
  </section>

</main>

<footer class="site-footer">
  <div class="footer-grid">
    <div class="footer-brand">
      <img src="images/logo.png" alt="Forum Fitness" onerror="this.outerHTML='<div style=\'font-family:var(--fh);font-size:1.4rem;font-weight:900;margin-bottom:1.2rem\'>FORUM<span style=\'color:var(--accent)\'>.</span>FITNESS</div>'">
      <p>A true hybrid fitness experience in Bayonne, NJ.</p>
      <div class="footer-contact"><a href="tel:2013390050">201-339-0050</a><a>21-29 West 25th Street, Bayonne, NJ</a></div>
    </div>
    <div class="footer-col"><h4>Explore</h4><a href="index.html">Home</a><a href="memberships.html">Memberships</a><a href="classes.html">Classes</a></div>
    <div class="footer-col"><h4>Get Started</h4><a href="https://form.jotform.com/forumfitness/be-our-guest" target="_blank">Free Guest Pass</a><a href="memberships.html">Join Now</a></div>
    <div class="footer-col"><h4>Hours</h4><a>Mon–Fri: 5:30 AM – 10 PM</a><a>Saturday: 7 AM – 7 PM</a><a>Sunday: 8 AM – 5 PM</a></div>
  </div>
  <div class="footer-bottom">
    <p>&copy; 2026 Forum Fitness Club &middot; Bayonne, NJ</p>
    <div class="footer-socials"><a href="http://fb.com/forumfitness" target="_blank">f</a><a href="#">in</a><a href="#">yt</a></div>
  </div>
</footer>

<script src="app.js"></script>
<script>
const PLANS = {
  classic: {
    title: 'Classic Membership', badge: 'Classic Plan',
    price: { monthly: 29, annual: 278 },
    priceDisplay: { monthly: '<sup>$</sup>29<span class="per">/month</span>', annual: '<sup>$</sup>278<span class="per">/year</span>' },
    note: { monthly: '$49 enrollment fee · waived first month', annual: 'Annual billing · $49 enrollment waived' },
    annual: { monthly: 'Pay annually: $278/yr — save $70 (20% off)', annual: '' },
    reviews: '4.7 · 56 reviews', reviewAvg: '4.7',
    img: 'images/about-gym.jpg',
    features: [
      {icon:'🏋', title:'Unlimited Gym Floor Access', desc:'Free weights, cardio machines, resistance equipment — open 7 days a week.'},
      {icon:'🧘', title:'All Live Group Fitness Classes', desc:'150+ weekly classes including Cycling, Zumba, Yoga, BODYPUMP, BODYCOMBAT, Barre, and more.'},
      {icon:'🚿', title:'Locker Rooms & Showers', desc:'Full-size lockers, showers, and amenities. Bring your own lock or rent one.'},
      {icon:'📍', title:'Key Fob Access', desc:'Convenient key fob entry for quick gym access — no sign-in required.'},
      {icon:'💪', title:'Free Weights & Cardio', desc:'Complete free weights section plus modern cardio equipment including treadmills, bikes, ellipticals, and rowers.'},
      {icon:'🤸', title:'Stretching & Recovery Area', desc:'Dedicated foam rolling, stretching mats, and mobility tools included.'},
    ]
  },
  premium: {
    title: 'Premium Membership', badge: 'Most Popular',
    price: { monthly: 49, annual: 470 },
    priceDisplay: { monthly: '<sup>$</sup>49<span class="per">/month</span>', annual: '<sup>$</sup>470<span class="per">/year</span>' },
    note: { monthly: '$49 enrollment fee · waived first month', annual: 'Annual billing · enrollment waived' },
    annual: { monthly: 'Pay annually: $470/yr — save $118 (20% off)', annual: '' },
    reviews: '4.9 · 84 reviews', reviewAvg: '4.9',
    img: 'images/hero-bg.jpg',
    features: [
      {icon:'🏋', title:'Everything in Classic', desc:'Full gym access, all live group classes, locker rooms, free weights, and cardio.'},
      {icon:'📺', title:'LES MILLS Virtual Studio', desc:'30+ virtual classes daily on near-cinema screens. No live instructor needed — runs on your schedule.'},
      {icon:'📱', title:'LES MILLS On Demand', desc:'700+ workout videos for your phone, tablet, or TV. New workouts added monthly.'},
      {icon:'🎟', title:'1 Monthly Guest Pass', desc:'Bring a friend or family member once per month at no extra cost.'},
      {icon:'💡', title:'Priority Class Booking', desc:'Book live classes up to 48 hours before non-members and Classic members.'},
      {icon:'📊', title:'Monthly Fitness Assessment', desc:'Monthly check-in with a staff trainer to review your goals and track progress.'},
      {icon:'💬', title:'Private Member Facebook Group', desc:'Access the exclusive Forum Fitness members community for tips, challenges, and motivation.'},
      {icon:'🏷', title:'10% Personal Training Discount', desc:'Save 10% on any personal training sessions or packages.'},
    ]
  },
  elite: {
    title: 'Elite Membership', badge: 'Elite Plan',
    price: { monthly: 89, annual: 854 },
    priceDisplay: { monthly: '<sup>$</sup>89<span class="per">/month</span>', annual: '<sup>$</sup>854<span class="per">/year</span>' },
    note: { monthly: 'Enrollment fee waived — no setup costs', annual: 'Annual billing · enrollment waived' },
    annual: { monthly: 'Pay annually: $854/yr — save $214 (20% off)', annual: '' },
    reviews: '4.9 · 47 reviews', reviewAvg: '4.9',
    img: 'images/cycling-studio.jpg',
    features: [
      {icon:'⭐', title:'Everything in Premium', desc:'Full gym, all live classes, virtual studio, LES MILLS On Demand, monthly assessment, and more.'},
      {icon:'🥊', title:'2 Personal Training Sessions/Month', desc:'Two one-on-one sessions each month with a certified personal trainer, included in your fee.'},
      {icon:'📋', title:'Personalized Workout Program', desc:'Custom training program designed specifically for your fitness goals, updated quarterly.'},
      {icon:'👥', title:'Unlimited Guest Privileges', desc:'Bring guests as often as you like — perfect for couples, families, or workout partners.'},
      {icon:'📐', title:'Quarterly Body Composition Analysis', desc:'InBody scanning for muscle mass, fat percentage, metabolic rate, and water balance.'},
      {icon:'🛒', title:'20% Retail Discount', desc:'20% off all supplements, gym gear, and merchandise in the Forum Fitness shop.'},
      {icon:'🔑', title:'VIP Locker Assignment', desc:'Your personal dedicated locker — no sharing, always available.'},
      {icon:'🎁', title:'Annual Gym Bag Gift', desc:'Premium Forum Fitness gym bag gifted annually to Elite members.'},
    ]
  }
};

let currentPlan = 'premium';
let currentBilling = 'monthly';

function loadPlan() {
  const params = new URLSearchParams(window.location.search);
  const plan = params.get('plan') || 'premium';
  currentPlan = PLANS[plan] ? plan : 'premium';
  const p = PLANS[currentPlan];

  document.getElementById('bc-plan').textContent = p.title;
  document.getElementById('detail-title').textContent = p.title;
  document.getElementById('detail-badge').textContent = p.badge;
  document.getElementById('detail-img').src = p.img;
  document.getElementById('detail-review-count').textContent = p.reviews;
  document.getElementById('review-avg').textContent = p.reviewAvg;
  document.getElementById('review-total-label').textContent = p.reviews.split('·')[1]?.trim() || '';
  document.title = p.title + ' | Forum Fitness Club';

  updateBilling('monthly');

  // Features
  const fg = document.getElementById('features-grid');
  fg.innerHTML = p.features.map(f => `
    <div class="feature-item fade-up">
      <div class="feature-icon">${f.icon}</div>
      <div class="feature-text"><h4>${f.title}</h4><p>${f.desc}</p></div>
    </div>
  `).join('');
}

function updateBilling(type) {
  currentBilling = type;
  const p = PLANS[currentPlan];
  document.getElementById('detail-price').innerHTML = p.priceDisplay[type];
  document.getElementById('detail-price-note').textContent = p.note[type];
  document.getElementById('detail-price-annual').textContent = p.annual[type];
  document.getElementById('detail-price-annual').style.display = p.annual[type] ? 'block' : 'none';
  const price = p.price[type];
  const label = type === 'annual' ? `Add to Cart — $${price}/yr` : `Add to Cart — $${price}/mo`;
  document.getElementById('add-to-cart-btn').textContent = label;
  document.getElementById('billing-select').value = type;
}

function addCurrentPlan() {
  const p = PLANS[currentPlan];
  const price = p.price[currentBilling];
  const suffix = currentBilling === 'annual' ? ' (Annual)' : '';
  Cart.add({ id: currentPlan + '-' + currentBilling, name: p.title + suffix, price });
}

function showTab(tab, btn) {
  document.querySelectorAll('.detail-tab').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.detail-tab-panel').forEach(p => p.classList.remove('show'));
  btn.classList.add('active');
  document.getElementById('tab-' + tab).classList.add('show');
}

loadPlan();
</script>
</body>
</html>
