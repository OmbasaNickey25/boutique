# Boutique — Full-Stack PHP E‑Commerce (Kenyan Market)

Plain PHP 8.x e‑commerce platform (Kenyan market focus) with MySQL 8.0, M‑Pesa Daraja (sandbox-first), admin area, and mobile‑first frontend.

## Requirements
- PHP 8.1+
- MySQL 8.0+
- Composer 2.x
- XAMPP (recommended for local dev)

## Quick start (local)
1. Clone repo
2. Install dependencies:
   ```bash
   composer install
   ```
3. Create `.env`:
   ```bash
   cp .env.example .env
   ```
4. Create database in MySQL (e.g. `boutique`)
5. Run migrations (Phase 1 will add a migration runner)
6. Point Apache DocumentRoot to `public/`

## Milestones
- **A**: Project skeleton + DB migrations + buyer/admin auth + basic layout
- **B**: Categories/products CRUD + image upload
- **C**: Cart + checkout + order creation (no M‑Pesa yet)
- **D**: M‑Pesa STK + callback + “paid” reconciliation

## Security notes
- Never commit real API keys/secrets; use `.env`.
- Validate uploads, use prepared statements, CSRF tokens, and output escaping.
