/* ===== FORUM FITNESS CLUB — SHARED JS ===== */

// ---- CART STORE ----
const Cart = {
  get() {
    try { return JSON.parse(localStorage.getItem('ff_cart') || '[]'); }
    catch(e) { return []; }
  },
  save(items) { localStorage.setItem('ff_cart', JSON.stringify(items)); },
  add(item) {
    const items = this.get();
    const idx = items.findIndex(i => i.id === item.id);
    if (idx > -1) { items[idx].qty += 1; }
    else { items.push({ ...item, qty: 1 }); }
    this.save(items);
    updateCartBadge();
    showToast(`"${item.name}" added to cart!`);
  },
  remove(id) {
    const items = this.get().filter(i => i.id !== id);
    this.save(items); updateCartBadge();
  },
  updateQty(id, qty) {
    const items = this.get();
    const idx = items.findIndex(i => i.id === id);
    if (idx > -1) { if (qty < 1) { items.splice(idx, 1); } else { items[idx].qty = qty; } }
    this.save(items); updateCartBadge();
  },
  total() {
    return this.get().reduce((s, i) => s + (i.price * i.qty), 0);
  },
  count() {
    return this.get().reduce((s, i) => s + i.qty, 0);
  },
  clear() { localStorage.removeItem('ff_cart'); updateCartBadge(); }
};

// ---- BADGE UPDATE ----
function updateCartBadge() {
  const badges = document.querySelectorAll('.cart-badge');
  const count = Cart.count();
  badges.forEach(b => { b.textContent = count; b.style.display = count > 0 ? 'flex' : 'none'; });
}

// ---- TOAST ----
function showToast(msg) {
  let t = document.getElementById('toast');
  if (!t) { t = document.createElement('div'); t.id = 'toast'; t.innerHTML = '<span class="toast-dot"></span><span class="toast-msg"></span>'; document.body.appendChild(t); }
  t.querySelector('.toast-msg').textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 3000);
}

// ---- MOBILE NAV ----
function initMobileNav() {
  const hamburger = document.querySelector('.hamburger');
  const mobileNav = document.querySelector('.mobile-nav');
  if (hamburger && mobileNav) {
    hamburger.addEventListener('click', () => {
      mobileNav.classList.toggle('open');
    });
  }
}

// ---- SCROLL ANIMATIONS ----
function initScrollFade() {
  const els = document.querySelectorAll('.fade-up, .fade-in');
  const obs = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); obs.unobserve(e.target); } });
  }, { threshold: 0.1, rootMargin: '0px 0px -30px 0px' });
  els.forEach((el, i) => {
    el.style.transitionDelay = (i % 4) * 0.08 + 's';
    obs.observe(el);
  });
}

// ---- INIT ----
document.addEventListener('DOMContentLoaded', () => {
  updateCartBadge();
  initMobileNav();
  initScrollFade();
});
