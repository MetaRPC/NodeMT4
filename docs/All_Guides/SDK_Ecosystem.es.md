---
title: "Copiar operaciones de MT4 con TypeScript y validar el paso de lotes"
description: "Aprende a usar NodeMT4 con NodeCopier. Prueba un multiplicador de 1,5 sin claves y verifica la apertura y el cierre en dos cuentas demo."
---

# Cómo comprobar el volumen de una copia de MT4 con TypeScript

La cuenta de origen abre 0,03 lotes. Con un multiplicador de 1,5, la cuenta seguidora recibe una solicitud de 0,045 lotes. Si el bróker solo admite múltiplos de 0,01, el volumen queda entre dos valores válidos. Redondear a 0,05 aumenta la exposición.

[Probar el ejemplo en TypeScript Playground](https://www.typescriptlang.org/play#code/PTAEFkBUBZTA5A9gEwKYGFEAcCWqBOAUCKAKoB2OyAhmgM6hqgAMANM8wIygA2iALqjoA6CAFce-HFh44AxrUT5QAZmAAmYYQBmY8nKmJyoOQAtUcgNYAKALbU6g-OBw9ZALlDkxtgEYFWUEdULBc3HE9vPwIASlAAb0JQUBxtUGsAQgBte2DnV1lA4NCCnABdYVQANwIAT2tjAF4APiTk0Hgff3xhHDoAZWptVABJckEAcwIGuIAyWa9QZpZQecWAHkbQTg5d5jaYuPxUfjF8YwAiEfgABVJIC4BuNrkjRyCFHlRkUC3cpzCslAACpVM9ksdTucPtQvj8AKTpdQgoKCErhOKNLErAD8oAu-UgAFEbgB9ADyAGkLqBPBd0AAJInoSmkwkkp6EAC+hFe5DoiC+wj4E2sZgsNhUbG2zEOzz5AqFIrF5is1mg0p2ct5b0FqGFiFF4rVUsCspijyAA) · [Comparar los límites del bróker](https://mrpc.pro/tools/copier-sizing?lang=es&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_es_sizing)

Usa solo los datos ficticios. No pegues claves, números de cuenta ni contraseñas en un editor compartido. Pulsa **Run** y cambia el primer argumento de `30` a `40`.

```ts
// MT4 / NodeCopier
// Unidades de 0,001 lotes. Multiplicador 3/2.
function check(masterMilli: number, stepMilli: number) {
  if (![masterMilli, stepMilli].every(n =>
    Number.isSafeInteger(n) && n > 0 && n <= 1000000
  )) return "INPUT";
  const scaled = masterMilli * 3;
  return scaled % (2 * stepMilli) === 0 ? "STEP_OK" : "CHECK_STEP";
}
console.log(check(30, 10));
console.log(check(40, 10));
console.log(check(30, 0));
```

| Lotes de origen | Paso del seguidor | Resultado con 1,5× |
| --- | --- | --- |
| 0,03 | 0,01 | `CHECK_STEP` · 0,045 queda entre dos pasos |
| 0,04 | 0,01 | `STEP_OK` · 0,06 es un múltiplo válido |
| 0,03 | 0 | `INPUT` · revisa la ficha del símbolo |

El ejemplo usa milésimas de lote, enteros positivos de hasta un millón y una escala que parte de cero. Comprueba la divisibilidad con la fracción 3/2 antes de redondear. No se conecta a ninguna cuenta ni envía órdenes. Comprueba también el símbolo del seguidor, el tamaño del contrato, el mínimo, el máximo y el margen disponible.

## Qué SDK usar en cada cuenta

`NodeMT4` consulta una cuenta de MT4 en `mt4.mrpc.pro:443`. [`NodeCopier`](https://github.com/MetaRPC/NodeCopier) configura la copia entre cuentas en `copy.mrpc.pro:443`. Ambos usan gRPC con TLS. En el copiador, la clave del propietario se envía en los metadatos `ApiKey` y en `user_key`. No uses `TRIAL` para iniciar una copia.

Tras `ConnectEx`, lee el identificador de sesión en `master.account().id`. Si reutilizas la sesión, pasa el GUID de esa misma cuenta en `id`. No lo confundas con el número de acceso del bróker ni con el identificador de la copia.

## Cómo verificar una copia en demo

1. Usa dos cuentas demo distintas. Confirma la correspondencia de los símbolos y el paso de volumen en el [explorador de MT4](https://mrpc.pro/explorer/mt4-client?lang=es&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_es_explorer).
2. Para reproducir el cálculo, elige `LotMultiplier` con valor 1,5. Con `FixedLot` el volumen es fijo. Una respuesta correcta al iniciar la copia solo confirma la configuración.
3. Comprueba la apertura y el cierre en la cuenta seguidora y revisa el registro del copiador. Si falta una operación, comprueba el rechazo del bróker antes de repetirla. [Ver el diagnóstico](https://mrpc.pro/tutorials/console/copier-troubleshooting?lang=es&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_es_video).
4. Comprueba que no queden posiciones abiertas, detén la copia y desconecta los terminales de prueba. Los terminales y el copiador se facturan por separado. [Consultar precios](https://mrpc.pro/?lang=es&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_es_price#pricing).

[Ejemplo de conexión en inglés](https://github.com/MetaRPC/NodeMT4/blob/main/docs/All_Guides/SDK_Ecosystem.md#end-to-end-run-a-strategy-on-the-master-replicate-to-a-follower)
