# 📊 Dashboard de Gastos — Recursos Humanos Enero-Agosto 2024

Dashboard ejecutivo desarrollado en Power BI para el análisis y control de gastos del área de Recursos Humanos. Permite visualizar la ejecución presupuestaria, identificar categorías con mayor gasto y monitorear la evolución mensual, semestral y trimestral.

---

## 📌 Descripción

Este dashboard simula el panel de control que usaría un gerente de RRHH o analista financiero para monitorear el cumplimiento del presupuesto en tiempo real. Cubre el período Enero–Agosto 2024 con un presupuesto total de RD$621,000.

---

## 🗂️ Estructura del proyecto

```
powerbi-gastos-rrhh/
│
├── dashboard_gastos_rrhh.pbix   # Archivo Power BI principal
└── README.md
```

---

## 🛠️ Tecnologías utilizadas

- **Power BI Desktop**
- **DAX** — medidas y KPIs calculados
- **Power Query** — transformación de datos

---

## 📐 Contenido del Dashboard

| Visual | Descripción |
|---|---|
| Medidor (Gauge) | Total gastado vs presupuesto total |
| Tarjeta KPI | % de Gasto (76.6%) |
| Tarjeta KPI | Saldo disponible (145,350) |
| Tarjeta KPI | Total Presupuesto (621,000) |
| Gráfico de barras | Total gastado por categoría |
| Gráfico de líneas | Evolución mensual del gasto (Ene–Ago) |
| Gráfico de dona | Gasto por semestre (Sem 1 vs Sem 2) |
| Gráfico de columnas | Gasto por trimestre (T1, T2, T3) |
| Tabla detallada | Presupuesto, gasto, saldo y % por categoría |

---

## 📊 KPIs principales

| Indicador | Valor |
|---|---|
| Total Presupuesto | RD$ 621,000 |
| Total Gastado | RD$ 475,650 |
| Saldo Disponible | RD$ 145,350 |
| % de Ejecución | 76.6% |

---

## 📋 Categorías analizadas

| Categoría | Presupuesto | Gastado | % Ejecución |
|---|---|---|---|
| Sueldo Base | 350,000 | 273,419 | 78.1% |
| Pago de Incentivos | 75,000 | 60,467 | 80.6% |
| Gastos de Representación | 48,000 | 45,347 | 94.5% 🔴 |
| Vacaciones | 35,000 | 25,275 | 72.2% |
| Hora Extras | 35,000 | 23,763 | 67.9% |
| Gastos de Selección | 29,000 | 20,467 | 70.6% |
| Capacitación | 25,000 | 14,067 | 56.3% |
| Seguro | 12,000 | 6,483 | 54.0% |
| Materiales de Oficina | 7,000 | 3,851 | 55.0% |
| Gastos de Transporte | 5,000 | 2,511 | 50.2% |

---

## 🚀 Cómo usar este proyecto

1. Clona el repositorio:
   ```bash
   git clone https://github.com/ingmartinez031/powerbi-gastos-rrhh.git
   ```
2. Abre **Power BI Desktop**
3. Abre el archivo `dashboard_gastos_rrhh.pbix`
4. Explora los visuales y filtros interactivos

---

## 💡 Habilidades demostradas

- Diseño de dashboards ejecutivos en Power BI
- Creación de medidas DAX para KPIs presupuestarios
- Análisis de ejecución presupuestaria por categoría
- Visualización de tendencias temporales (mensual, semestral, trimestral)
- Identificación de categorías en riesgo de sobreejecutar

---

## 👤 Autor

**Richard Antonio Martinez Alvarez**

📧 Ingmartinez0311@gmail.com

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Richard%20Martinez-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/ing-martinez-057b6b181/)

[![GitHub](https://img.shields.io/badge/GitHub-ingmartinez031-black?style=for-the-badge&logo=github)](https://github.com/ingmartinez031)

[![Portafolio](https://img.shields.io/badge/Portafolio-ingmartinez031-00B4D8?style=for-the-badge&logo=googlechrome)](https://ingmartinez031.github.io/portafolio-web/)
