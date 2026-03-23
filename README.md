### Fase A: visibilidad de coste (Inform)

```bash
# Coste diario del último mes (amortized)
aws ce get-cost-and-usage \
	--time-period Start=2026-02-01,End=2026-03-01 \
	--granularity DAILY \
	--metrics AmortizedCost
```

```bash
# Coste agrupado por servicio
aws ce get-cost-and-usage \
	--time-period Start=2026-02-01,End=2026-03-01 \
	--granularity MONTHLY \
	--metrics AmortizedCost \
	--group-by Type=DIMENSION,Key=SERVICE
```

Resultado esperado en directo:
- top 3 servicios por coste mensual
- tendencia de subida/bajada

### Fase B: cobertura de tags

```bash
# Recursos y tags (muestra inicial)
aws resourcegroupstaggingapi get-resources \
	--resources-per-page 100
```

Checklist de validación:
- ¿están `owner`, `service` y `env` en la mayoría de recursos?
- ¿qué recursos en prod no tienen `owner`?

### Fase C: presupuesto y alertas (Guardrails)

```bash
# Obtener account id para Budget
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
echo "$ACCOUNT_ID"
```

```bash
# Crear budget mensual de ejemplo (JSON inline en archivo temporal)
cat > budget-finops-dev.json << 'EOF'
{
	"BudgetName": "finops-dev-monthly",
	"BudgetLimit": {
		"Amount": "300",
		"Unit": "USD"
	},
	"TimeUnit": "MONTHLY",
	"BudgetType": "COST",
	"CostFilters": {
		"TagKeyValue": ["env$dev"]
	}
}
EOF

aws budgets create-budget \
	--account-id "$ACCOUNT_ID" \
	--budget file://budget-finops-dev.json
```

```bash
# Crear notificación al 80% y 100%
cat > budget-notification-80.json << 'EOF'
{
	"NotificationType": "ACTUAL",
	"ComparisonOperator": "GREATER_THAN",
	"Threshold": 80,
	"ThresholdType": "PERCENTAGE"
}
EOF

cat > budget-notification-100.json << 'EOF'
{
	"NotificationType": "ACTUAL",
	"ComparisonOperator": "GREATER_THAN",
	"Threshold": 100,
	"ThresholdType": "PERCENTAGE"
}
EOF

cat > budget-subscribers.json << 'EOF'
[
	{
		"SubscriptionType": "EMAIL",
		"Address": "finops-team@example.com"
	}
]
EOF

aws budgets create-notification \
	--account-id "$ACCOUNT_ID" \
	--budget-name finops-dev-monthly \
	--notification file://budget-notification-80.json \
	--subscribers file://budget-subscribers.json

aws budgets create-notification \
	--account-id "$ACCOUNT_ID" \
	--budget-name finops-dev-monthly \
	--notification file://budget-notification-100.json \
	--subscribers file://budget-subscribers.json
```
