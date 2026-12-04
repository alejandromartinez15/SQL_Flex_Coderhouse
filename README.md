# Base de datos de RR.HH. · SQL

![MySQL](https://img.shields.io/badge/MySQL-0E2A45?style=flat-square&logo=mysql&logoColor=white)
![Objetos](https://img.shields.io/badge/Vistas%20%C2%B7%20Funciones%20%C2%B7%20SP%20%C2%B7%20Triggers-173F66?style=flat-square)
![Coderhouse](https://img.shields.io/badge/Coderhouse-SQL%202024-4FA3E3?style=flat-square)

Proyecto final del curso de **SQL** de Coderhouse (2024). Es una base de datos de gestión de personal: empleados, puestos, departamentos y ubicaciones, con el historial de puestos y de pagos de cada empleado.

## Modelo

`PAIS` → `PROVINCIA` → `DIRECCIONES` ← `DEPARTAMENTOS` ← `EMPLEADOS` → `EMPLEOS`, más `HISTORIAL_EMPLEOS`, `TIPOS_PAGOS` y `HISTORIAL_PAGOS`.

## Objetos

| Tipo | Nombre | Para qué |
|---|---|---|
| Vista | `V_EMPLEADOS_ACTIVOS` | Dotación vigente |
| Vista | `V_ALTAS_ULTIMOS_MESES` / `V_BAJAS_CAMBIOS_ULTIMOS_MESES` | Altas, bajas y cambios recientes |
| Vista | `V_EMPLEADOS_ACTIVOS_POR_DEPARTAMENTO` / `..._POR_DEPARTAMENTO_UBICACION` | Dotación por área y ubicación |
| Función | `duracion_promedio_empleo_departamento` | Antigüedad promedio por departamento y puesto |
| Función | `calcular_salario_total_departamento` | Masa salarial por departamento |
| Procedimiento | `obtener_empleados_por_direccion` | Empleados y contacto según la dirección |
| Procedimiento | `insertar_empleado` | Alta de empleados |
| Procedimiento | `contar_empleados_por_direccion` | Empleados por departamento en una dirección |
| Trigger | `after_insert_empleados` | Auditoría de altas |
| Trigger | `before_delete_departamentos` | Impide borrar un departamento con empleados |

## Cómo correrlo

Ejecutar los scripts en este orden sobre MySQL:

1. `Martinez-Script_DDL.sql`: crea la base `db_sql_Martinez` y las tablas.
2. `Martinez-Script_SQL_Insert.sql`: carga datos de ejemplo.
3. `Martinez-Script_SQL_Objects.sql`: crea vistas, funciones, procedimientos y triggers.
4. `Martinez-Script_SQL_Ejemplos.sql`: consultas de prueba.

El documento `Martinez-ScriptSQL.docx` explica el proyecto completo.
