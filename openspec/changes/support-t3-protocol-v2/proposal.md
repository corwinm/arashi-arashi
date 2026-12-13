## Why

[Issue #402](https://github.com/corwinm/arashi-arashi/issues/402) blocks native handoff with T3 Code 0.1.15. Protocol 2 removed the legacy snapshot and dispatch routes.

## What Changes

- Bind discovery, doctor, create, switch and receipt recovery to protocol 2 on matching stable releases >=0.1.15.
- Add exact-project launch and message evidence for protocol 2 and retire protocol 1 transport.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `t3-code-workspace-handoff` supports only protocol 2.

## Impact

Arashi CLI transport, fixtures, workflow docs and skill references change. Existing command syntax, JSON structure, permission defaults and receipt storage remain compatible. Broader lifecycle work stays in #393.
