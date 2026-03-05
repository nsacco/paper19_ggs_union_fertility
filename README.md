# Conjugal Dynamics and the Onset of Reproductive Life in Buenos Aires, Montevideo, and the Rest of Uruguay

A comparative analysis using the Generations and Gender Survey (GGS-II).

**Authors**: Victor Leocádio, Ignacio Pardo, Gabriela Pedetti, Nicolás Sacco, Ana Paula Verona

## Reproducción

### Requisitos

- R (≥ 4.3)
- Quarto (≥ 1.4)

### Pasos

1. Clonar este repositorio:

```bash
git clone https://github.com/nsacco/paper19_ggs_union_fertility.git
cd paper19_ggs_union_fertility
```

2. Restaurar las dependencias de R:

```r
renv::restore()
```

3. Renderizar el paper:

```bash
quarto render index.qmd --to pdf
```

### Estructura

| Archivo | Descripción |
|---------|-------------|
| `index.qmd` | Código fuente del paper (texto + código R inline) |
| `data/` | Datos procesados necesarios para el análisis |
| `references.bib` | Bibliografía |
| `renv.lock` | Versiones exactas de paquetes R |

### Datos

Los datos provienen de la Wave 1 del Generations and Gender Survey (GGS-II) para Buenos Aires (Argentina) y Uruguay. Los archivos `.rds` en `data/` contienen los datasets procesados:

- `ggs_analytic.rds` — Dataset analítico principal (9,486 respondentes)
- `ggs_proportions.rds` — Proporciones pre-calculadas para figuras

### Licencia

El código está disponible bajo licencia MIT. Los datos del GGS-II están sujetos a las condiciones de uso del programa GGS.
