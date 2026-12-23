:root {
    --bg-void: #090c12;
    --bg-slate: #1c2432;
    --card-glass: rgba(18, 24, 36, 0.86);
    --gold: #e09a2b;
    --gold-bright: #ffb845;
    --gold-glow: rgba(224, 154, 43, 0.55);
    --text-main: #f4f7fb;
    --text-muted: #a3b0c4;
    --border-glow: rgba(224, 154, 43, 0.42);
}

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Plus Jakarta Sans', sans-serif;
    background-color: var(--bg-void);
    color: var(--text-main);
    min-height: 100vh;
    overflow-x: hidden;
    position: relative;
}

/* Neon radial backdrop */
.ambient-bg {
    position: fixed;
    inset: 0;
    z-index: -1;
    background:
        radial-gradient(circle at 50% 18%, rgba(224, 154, 43, 0.26), transparent 42%),
        radial-gradient(circle at 15% 75%, rgba(36, 52, 78, 0.55), transparent 48%),
        radial-gradient(circle at 88% 82%, rgba(224, 154, 43, 0.14), transparent 45%),
        linear-gradient(180deg, #0b0f17 0%, #141b28 55%, #090c12 100%);
}

.page-wrapper {
    width: 100%;
    max-width: 480px;
    margin: 0 auto;
    padding: 36px 16px 48px;
}

.profile-card {
    background: var(--card-glass);
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 28px;
    padding: 34px 20px 26px;
    box-shadow:
        0 24px 60px rgba(0, 0, 0, 0.65),
        0 0 36px rgba(224, 154, 43, 0.12);
    backdrop-filter: blur(12px);
    text-align: center;
}

/* Glowing circular avatar ring */
.avatar-ring {
    width: 184px;
    height: 184px;
    margin: 0 auto 24px;
    border-radius: 50%;
    padding: 7px;
    background: conic-gradient(
        from 140deg,
        var(--gold-bright),
        rgba(224, 154, 43, 0.25),
        var(--gold),
        rgba(224, 154, 43, 0.2),
        var(--gold-bright)
    );
    box-shadow:
        0 0 28px var(--gold-glow),
        0 0 65px rgba(224, 154, 43, 0.28),
        inset 0 0 18px rgba(0, 0, 0, 0.7);
}

.avatar-inner {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    background: var(--bg-slate);
    border: 4px solid #0d121b;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
}

.avatar-inner img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}

/* Typography */
.brand-title {
    font-family: 'Orbitron', sans-serif;
    font-size: 1.55rem;
    font-weight: 800;
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 6px;
}

.brand-title span {
    color: var(--gold-bright);
    text-shadow: 0 0 16px rgba(255, 184, 69, 0.45);
}

.owner-name {
    font-size: 1.15rem;
    font-weight: 700;
    color: #e6ecf5;
    margin-bottom: 10px;
}

.tagline {
    font-size: 0.78rem;
    font-weight: 700;
    letter-spacing: 3px;
    color: var(--gold);
    margin-bottom: 10px;
}

.bio {
    font-size: 0.88rem;
    color: var(--text-muted);
    line-height: 1.5;
    max-width: 360px;
    margin: 0 auto 26px;
}

/* Link buttons */
.links-stack {
    display: flex;
    flex-direction: column;
    gap: 14px;
}

.link-item {
    display: flex;
    align-items: center;
    gap: 14px;
    text-decoration: none;
    color: var(--text-main);
    background: linear-gradient(145deg, rgba(31, 40, 56, 0.92), rgba(15, 20, 30, 0.96));
    border: 1.5px solid var(--border-glow);
    border-radius: 18px;
    padding: 13px 16px;
    box-shadow:
        0 0 16px rgba(224, 154, 43, 0.14),
        inset 0 0 12px rgba(224, 154, 43, 0.06);
    transition: transform 0.22s ease, border-color 0.22s ease, box-shadow 0.22s ease;
}

.link-item:hover {
    transform: translateY(-2px);
    border-color: var(--gold-bright);
    box-shadow:
        0 0 24px rgba(255, 184, 69, 0.34),
        inset 0 0 14px rgba(255, 184, 69, 0.12);
}

.icon-badge {
    width: 50px;
    height: 50px;
    border-radius: 13px;
    display: grid;
    place-items: center;
    font-family: 'Orbitron', sans-serif;
    font-size: 0.85rem;
    font-weight: 800;
    flex-shrink: 0;
    color: #0b0f17;
}

.badge-gold {
    background: linear-gradient(135deg, #ffd178, #d99126);
}

.badge-navy {
    background: linear-gradient(135deg, #4b658d, #233044);
    color: #ffffff;
    border: 1px solid rgba(255, 184, 69, 0.45);
}

.badge-amber {
    background: linear-gradient(135deg, #f59e0b, #b45309);
}

.link-text {
    display: flex;
    flex-direction: column;
    text-align: left;
    flex: 1;
}

.link-text strong {
    font-size: 1.05rem;
    font-weight: 800;
    line-height: 1.2;
}

.link-text small {
    font-size: 0.82rem;
    color: var(--text-muted);
    margin-top: 2px;
}

.chevron {
    font-size: 1.6rem;
    color: var(--gold-bright);
    line-height: 1;
}

.card-footer {
    margin-top: 28px;
    font-size: 0.72rem;
    letter-spacing: 1.4px;
    color: var(--text-muted);
}
