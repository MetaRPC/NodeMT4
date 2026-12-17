---
title: "Cópia de operações no MT4 com TypeScript e passo de lote"
description: "Aprenda a usar NodeMT4 com NodeCopier. Teste um multiplicador de 1,5 sem chaves e confira a abertura e o fechamento em duas contas de demonstração."
---

# Como conferir o volume de uma cópia no MT4 com TypeScript

A conta de origem abre 0,03 lote. Com um multiplicador de 1,5, a conta seguidora recebe uma solicitação de 0,045 lote. Se a corretora aceita apenas múltiplos de 0,01, esse volume fica entre dois valores válidos. Arredondar para 0,05 aumenta a exposição.

[Testar no TypeScript Playground](https://www.typescriptlang.org/play#code/PTAEFkBUBZTA5A9gEwKYGFEAcCWqBOAUCKAKoB2OyAhmgM6hqgAMANM8wIygA2iALqgB0EAK49+OLDxwBjWonygAzMABMQwgDNR5WZMTlQsgBapZAawAUAW2p1B+cDh4yAXKHKibAIwKtQB1QsZ1ccDy9fAgBKUABvQlBQHC1QKwBCAG07IKcXGQCgkPycAF0hVAA3AgBPKyMAXgA+RKTQeG8-fCEcOgBlai1UAElyQQBzAnrYgDIZz1AmllA5hYAeBtBODh3mVujY-FR+UXwjACJh+AAFUkhzgG5W2UMHQPkeVGRQTZzHUJkoAAVConkkjiczu9qJ9vgBSNJqYGBQTFMKxBqY5YAflA5z6kAAotcAPoAeQA0udQB5zugABKE9AUkkE4mPQgAX0IL3IdEQnyEfHGVlM5msyjYW2YByevP5guForMlis0Cl21lPNeAuESrFqslARl0QeQA) · [Comparar os limites da corretora](https://mrpc.pro/tools/copier-sizing?lang=pt&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_pt_sizing)

Use somente os dados fictícios. Nunca cole chaves, números de conta ou senhas no editor compartilhado. Clique em **Run** e altere o primeiro argumento de `30` para `40`.

```ts
// MT4 / NodeCopier
// Unidades de 0,001 lote. Multiplicador 3/2.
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

| Lotes na origem | Passo na seguidora | Resultado com 1,5× |
| --- | --- | --- |
| 0,03 | 0,01 | `CHECK_STEP` · 0,045 fica entre dois passos |
| 0,04 | 0,01 | `STEP_OK` · 0,06 é um múltiplo válido |
| 0,03 | 0 | `INPUT` · confira a especificação do ativo |

O exemplo usa milésimos de lote, inteiros positivos até um milhão e uma escala que começa em zero. O cálculo usa a fração 3/2 para verificar a divisibilidade antes de arredondar. O código não acessa contas nem envia ordens. Verifique também o ativo na conta seguidora, o tamanho do contrato, os volumes mínimo e máximo e a margem disponível.

## Qual SDK usar em cada etapa

`NodeMT4` consulta uma conta MT4 em `mt4.mrpc.pro:443`. [`NodeCopier`](https://github.com/MetaRPC/NodeCopier) configura a cópia entre contas em `copy.mrpc.pro:443`. Ambos usam gRPC com TLS. O copiador envia a chave do proprietário nos metadados `ApiKey` e no campo `user_key`. Não use `TRIAL` para iniciar a cópia.

Depois de `ConnectEx`, consulte o identificador da sessão em `master.account().id`. Para reutilizar a sessão, informe o GUID da mesma conta em `id`. O número da conta na corretora e o identificador da cópia têm outras funções.

## Como confirmar a cópia na demonstração

1. Use duas contas de demonstração distintas. Confira o mapeamento de símbolos e o passo de volume no [explorador do MT4](https://mrpc.pro/explorer/mt4-client?lang=pt&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_pt_explorer).
2. Para reproduzir o cálculo, use `LotMultiplier` com valor 1,5. Com `FixedLot`, o lote é fixo. Uma resposta de sucesso ao iniciar a cópia confirma apenas a configuração.
3. Confira a abertura e o fechamento na conta seguidora e examine o registro do copiador. Se faltar uma operação, verifique a resposta da corretora antes de repetir a ordem. [Ver diagnóstico](https://mrpc.pro/tutorials/console/copier-troubleshooting?lang=pt&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_pt_video).
4. Verifique se há posições abertas, encerre o teste, pare a cópia e desconecte os terminais de demonstração. Os terminais e o copiador são cobrados separadamente. [Consultar preços](https://mrpc.pro/?lang=pt&utm_source=github&utm_medium=referral&utm_campaign=copier_step_check&utm_content=nodemt4_pt_price#pricing).

[Exemplo de conexão em inglês](https://github.com/MetaRPC/NodeMT4/blob/main/docs/All_Guides/SDK_Ecosystem.md#end-to-end-run-a-strategy-on-the-master-replicate-to-a-follower)
