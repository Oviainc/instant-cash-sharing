![Compartir dinero al instante](docs/banner.svg)

# Compartir dinero al instante: prototipo CashLink

[English](README.md) / [Français](README.fr.md) / Español

Enviar dinero a cualquier persona, en cualquier dispositivo: la persona destinataria recibe un **enlace y un código corto**, elige **efectivo en un punto de cobro** o **una billetera**, y cobra. Sin cuenta destinataria, sin inicio de sesión, sin aplicación que instalar.

## El mínimo legal, dicho con claridad

«Sin verificación de identidad, en ninguna parte, nunca» no se puede construir: el derecho contra el lavado de dinero (FINTRAC en Canadá, FinCEN en Estados Unidos, equivalentes en otros lugares) obliga al operador a identificar a las personas remitentes, y a los puntos de cobro en efectivo a comprobar el documento de la persona destinataria frente a la transferencia. Todo servicio que promete cero documentos es ilegal o no mueve dinero de verdad.

Lo que **sí** se puede construir, y lo que este prototipo construye, es la forma legal más ligera:

- **Lado destinatario:** solo enlace y código. El único momento de identidad ocurre en el cobro: documento mostrado una vez en el punto de cobro, o la comprobación propia del proveedor de la billetera. Nunca se crea una cuenta para la persona destinataria.
- **Lado remitente, envío como invitado:** sin cuenta, sin contraseña y sin inicio de sesión tampoco. El operador verifica la identidad de la persona remitente en cada envío (una referencia de verificación, nunca los datos brutos del documento) y controla a ambas partes. La ausencia de inicio de sesión es la elección de producto; la verificación de identidad es la ley en cada corredor: ver [LEGAL.md](LEGAL.md).
- **Tope por transferencia inferior a 1 000 CAD**, aplicado en el código como límite de producto contra el fraude y el riesgo. La identidad de la persona remitente se verifica en cada importe, así que el tope nunca es un mecanismo para evitar un umbral; dividir un envío para esquivar un tope o un control es fraccionamiento, y el núcleo rechaza por diseño los envíos por encima del tope.
- **Una sola reclamación.** Los códigos se guardan con hash y se muestran una vez en la creación. Las transferencias caducan a las 72 horas.

## Cómo funciona «al instante» en realidad

Al instante no es un eslogan: son tres mecanismos, y el diseño lleva los tres.

1. **Fondo de pago prefinanciado.** El operador mantiene fondos preposicionados con la red de pago. Cuando una transferencia se libera, el lado de pago paga de inmediato desde ese fondo en lugar de esperar a que el dinero de la persona remitente se liquide. Así funciona de verdad todo servicio instantáneo: la velocidad se compra con fondo preposicionado.
2. **Pago remitente instantáneo.** La persona remitente paga con tarjeta (autorizada en segundos) o con pago bancario instantáneo cuando está disponible. Los rieles de pago lentos hacen transferencias lentas: la página de envío ofrece primero los rieles instantáneos.
3. **Control automatizado en segundos.** La referencia de verificación de identidad y los controles de sanciones y fraude se ejecutan automáticamente en la liberación. Una transferencia limpia se libera al momento; solo un resultado de control espera revisión humana.

**Resultado, por método de cobro (objetivos de diseño, presentados como objetivos):**
- **Billetera:** usable en el momento en que la reclamación se completa, en segundos.
- **Cobro en efectivo:** pagable en el punto de cobro a los pocos minutos del envío; la persona destinataria entra con el código y su documento y sale con el efectivo.

**Dónde «al instante» se frena con honestidad:** la verificación de identidad única de una primera persona remitente (minutos, una vez), un resultado de control que necesita revisión humana, y un punto de cobro cerrado por la noche. Nada de esto se oculta a la persona remitente: la página de envío muestra la disponibilidad esperada antes del pago.

## Qué contiene el prototipo

- `cashlink/core.py`: la máquina de estados de la transferencia (creada, reclamable, reclamada / caducada / cancelada), la aplicación del tope, los códigos de reclamación con hash, el almacén en archivo JSON
- `cashlink/__main__.py`: demostración en línea de comandos del recorrido completo
- `tests/`: rechazo por encima del tope, rechazo de código erróneo, rechazo de doble reclamación, código nunca guardado en claro, recorrido de reclamación completo

```bash
python -m cashlink create --sender "Sender" --recipient "Receiver" \
    --amount 250 --method cash_pickup --sender-id-ref IDV-001
python -m cashlink claim --id CL-XXXXXXXX --code XXXXXXXXXX \
    --payout-ref "Pickup point 4421, ID shown"
python -m pytest tests/ -q   # 5 passed
```

## Estado y decisión abierta

Prototipo local solamente: **no se mueve dinero real y no hay ningún proveedor conectado.** La decisión de ruta sigue abierta, exactamente como quedó registrada: **red asociada** (redes de cobro con licencia existentes, lanzamiento más rápido) frente a **licencia propia de empresa de servicios monetarios y tarjeta prepago propia** (más control, mucho más pesado). Nada se lanza hasta que esa decisión se tome y una ruta con licencia lleve las transferencias.

Parte del trabajo de pagos de OVIA.

Bajo la licencia Apache License 2.0.
