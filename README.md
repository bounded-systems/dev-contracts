# dev-contracts

A small Deno package of [Zod](https://zod.dev) schemas, published to JSR as `@bounded-systems/dev-contracts`.

## Install

```sh
deno add jsr:@bounded-systems/dev-contracts
```

## Use

```ts
import { ContractSchema } from "@bounded-systems/dev-contracts";

const result = ContractSchema.safeParse(input);
```

## Schemas

- `RefSchema`
- `TaskDefinitionSchema`
- `ContractEntrySchema`
- `ContractSchema`
- `LockfileSchema`
- `TokenPrimitiveSchema`
- `ResolvedTokenSchema`
- `ResolvedTokenCollectionSchema`

## Test

```sh
deno task test
```

## Licence

[MIT](./LICENSE)
