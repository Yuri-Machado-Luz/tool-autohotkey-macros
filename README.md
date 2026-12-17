# Macros em AutoHotkey

Scripts de AutoHotkey que uso no meu dia a dia no Windows. São feitos para o meu uso pessoal, então leia antes de rodar e ajuste ao seu teclado.

Requer Windows 10 ou superior e [AutoHotkey 2.0.18+](https://www.autohotkey.com/download/). A [documentação oficial](https://www.autohotkey.com/docs/v2/) explica como os scripts funcionam.

## Scripts

### [Hotkey Combo Maker](./scripts/hotkey-combo-maker/)

Cria atalhos extras sem precisar de um teclado com teclas macro. Shift duas vezes abre o combo, Space/Ctrl/Alt acumulam modificadores e uma letra envia F13 a F23 com os modificadores escolhidos.

- `hotkey-combo-maker.ahk` — versão de uso
- `hotkey-combo-maker-documented.ahk` — o mesmo script, comentado linha a linha e com beeps de feedback

[Como funciona e como personalizar](./scripts/hotkey-combo-maker/README.md)

## Playground

[`playground/`](./playground/) guarda testes e ideias em andamento. Não é para uso direto: pode estar incompleto e muda sem aviso.

## Estrutura

```text
scripts/     scripts prontos para usar, um por pasta
playground/  experimentos e protótipos
```

## Licença

[MIT](./LICENSE)
