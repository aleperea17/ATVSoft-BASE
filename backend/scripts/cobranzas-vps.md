# Cobranzas v1 — comandos VPS

Respaldo ya hecho: `/opt/atv-lorena/backup-pre-cobranzas-2026-08-19.sql`

Si pasaron días, rehacer:

```bash
cd /opt/atv-lorena && docker compose exec -T postgres pg_dump -U atv_lorena atv_lorena > backup-pre-cobranzas-$(date +%F).sql
```

El backend **no monta el código del host** (solo `media`). Tras `git pull` hay que rebuild:

```bash
cd /opt/atv-lorena
docker compose build backend frontend
docker compose up -d backend frontend
```

## 1. Esquema

Al levantar el backend, `init_db()` aplica columnas/tabla (idempotente). También se puede correr el SQL a mano:

```bash
cd /opt/atv-lorena
docker compose exec -T postgres psql -U atv_lorena -d atv_lorena -f /app/scripts/cobranzas_schema.sql
```

Si `/app/scripts` no está en el contenedor de Postgres (no lo está: el SQL vive en la imagen **backend**), copiar desde el host:

```bash
cd /opt/atv-lorena
docker compose exec -T postgres psql -U atv_lorena -d atv_lorena < backend/scripts/cobranzas_schema.sql
```

## 2. Dry-run de acumulados 🛑 PARAR AQUÍ

Después del rebuild:

```bash
cd /opt/atv-lorena
docker compose exec backend python scripts/migrate_lead_payments.py --dry-run
```

Tiene que listar **21** `lead_payment`, `member_id` en todos, **1 vencimiento** (Carlos Zambrano → 2026-09-08), el cobro de agosto de Carlos **omitido** (ya está en `lead.pago`), proyección **76 / 15200.00 / 17300.00**, y **OK: la proyección conserva pagado y adeudado actuales**.

Un segundo `--apply` no pisa `precio_contrato` ni `proximo_vencimiento` ya cargados.

**No correr `--apply` hasta revisar ese reporte.**

## 3. Aplicar (después del OK)

```bash
docker compose exec backend python scripts/migrate_lead_payments.py --apply
```

## 4. Verificación SQL

```bash
docker compose exec -T postgres psql -U atv_lorena -d atv_lorena -c "
SELECT COUNT(*) AS leads,
  ROUND(SUM(COALESCE(pago,0))::numeric,2) AS total_pagado,
  ROUND(SUM(COALESCE(debe,0))::numeric,2) AS total_adeudado
FROM lead WHERE user_id = 1;
-- esperado: 76 / 15200.00 / 17300.00
"

docker compose exec -T postgres psql -U atv_lorena -d atv_lorena -c "
SELECT nombre, pago, debe, proximo_vencimiento
FROM lead WHERE user_id = 1 AND nombre ILIKE '%zambrano%';
-- esperado: 750 / 750 / 2026-09-08
"

docker compose exec -T postgres psql -U atv_lorena -d atv_lorena -c "
SELECT COUNT(*) FROM lead_payment WHERE user_id = 1;
-- esperado: 21 (no 22 — el seguimiento de agosto de Carlos no se duplica)
"

docker compose exec -T postgres psql -U atv_lorena -d atv_lorena -c "
SELECT COUNT(*) FROM lead_payment WHERE member_id IS NULL;
-- esperado: 0
"

docker compose exec -T postgres psql -U atv_lorena -d atv_lorena -c "
SELECT COUNT(*) FROM lead l
WHERE l.user_id = 1
  AND COALESCE(l.pago,0) <> (
    SELECT COALESCE(SUM(p.monto),0) FROM lead_payment p WHERE p.lead_id = l.id
  );
-- esperado: 0
"

docker compose exec -T postgres psql -U atv_lorena -d atv_lorena -c "
SELECT COUNT(*) FROM lead
WHERE user_id = 1
  AND (COALESCE(pago,0) > 0 OR COALESCE(debe,0) > 0)
  AND precio_contrato IS NULL;
-- esperado: 0
"

docker compose exec -T postgres psql -U atv_lorena -d atv_lorena -c "
SELECT COUNT(*) FROM lead
WHERE user_id = 1
  AND precio_contrato IS NOT NULL
  AND ROUND(precio_contrato::numeric,2)
      <> ROUND((COALESCE(pago,0) + COALESCE(debe,0))::numeric,2);
-- esperado: 0
"
```
