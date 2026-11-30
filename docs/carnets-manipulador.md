Alerta de carnet de manipulador de alimentos en el panel HRnini. Última actualización: 30/11/2026.

# Carnet de manipulador de alimentos

## Qué muestra
- **Inicio → Para hoy:** tarjeta "personas sin carnet de manipulador de alimentos (curso pendiente)". Cada supervisor ve solo su sector; el administrador ve todo. La lista marca en rojo a quienes ingresaron hace menos de 30 días.
- **Ficha 360:** "Carnet de manipulador N° …" o "Sin carnet de manipulador (curso pendiente)".
- Solo cuentan los sectores con **Sí** en la hoja CarnetsAlcance. "A confirmar" (Carnicería) y "Pendiente" (Moreno) no generan alerta.
- La alerta se cierra cuando RRHH carga el carnet en la hoja Carnets. El supervisor no puede marcarla.

## Hojas de Base Nini
- **Carnets:** Legajo, N° carnet, Vencimiento, Archivo. Sin DNI. Si una persona tiene dos carnets, el panel toma el que vence más tarde.
- **CarnetsAlcance:** Sede, Sector, Requiere carnet (Sí / No / A confirmar / Pendiente).
- Las dos salen del control `Controles mensuales/Carnets manipulador/Control carnets manipulador.xlsx` (carpeta RRHH-Nini). Para actualizar, pedirle a Claude que corra el script del control y vuelva a cargar la hoja Carnets.

## Activarlo
1. Base Nini → Extensiones → Apps Script → archivo `Seguridad`: reemplazar todo por el contenido de `apps-script/Seguridad.gs` de este repo (solo se agregan las hojas Carnets y CarnetsAlcance a la lista de hojas permitidas).
2. Implementar → Gestionar implementaciones → la del panel (`...6sKeQF4vGg/exec`) → lápiz → Nueva versión → Implementar.
3. Avisarle a Claude para pasar la rama `carnets-manipulador` a `main`.

Si el panel se publica antes del paso 2, no se rompe: la tarjeta simplemente no aparece y el administrador ve un aviso.
