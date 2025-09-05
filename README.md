<<<<<<< HEAD
# Climate Alert - Jest + CI

Projeto mínimo para praticar testes com Jest e integração no GitHub Actions.

## Pré-requisitos
- Node.js 18+
- npm

## Como rodar localmente

```bash
npm install
npm test
```

## Estrutura
- `src/sum.js` e `tests/soma.test.js`
- `src/alert.js` e `tests/alerta.test.js`
- `jest.config.js` (opcional, já configurado)
- `.eslintrc.json` + ESLint Standard
- `.github/workflows/ci.yml` pipeline com ESLint + Jest

## Exercício 5 (falha de teste)
Edite `tests/alerta.test.js` e troque o esperado do primeiro teste para `'Alto'` para ver o pipeline falhar.


---
### Observação sobre dependências
Se você viu erro de `ERESOLVE` com ESLint 9, este projeto já foi ajustado para **ESLint 8**,
compatível com `eslint-config-standard@17`. Basta rodar:
```
npm install
npm test
```
=======
# inpe-alertas

# Aplicativo INPE – Monitoramento de Eventos Climáticos 
Objetivo: app móvel para alertas de queimadas, inundações, desmatamento e relatos da população em 
tempo real. 

#Innovatech Labs
>>>>>>> d71ab8718243d906f1f73460d3c9c65a65b44bc5
